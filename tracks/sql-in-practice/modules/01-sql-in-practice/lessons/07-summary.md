---
uid: "f70320cf-d8a8-59e3-8da4-659330df2c79"
slug: "summary"
title: "Tổng kết và dự án cuối khóa"
summary: "Đề dự án có rubric: ERD, schema 3NF có ràng buộc, seed, 15-20 truy vấn báo cáo, transaction, view, function/trigger, `EXPLAIN` trước/sau index, API nhỏ dùng truy vấn tham số hóa, backup; lộ trình học tiếp"
estimatedMinutes: 15
objectives:
  - "Tự kiểm tra mình đã nắm từng track chưa bằng 10 câu ôn tập có đáp án."
  - "Thiết kế và xây dựng một database hoàn chỉnh cho một bài toán thật: từ ERD, schema 3NF có ràng buộc, dữ liệu mẫu, đến truy vấn báo cáo, index, API và sao lưu."
  - "Đọc rubric để biết bài nộp thế nào là đạt, giỏi, và tự chấm trước khi nộp."
  - "Chọn hướng học tiếp phù hợp (backend, phân tích dữ liệu, data engineering, quản trị database)."
authors:
  - "github:TienNHM"
license: "MIT"
---

> **Tóm tắt:** Trang này nhìn lại bốn track SQL, nêu các lỗi hay gặp khi làm dự án và gợi ý những gì nên học tiếp sau khóa này. Ba bài tập ngay sau trang này là [**Câu hỏi ôn tập cuối khóa**](../exercises/final-review-questions/statement.md) (10 câu có đáp án chạy được trên DSC Shop), [**Quiz tổng kết SQL**](../exercises/final-quiz/statement.md) (15 câu tự chấm) và [**Dự án cuối khóa**](../exercises/final-project/statement.md) (kèm rubric chấm điểm chi tiết để mentor CLB chấm thống nhất).

**Sau bài này bạn có thể:**

- Tự kiểm tra mình đã nắm từng track chưa bằng 10 câu ôn tập có đáp án.
- Thiết kế và xây dựng một database hoàn chỉnh cho một bài toán thật: từ ERD, schema 3NF có ràng buộc, dữ liệu mẫu, đến truy vấn báo cáo, index, API và sao lưu.
- Đọc rubric để biết bài nộp thế nào là đạt, giỏi, và tự chấm trước khi nộp.
- Chọn hướng học tiếp phù hợp (backend, phân tích dữ liệu, data engineering, quản trị database).

**Cần biết trước:** cả bộ track SQL: [SQL cơ bản](/tracks/sql-30-days), [SQL trung cấp](/tracks/sql-intermediate), [SQL: database objects](/tracks/sql-database-objects) và các bài trước trong track này.

---

## 1. Nhìn lại bốn track SQL

Cả khóa dùng một hệ quản trị là **PostgreSQL 16** và một bộ dữ liệu chung là cửa hàng **DSC Shop** ([setup/README.md](../../../setup/README.md)). Bốn track đi từ "đọc được dữ liệu" tới "xây được một hệ thống dùng database đúng cách":

| Track | Bạn đã học | Sau track này bạn làm được |
| --- | --- | --- |
| [SQL cơ bản](/tracks/sql-30-days) | SQL và RDBMS, môi trường Docker/psql; kiểu dữ liệu và ràng buộc; `SELECT`, `WHERE`, NULL và logic ba trị; `ORDER BY`, `LIMIT`; hàm chuỗi, ngày giờ, `COALESCE`; `INSERT`, `UPDATE`, `DELETE`, UPSERT; hàm tổng hợp, `GROUP BY`, `HAVING`, các loại `JOIN` | Tạo bảng có ràng buộc, lọc và sửa dữ liệu an toàn trong `BEGIN ... ROLLBACK`, trả lời câu hỏi trên nhiều bảng mà không bị nhân dòng |
| [SQL trung cấp](/tracks/sql-intermediate) | Subquery, `EXISTS`, CTE; `UNION`/`INTERSECT`/`EXCEPT`; `CASE`, `FILTER`; window function và CTE đệ quy; `COPY` và CSV; thiết kế và chuẩn hóa | Viết báo cáo phân tích, tránh bẫy `NOT IN` với NULL, thiết kế database cho một bài toán mới |
| [SQL: database objects](/tracks/sql-database-objects) | Index B-tree và cách đo; transaction, ACID, isolation level, khóa dòng; function, procedure, trigger; view, materialized view; `EXPLAIN ANALYZE` | Làm truy vấn nhanh hơn có số đo, viết thao tác nhiều bước không bị hỏng dữ liệu, đóng gói logic trong database |
| SQL trong thực tế (track này) | JSONB; kết nối từ Python/Node.js bằng truy vấn tham số hóa; partition; SQL và NoSQL; tối ưu truy vấn; phân quyền, hash mật khẩu, `pg_dump` | Nối database với ứng dụng, bảo vệ và sao lưu dữ liệu |

Bài tập [**Dự án cuối khóa**](../exercises/final-project/statement.md) dùng lại kiến thức của **cả bốn track**. Nếu làm dự án mà thấy hổng chỗ nào, quay lại đúng bài đó trong bảng trên.

---

## Bài tập

Phần bài tập của bài này gồm ba bài ngay sau bài học:

- [**Câu hỏi ôn tập cuối khóa**](../exercises/final-review-questions/statement.md): 10 câu, mỗi câu chạm vào một nhóm kỹ năng chính, có đáp án để tự so.
- [**Quiz tổng kết SQL**](../exercises/final-quiz/statement.md): 15 câu tự chấm (chọn đáp án hoặc điền số), cần đúng từ 70% để đạt.
- [**Dự án cuối khóa**](../exercises/final-project/statement.md): xây database cho một bài toán mới, nộp repo, chấm theo rubric 100 điểm.

## 2. Lỗi thường gặp khi làm dự án

- **Thiết kế bảng theo màn hình giao diện** thay vì theo thực thể, dẫn tới một bảng chứa lặp thông tin của thực thể khác. Bắt đầu từ ERD, kiểm tra phụ thuộc hàm ([Thiết kế cơ sở dữ liệu](/lessons/512c519e-bbb8-5194-a4fa-a48ad1db1338)).
- **Dùng `FLOAT` cho tiền** và `TIMESTAMP` (không múi giờ) cho thời điểm sự kiện. Dùng `NUMERIC` và `TIMESTAMPTZ` ([Bảng, kiểu dữ liệu và ràng buộc](/lessons/0bf413e2-4991-569a-96ae-445371b1f1cc)).
- **Lưu tổng tiền, số lượng đăng ký... thành cột** rồi quên cập nhật. Nếu tính được từ dữ liệu gốc, hãy tính bằng truy vấn hoặc view; chỉ lưu khi đã đo thấy cần và có trigger hoặc transaction giữ cho đúng.
- **Seed quá ít dữ liệu** nên mọi truy vấn trả 0-1 dòng, và `EXPLAIN` trên bảng 30 dòng luôn ra Seq Scan. Sinh bảng lớn bằng `generate_series`.
- **Ghép chuỗi SQL trong API** "cho nhanh", hoặc commit file `.env` có mật khẩu lên repo.
- **Kết luận "index làm nhanh hơn" mà không có số đo**, hoặc đo một lần duy nhất ngay sau khi tạo bảng (cache còn lạnh). Chạy vài lần, ghi số ổn định.

---

## 3. Học gì tiếp theo?

Khóa học đã phủ phần lõi. Những hướng dưới đây là phần **chưa có** trong 30 ngày, chọn theo việc bạn muốn làm:

| Bạn muốn | Học tiếp | Gợi ý bắt đầu |
| --- | --- | --- |
| Làm backend | Migration schema (Alembic, Flyway, Prisma Migrate), ORM ở mức sâu, connection pooler (PgBouncer), cách thiết kế API phân trang và lọc | Đưa [dự án cuối khóa](../exercises/final-project/statement.md) sang dùng migration thay cho script tay |
| Phân tích dữ liệu | `GROUPING SETS`/`ROLLUP`/`CUBE`, phân tích cohort và retention, SQL kết hợp Python (pandas) hoặc công cụ BI (Metabase, Power BI) | Viết báo cáo cohort khách hàng theo tháng đăng ký trên DSC Shop |
| Data engineering | Mô hình kho dữ liệu (star schema, fact và dimension), dbt, pipeline ETL/ELT, kho dữ liệu dạng cột | Thiết kế star schema cho doanh thu DSC Shop |
| Quản trị database | MVCC và `VACUUM`, WAL, cài đặt replication thật, `pg_stat_statements` để tìm truy vấn chậm, giám sát và cảnh báo | Bật `pg_stat_statements` trên Docker và tìm 5 truy vấn tốn thời gian nhất |
| Mở rộng PostgreSQL | Full-text search (`tsvector`), PostGIS cho dữ liệu bản đồ, extension `pgvector` cho tìm kiếm vector | Thêm tìm kiếm tên sản phẩm có dấu/không dấu cho DSC Shop |

Luyện tập đều đặn quan trọng hơn học thêm chủ đề mới. Các trang luyện SQL có chấm tự động (LeetCode Database, HackerRank SQL) hợp để giữ tay quen; khi luyện, nhớ để ý dialect của từng trang có thể là MySQL thay vì PostgreSQL.

## Tóm tắt

- Bộ SQL gồm bốn track: SQL cơ bản, SQL trung cấp, SQL: database objects và SQL trong thực tế.
- Mười câu ôn tập phủ các kỹ năng chính; câu nào chưa làm được, quay lại đúng ngày ghi trong câu hỏi.
- [Dự án cuối khóa](../exercises/final-project/statement.md) yêu cầu một database thiết kế từ đầu: ERD và 3NF, schema có ràng buộc, seed, 15-20 truy vấn báo cáo, transaction, view, function/trigger, đo EXPLAIN trước/sau index, API tham số hóa, role quyền tối thiểu và sao lưu có khôi phục thử.
- Rubric 100 điểm với ba mức cho mỗi tiêu chí, điều kiện bắt buộc về script chạy được, và quy tắc hạ mức với lỗi bảo mật nghiêm trọng.
- Hướng học tiếp chọn theo vai trò: backend, phân tích dữ liệu, data engineering, quản trị database.

## Đọc thêm

- Tài liệu chính thức PostgreSQL 16: <https://www.postgresql.org/docs/16/>, đặc biệt phần [SQL Commands](https://www.postgresql.org/docs/16/sql-commands.html) để tra cú pháp khi làm dự án.
- [Luỹ kế của bạn sai ngay dòng đầu: window function, RANGE và cái mặc định ít ai đọc](https://tiennhm.io.vn/blog/window-function-vs-group-by) — đọc lại trước khi viết các truy vấn lũy kế trong dự án.
- [LEFT JOIN của bạn đã thành INNER JOIN mà không ai báo](https://tiennhm.io.vn/blog/left-join-thanh-inner-join) — bẫy hay gặp nhất khi viết báo cáo có LEFT JOIN.
