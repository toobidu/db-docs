# POSTGRESQL FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025**
**Mục tiêu: Học xong bộ này = Tech Lead PostgreSQL thực chiến, làm chủ DB Open Source mạnh nhất thế giới**

---

## MỤC LỤC

1. [LEVEL 0: "The World's Most Advanced Open Source Relational Database"](#level-0)
2. [LEVEL 1: Architecture (Process-based & Buffers)](#level-1)
3. [LEVEL 2: Advanced Data Types (JSONB, Array)](#level-2)
4. [LEVEL 3: Indexing Power (GIN, GiST, BRIN)](#level-3)
5. [LEVEL 4: Advanced SQL (CTE, Window Functions, Lateral)](#level-4)
6. [LEVEL 5: PL/pgSQL (Triggers & Functions)](#level-5)
7. [LEVEL 6: MVCC & The Vacuum Problem](#level-6)
8. [LEVEL 7: Partitioning (Declarative)](#level-7)
9. [LEVEL 8: Replication & High Availability (Patroni)](#level-8)
10. [LEVEL 9: Performance Tuning & Monitoring](#level-9)
11. [LEVEL 10: Extensions Ecosystem (PostGIS, pgvector)](#level-10)

---

<a name="level-0"></a>

## LEVEL 0 – "The World's Most Advanced Open Source Relational Database"

- **Object-Relational**: Không chỉ là SQL, nó hỗ trợ OOP, JSON, GIS.
- **Strict**: Tuân thủ chuẩn SQL cực nghiêm ngặt. Data Integrity là số 1.

## LEVEL 2 – Advanced Data Types (JSONB, Array)

### 1. JSONB (Binary JSON)

- Lưu JSON dạng nhị phân, đánh index được.
- Biến Postgres thành NoSQL xịn (tốt hơn MongoDB trong các case transaction phức tạp).

```sql
-- Tìm tất cả sản phẩm có màu đỏ trong JSON
SELECT * FROM products WHERE info @> '{"color": "red"}';
```

### 2. Array & Range

- `int[]`, `text[]`: Lưu mảng.
- `tstzrange`: Lưu khoảng thời gian (Start-End). Hỗ trợ chống trùng lặp khoảng (Exclusion Constraint) - cái này MySQL không làm được.

---

<a name="level-3"></a>

## LEVEL 3 – Indexing Power (GIN, GiST, BRIN)

### 1. GIN (Generalized Inverted Index)

- Dùng cho JSONB, Array, Full-text Search.
- Giống Inverted Index của Elasticsearch.

### 2. GiST (Generalized Search Tree)

- Dùng cho dữ liệu hình học (PostGIS), Range, Nearest Neighbor search.

### 3. BRIN (Block Range Index)

- Dùng cho bảng cực lớn (Big Data) có tính tuần tự (Time-series).
- Index siêu nhỏ (vài KB cho bảng TB).

---

<a name="level-4"></a>

## LEVEL 4 – Advanced SQL (CTE, Window Functions, Lateral)

### 1. CTE (Common Table Expressions)

- `WITH ... AS ...`. Giúp query dễ đọc.
- **Recursive CTE**: Query đệ quy (cây thư mục, sơ đồ tổ chức).

### 2. Window Functions

- `ROW_NUMBER()`, `RANK()`, `LEAD()`, `LAG()`.
- Tính toán trên tập hợp mà không cần GROUP BY.

### 3. LATERAL JOIN

- "Foreach loop" trong SQL. Join mỗi dòng của bảng trái với kết quả subquery bên phải.

---

<a name="level-5"></a>

## LEVEL 5 – PL/pgSQL (Triggers & Functions)

### 1. Functions

- Viết bằng PL/pgSQL, Python, Perl...

```sql
CREATE FUNCTION update_updated_at() RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### 2. Triggers

- Gắn Function vào sự kiện Insert/Update/Delete.

```sql
CREATE TRIGGER trigger_update_timestamp
BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

<a name="level-6"></a>

## LEVEL 6 – MVCC & The Vacuum Problem

### 1. MVCC (Multi-Version Concurrency Control)

- Postgres **không ghi đè** dữ liệu cũ khi Update. Nó tạo bản ghi mới (New Version) và đánh dấu bản ghi cũ là "Dead Tuple".
- Giúp Read không block Write.

### 2. VACUUM (Cơn ác mộng nếu không hiểu)

- **Dead Tuple** chiếm chỗ trên đĩa -> Bảng bị phình (Bloat).
- **AutoVacuum**: Process chạy ngầm để dọn rác.
- **Tuning**: Phải tune `autovacuum_vacuum_scale_factor` thấp xuống cho bảng lớn để nó chạy thường xuyên hơn, tránh bị "táo bón".

---

<a name="level-7"></a>

## LEVEL 7 – Partitioning (Declarative)

- Chia bảng theo Range (Time) hoặc List.
- Từ Postgres 10+, cú pháp đơn giản:

```sql
CREATE TABLE logs (created_at timestamptz) PARTITION BY RANGE (created_at);
CREATE TABLE logs_2025_01 PARTITION OF logs FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

- Giúp quản lý data lớn (Retention Policy: Drop partition cũ = xóa file, siêu nhanh).

---

<a name="level-8"></a>

## LEVEL 8 – Replication & High Availability

### 1. Streaming Replication

- Master gửi WAL records trực tiếp cho Standby.
- **Async** (Mặc định) hoặc **Sync** (An toàn tuyệt đối).

### 2. Logical Replication

- Replicate theo từng bảng (Table-level).
- Dùng để ETL data sang Data Warehouse hoặc replicate giữa các version Postgres khác nhau.

### 3. HA với Patroni

- Postgres không có HA native tự động failover xịn.
- **Patroni**: Tool chuẩn công nghiệp (dùng Etcd/Consul) để bầu chọn Leader và failover tự động.

---

<a name="level-9"></a>

## LEVEL 9 – Performance Tuning & Monitoring

### 1. pg_stat_statements

- Extension **bắt buộc**.
- Thống kê query nào chạy chậm nhất, tốn CPU nhất, gọi nhiều nhất.

### 2. Tuning Parameters

- `shared_buffers`: 25-40% RAM.
- `work_mem`: RAM cho sort/hash join. Set cẩn thận (vì nó tính per connection).
- `effective_cache_size`: 70% RAM (để báo cho Optimizer biết OS cache).
- `random_page_cost`: Giảm xuống 1.1 nếu dùng SSD (mặc định 4.0 cho HDD quay).

---

<a name="level-10"></a>

## LEVEL 10 – Extensions Ecosystem

Sức mạnh vô đối của Postgres:

1. **PostGIS**: Biến Postgres thành Spatial DB xịn nhất thế giới (Grab/Uber dùng).
2. **TimescaleDB**: Biến Postgres thành Time-series DB (IoT, Metrics).
3. **pgvector**: Hỗ trợ Vector Search cho AI/LLM (RAG).
4. **pg_cron**: Chạy job định kỳ ngay trong DB.

> **Lời khuyên Tech Lead**: Postgres là "Swiss Army Knife" của Database. Nếu bạn cần một DB làm được mọi thứ (Relational, JSON, GIS, Vector) và độ tin cậy cao nhất, hãy chọn Postgres. Nhớ cài **pg_stat_statements** và cấu hình **AutoVacuum** cẩn thận.
