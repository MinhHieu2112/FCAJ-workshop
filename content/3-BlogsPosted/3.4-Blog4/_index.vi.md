---
title: "Blog 4"
date: 2026-12-04
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Phân tích tĩnh và trực quan hóa dependency graph với TypeScript AST và React Flow

Khi một codebase vượt quá vài chục file, đặc biệt là các repository có nhiều đoạn mã được sinh qua nhiều phiên làm việc với AI, việc mở từng file để dò ngược câu lệnh `import` không còn khả thi. Kỹ sư cần nhìn thấy ngay file nào đang phụ thuộc vào module hiện tại, phạm vi ảnh hưởng khi sửa đổi và chuỗi phụ thuộc chính xác giữa hai file.

Trong Cartograph, toàn bộ node và cạnh phụ thuộc đều được tạo ra từ phân tích cú pháp tĩnh tất định (deterministic static analysis) thay vì để LLM suy đoán cấu trúc. Một đồ thị phụ thuộc đúng 90% thường gây hại hơn là không có đồ thị, bởi người đọc không có cơ sở để biết 10% còn lại nằm ở đâu.

## Thiết kế parser AST độc lập thay vì gắn vào framework web

Dù tài liệu `README.md` có nhắc đến `ts-morph`, mã nguồn thực tế trong gói `parser/` gọi trực tiếp TypeScript Compiler API (`import * as ts from "typescript"`) qua `ts.createSourceFile`. Cách tiếp cận này tránh phải khởi tạo lớp bọc nặng của `ts-morph` khi xử lý hàng loạt repository bất kỳ, đồng thời vẫn truy cập đầy đủ cây cú pháp AST của TypeScript.

Để có thể kiểm thử phân tích mã nguồn ngay từ CLI mà không cần chạy Next.js hay kết nối Supabase, gói `parser/` được tách thành một ranh giới độc lập (`parser/index.ts`, `parser/cli.ts`). Script `parser/check-deps.ts` kiểm tra tự động nhằm đảm bảo không có file nào trong `parser/` import `next`, `react`, `@clerk/*`, `@supabase/*` hay các SDK AI.

Luồng `parse(repoRoot)` thực hiện tuần tự 4 bước:

1. `walkRepository` duyệt thư mục, bỏ qua các thư mục sinh tự động hoặc file nhị phân, tính hash nội dung, đếm số dòng và gom nhóm theo thư mục.
2. `extractImports` dựng AST cho từng file để trích xuất static `import`, `export ... from`, dynamic `import()` dạng chuỗi tĩnh và `require()` kèm số dòng chính xác.
3. `resolveImport` ánh xạ từng chuỗi import về file tương đối trong repository hoặc phân loại rõ thành `external` hay `unresolved` với lý do cụ thể (`broken-relative`, `unmapped-alias`, `missing-alias-target`, `no-extension-match`).
4. `deduplicateEdges`, `computeFanInOut` và `buildCoverage` chuẩn hóa danh sách cạnh, tính fan-in/fan-out và tỷ lệ coverage phân giải import.

## Xử lý monorepo, path alias và type-only dependencies

Các repository TypeScript thực tế hiếm khi chỉ dùng đường dẫn tương đối đơn giản. Nếu bỏ qua path alias, câu lệnh `.js` trỏ tới file `.ts` trong ESM hay file barrel `index.ts`, phần lớn cạnh phụ thuộc sẽ biến mất âm thầm.

Trong `parser/resolver.ts`, hàm `loadResolutionContext` không chỉ đọc `tsconfig.json` gốc mà còn lần theo chuỗi `extends` và `references`, đọc `pnpm-workspace.yaml` cùng trường `workspaces` trong `package.json`, đồng thời hỗ trợ `#imports` và `exports` có điều kiện (`types`, `import`, `module-sync`, `node`, `default`, `require`). Với các import mang đuôi `.js` theo chuẩn ESM, bảng `ESM_TS_EXTENSION_MAP` tự động thử ánh xạ sang `.ts`, `.tsx`, `.mts` và `.cts`.

Một vấn đề khác thường gây nhiễu đồ thị là `import type` và `export type`. File A có thể import logic chạy thực tế từ file B, trong khi file B chỉ import một interface kiểu dữ liệu từ file A, tạo thành chu trình phụ thuộc giả. Hàm `extractImports` phát hiện các trường hợp này qua `ts.isTypeOnlyImportOrExportDeclaration` và danh sách named specifier để gắn cờ `isTypeOnly: true`:

```ts
function isTypeOnlyImportDecl(node: ts.ImportDeclaration): boolean {
  if (ts.isTypeOnlyImportOrExportDeclaration(node)) return true;
  const clause = node.importClause;
  if (!clause) return false;
  if (clause.isTypeOnly) return true;
  if (
    !clause.name &&
    clause.namedBindings &&
    ts.isNamedImports(clause.namedBindings) &&
    clause.namedBindings.elements.length > 0 &&
    clause.namedBindings.elements.every((el) => el.isTypeOnly)
  ) {
    return true;
  }
  return false;
}
```

Khi khử trùng lặp trong `parser/graph.ts`, một import runtime giữa hai file sẽ ghi đè cờ `isTypeOnly` của import type cùng loại. Các phép tính đồ thị (`blastRadius`, `dependencyChain`, `findShortestPath`) mặc định loại bỏ cạnh `isTypeOnly` (`includeTypeOnly = false`) để phát hiện chu trình phản ánh đúng phụ thuộc lúc chạy, trong khi vẫn giữ dữ liệu để người dùng bật/tắt quan sát trên bản đồ.

## Tách tri thức framework sang lớp adapters

Việc nhận biết `app/api/analyses/route.ts` là API route của Next.js hay decorator `@Get()` trong controller của NestJS là quy ước riêng của từng framework, không phải cú pháp import chuẩn của TypeScript. Đưa logic nhánh `if (framework === ...)` vào `extractor.ts` sẽ làm lõi parser nhanh chóng phình to và khó bảo trì.

Thay vào đó, `parser/adapters.ts` đọc `package.json` và file cấu hình để chọn một `FrameworkAdapter` phù hợp trong số 4 adapter được hỗ trợ (`NextJsAdapter`, `NestJsAdapter`, `ExpressAdapter`, `ReactAdapter`) hoặc `NullAdapter`. Adapter chỉ gắn nhãn vai trò file và trích xuất danh sách route khi cả HTTP method lẫn đường dẫn đầy đủ đều đọc được trực tiếp từ cú pháp.

## Gom thư mục tất định và bố cục đồ thị với `@dagrejs/dagre`

Đưa trực tiếp 500 node file lên màn hình trình duyệt sẽ tạo ra một mạng lưới chồng chéo không thể đọc. Cartograph xử lý bước rút gọn bằng các hàm thuần túy trong `lib/graph/folding.ts` trước khi truyền dữ liệu cho React Flow (`@xyflow/react`).

Thuật toán `foldRepository` duyệt từ thư mục sâu nhất trở lên và gộp những thư mục có ít hơn `threshold` file vào thư mục cha. Nếu tổng số node vẫn vượt ngưỡng `TARGET_MAX_NODES` (`24`), hệ thống tăng dần `threshold` và tính lại từ đầu cho tới khi số cụm hiển thị nằm gọn trong tầm quan sát và mọi node đều chứa nhiều hơn một file. Nhãn hiển thị của từng node là phần hậu tố đường dẫn ngắn nhất nhưng vẫn duy nhất trên màn hình.

Sau bước gom nhóm, `lib/graph/layout.ts` đo kích thước từng khối node (có tính đến các thư mục đang được người dùng mở rộng) và dùng `@dagrejs/dagre` để sắp xếp theo đồ thị có hướng từ trái sang phải (`LR`):

- Node đang thu gọn có chiều rộng tỷ lệ theo độ dài nhãn và chiều cao tỷ lệ theo `fanIn` (`clamp(44 + node.fanIn * 9, 44, 180)`).
- Panel thư mục mở rộng sắp xếp file theo tổng `fanIn + fanOut` giảm dần, giới hạn tối đa `PANEL_MAX_VISIBLE_ROWS` (`12`) hàng hiển thị và gom phần dư vào handle `__overflow__`.
- Các cạnh hiển thị mang sẵn `sourceHandle` và `targetHandle` để tự động bám vào viền khối khi thư mục đóng và nối thẳng vào đúng hàng file tương ứng khi thư mục mở.

## Tìm đường đi ngắn nhất bằng BFS và liên kết dòng code trên GitHub

Mọi câu hỏi suy ra được từ danh sách cạnh đã tải đều được tính trực tiếp trong bộ nhớ trình duyệt mà không phát sinh request mạng hay biểu tượng chờ. Trong `parser/graph.ts`, hàm `findShortestPath` chạy thuật toán BFS tất định (danh sách kề được sắp xếp cố định theo đích, nguồn, cờ type-only và số dòng) để tìm chuỗi import ngắn nhất giải thích vì sao file A phụ thuộc vào file B. Cùng một hàm thuần túy này phục vụ cả thao tác trên UI lẫn tool `find_dependency_path` ở phía backend.

Để kỹ sư đối chiếu nhanh trên mã nguồn gốc, `lib/github-links.ts` (`buildGitHubSourceUrl`) ghép `commitHash` đã lưu khi phân tích với số dòng 1-based của câu lệnh import để tạo URL dạng `https://github.com/<owner>/<repo>/blob/<commitHash>/<filePath>#L<line>`, và tự động bỏ qua phần `#L` nếu cạnh không có số dòng hợp lệ.

## Bảo vệ dữ liệu với Supabase RLS và tối ưu truy vấn bằng LRU cache

Toàn bộ các bảng lưu kết quả phân tích (`projects`, `analyses`, `files`, `edges`, `routes`, `explanations`, `file_roles`, `insights`) đều bật `force row level security` trong PostgreSQL (`supabase/migrations/20261123000000_create_core_schema.sql`), đối chiếu `org_id` trực tiếp từ claim trong JWT của Clerk (`auth.jwt() ->> 'org_id'`).

Do các bước giải thích file và truy vấn của agent cần đọc lại toàn bộ `files`, `edges` và `routes` nhiều lần liên tiếp, `lib/pipeline/run.ts` kết hợp `loadAnalysisContext` với bộ nhớ đệm `LruCache<LoadedAnalysisContext>(32)` (`lib/pipeline/context-cache.ts`). Điểm quan trọng là `loadAnalysisContext` luôn thực thi truy vấn `public.analyses` dưới quyền RLS trước khi kiểm tra cache:

```ts
const { data: analysis, error: analysisError } = await supabase
  .from("analyses")
  .select("id, org_id, status, commit_hash, completed_at, created_at, adapter_name, coverage, projects ( repository_url, default_branch )")
  .eq("id", analysisId)
  .maybeSingle();

if (!analysis || analysis.status !== "completed") {
  return null;
}

const cached = cache.get(analysisId);
if (cached && cached.orgId === analysis.org_id && ...) {
  return cached;
}
```

Nhờ vậy, hệ thống tránh được việc phân trang lại hàng nghìn dòng dữ liệu qua PostgREST ở các lượt gọi kế tiếp mà vẫn giữ nguyên cơ chế từ chối truy cập chéo tổ chức giống như khi chưa cache.

## Tổng kết

Việc tách riêng lõi phân tích AST khỏi framework web, logic bố cục và tầng AI giúp từng thành phần có thể kiểm thử độc lập và dự đoán được hành vi. Gom thư mục tất định kết hợp với BFS phía client biến dữ liệu import thô thành bản đồ kiến trúc dễ tra cứu, còn báo cáo tường minh các import chưa phân giải giúp người dùng nhìn rõ giới hạn dữ liệu thay vì tin vào một sơ đồ thiếu sót.

## Tài liệu tham khảo

- TypeScript Compiler API: https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API
- React Flow (`@xyflow/react`): https://reactflow.dev/
- Dagre layout (`@dagrejs/dagre`): https://github.com/dagrejs/dagre
- Supabase Row-Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
