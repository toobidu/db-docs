# ORACLE DATABASE FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025**
**Mục tiêu: Học xong bộ này = Tech Lead Oracle thực chiến, hiểu sâu kiến trúc Enterprise**

---

## MỤC LỤC

1. [LEVEL 0: "The King of Enterprise Database"](#level-0)
2. [LEVEL 1: Architecture (SGA, PGA & Processes)](#level-1)
3. [LEVEL 2: Storage Structure (Tablespace, Segment, Block)](#level-2)
4. [LEVEL 3: PL/SQL Deep Dive (Triggers, Packages)](#level-3)
5. [LEVEL 4: Concurrency & Undo (Flashback)](#level-4)
6. [LEVEL 5: Indexing Strategy (Bitmap vs B-Tree)](#level-5)
7. [LEVEL 6: Partitioning (Range, List, Hash, Interval)](#level-6)
8. [LEVEL 7: Performance Tuning (AWR, ASH, Explain Plan)](#level-7)
9. [LEVEL 8: Backup & Recovery (RMAN)](#level-8)
10. [LEVEL 9: High Availability (Data Guard, RAC)](#level-9)
11. [LEVEL 10: Multitenant Architecture (CDB/PDB)](#level-10)

---

<a name="level-0"></a>

## LEVEL 0 – "The King of Enterprise Database"

- **Reliability**: "Rock solid". Ngân hàng, Viễn thông dùng Oracle vì nó không bao giờ được phép mất dữ liệu.
- **Cost**: Đắt "xắt ra miếng". Tính tiền theo Core CPU.
- **Complexity**: Cần DBA chuyên nghiệp vận hành.

---

<a name="level-1"></a>

## LEVEL 1 – Architecture (SGA, PGA & Processes)

### 1. Instance vs Database

- `UNDOTBS`: Undo data (để rollback).
- `TEMP`: Sort tạm.
- `USERS`: Data người dùng.

### 2. High Water Mark (HWM)

- Mực nước cao nhất mà data từng chạm tới trong Table.
- Full Table Scan sẽ đọc từ đầu đến HWM (dù data đã bị delete hết). -> Cần `TRUNCATE` hoặc `SHRINK` để reset HWM.

---

<a name="level-3"></a>

## LEVEL 3 – PL/SQL Deep Dive (Triggers, Packages)

### 1. Triggers

- **Row-level**: Chạy cho mỗi dòng (`FOR EACH ROW`). Dùng để audit, tự động điền ID (trước 12c).
- **Statement-level**: Chạy 1 lần cho cả câu lệnh.
- **Compound Trigger**: Kết hợp cả Before/After/Row/Statement trong 1 body. Tránh lỗi "Mutating Table" kinh điển.

```sql
CREATE OR REPLACE TRIGGER check_salary
BEFORE INSERT OR UPDATE ON employees
FOR EACH ROW
BEGIN
    IF :NEW.salary < 0 THEN
        RAISE_APPLICATION_ERROR(-20001, 'Salary must be positive');
    END IF;
END;
/
```

### 2. Packages

- Gom nhóm Procedure/Function/Variable.
- **Lợi ích**:
  - Encapsulation (Che giấu logic).
  - Performance: Load cả package vào RAM 1 lần.
  - Session Variables: Biến toàn cục trong session.

---

<a name="level-4"></a>

## LEVEL 4 – Concurrency & Undo (Flashback)

### 1. Undo Data

- Khi update, Oracle ghi giá trị cũ vào Undo Segment.
- **Reader không block Writer**: Reader đọc từ Undo (Consistent Read) nếu Writer chưa commit.

### 2. Flashback Query

- "Cỗ máy thời gian". Query dữ liệu tại thời điểm quá khứ.

```sql
SELECT * FROM employees AS OF TIMESTAMP (SYSTIMESTAMP - INTERVAL '1' HOUR);
```

- Cứu cánh khi lỡ tay `DELETE` nhầm mà chưa Commit (hoặc đã Commit nhưng Undo chưa bị ghi đè).

---

<a name="level-5"></a>

## LEVEL 5 – Indexing Strategy

### 1. B-Tree Index

- Mặc định. Tốt cho cột có độ phân tán cao (High Cardinality) như ID, Phone.

### 2. Bitmap Index

- Đặc sản Oracle. Tốt cho cột ít giá trị (Low Cardinality) như Gender, Status.
- Dùng phép toán bitwise (AND/OR) cực nhanh.
- **Cấm kỵ**: Dùng cho bảng OLTP update nhiều (Gây Deadlock kinh hoàng). Chỉ dùng cho Data Warehouse.

### 3. Function-Based Index

- Index trên kết quả hàm. `CREATE INDEX idx_upper_name ON users(UPPER(name))`.

---

<a name="level-6"></a>

## LEVEL 6 – Partitioning

- **Range**: Theo ngày tháng (Bill, Log).
- **List**: Theo danh sách (Vùng miền).
- **Hash**: Chia đều tải I/O.
- **Interval**: Tự động tạo Range Partition mới (Best practice cho Time-series).
- **Partition Pruning**: Optimizer tự động bỏ qua các partition không chứa dữ liệu cần tìm -> Query siêu nhanh.

---

<a name="level-7"></a>

## LEVEL 7 – Performance Tuning (AWR, ASH)

### 1. Optimizer & Statistics

- Oracle CBO (Cost-Based Optimizer) cần thông tin thống kê (Statistics) chính xác về bảng (số dòng, số block, phân bố dữ liệu).
- Job `GATHER_STATS_JOB` tự chạy đêm. Đôi khi phải chạy tay nếu data biến động lớn.

### 2. AWR (Automatic Workload Repository)

- Báo cáo sức khỏe định kỳ (Snapshot).
- Nhìn vào **Top 5 Timed Events**: DB đang chờ gì? (db file scattered read = full scan, log file sync = commit chậm...).

### 3. ASH (Active Session History)

- Xem chi tiết từng giây. Ai đang làm gì, chờ gì ngay lúc này.

---

<a name="level-8"></a>

## LEVEL 8 – Backup & Recovery (RMAN)

### RMAN (Recovery Manager)

- Không bao giờ backup file vật lý bằng lệnh Copy của OS khi DB đang mở (Inconsistent).
- **RMAN** biết block nào có dữ liệu, block nào trống (không backup).
- **Incremental Backup**: Chỉ backup block thay đổi (nhờ Block Change Tracking file).

---

<a name="level-9"></a>

## LEVEL 9 – High Availability

### 1. Data Guard

- Standby Database ở xa.
- **Sync**: Zero data loss (nhưng chậm nếu mạng lag).
- **Async**: Performance tốt, rủi ro mất ít data.
- **Active Data Guard**: Standby có thể mở Read-only (tính thêm tiền license).

### 2. RAC (Real Application Clusters)

- Active-Active. Nhiều Server cùng chọc vào 1 Storage.
- Scalability & HA cao nhất.
- Phức tạp nhất. Cần đường truyền Interconnect tốc độ cao.

---

<a name="level-10"></a>

## LEVEL 10 – Multitenant Architecture (CDB/PDB)

- **CDB (Container Database)**: Hệ điều hành chung.
- **PDB (Pluggable Database)**: Ứng dụng riêng.
- Giúp Cloud hóa Database. Di chuyển PDB giữa các CDB dễ dàng (Unplug/Plug).

> **Lời khuyên Tech Lead**: Oracle rất mạnh nhưng "đỏng đảnh". Hãy học cách đọc **Execution Plan** và **Wait Events**. Đừng đoán mò (Guessing), hãy nhìn vào số liệu (AWR/ASH).
