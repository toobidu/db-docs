# MYSQL FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025**
**Mục tiêu: Học xong bộ này = Tech Lead MySQL thực chiến, nắm vững từ Architecture đến Tuning**

---

## MỤC LỤC

1. [LEVEL 0: Relational Model & SQL Basics](#level-0)
2. [LEVEL 1: Architecture & Storage Engines (InnoDB)](#level-1)
3. [LEVEL 2: Indexing Deep Dive (B-Tree)](#level-2)
4. [LEVEL 3: Transactions & ACID](#level-3)
5. [LEVEL 4: Advanced SQL (Triggers, Views, SP)](#level-4)
6. [LEVEL 5: Replication (Master-Slave)](#level-5)
7. [LEVEL 6: Query Optimization & EXPLAIN](#level-6)
8. [LEVEL 7: Locking & Isolation Levels](#level-7)
9. [LEVEL 8: Partitioning & Sharding](#level-8)
10. [LEVEL 9: High Availability & Backup](#level-9)
11. [LEVEL 10: Production Tuning (my.cnf)](#level-10)

---

<a name="level-0"></a>

## LEVEL 0 – Relational Model & SQL Basics

_(Nền tảng vững chắc)_

- **RDBMS**: Dữ liệu có cấu trúc, quan hệ chặt chẽ (Foreign Key).
- **Schema**: Phải định nghĩa trước. Thay đổi Schema là việc lớn (Migration).
- **SQL**: Ngôn ngữ chuẩn. Dù dùng ORM (Hibernate, JPA) thì Tech Lead vẫn phải biết SQL thuần để debug.

---

    end

    subgraph MySQL Server
        Pool -->|SQL| Interface[SQL Interface]
        Interface --> Parser[Parser]
        Parser --> Optimizer[Optimizer]
        Optimizer -->|Execution Plan| Executor[Executor]

        subgraph Storage Engine Layer (InnoDB)
            Executor <-->|API Calls| InnoDB[InnoDB Engine]
            InnoDB <--> Buffer[Buffer Pool (RAM)]
            InnoDB <--> LogBuffer[Redo Log Buffer]
        end
    end

    subgraph Disk Storage
        Buffer <-->|Flush/Read| DataFiles[(Data Files .ibd)]
        LogBuffer -->|Flush| RedoLog[(Redo Log Files)]
    end

    style InnoDB fill:#f9f,stroke:#333,stroke-width:4px
    style Buffer fill:#bfb,stroke:#333,stroke-width:2px

````

### 2. InnoDB vs MyISAM

- **InnoDB**: Transaction (ACID), Row-level locking, Crash recovery, Foreign Keys. -> **Mặc định 100%**.
- **MyISAM**: Cũ, Table-level locking (Lock cả bảng khi ghi), hay bị corrupt data. -> **Quên nó đi**.

---

<a name="level-2"></a>

## LEVEL 2 – Indexing Deep Dive (B-Tree)

### 1. Clustered Index (Primary Key)

- Dữ liệu nằm _ngay tại_ lá của cây B-Tree Primary Key.
- Tìm theo PK là nhanh nhất (O(log n)).
- **Lưu ý**: Nên dùng PK tăng dần (Auto Increment / Snowflake) để tránh phân mảnh trang (Page Split). Tránh dùng UUID ngẫu nhiên làm PK.

### 2. Secondary Index

- Lá chứa giá trị index + **Primary Key**.
- Quá trình tìm kiếm: Tìm trong Secondary Index -> Lấy PK -> Tìm trong Clustered Index (Lookup/Ref).
- **Covering Index**: Nếu Index chứa đủ cột cần Select -> Không cần Lookup -> Siêu nhanh.

---

<a name="level-3"></a>

## LEVEL 3 – Transactions & ACID

### 1. ACID

- **Atomicity**: All or Nothing.
- **Consistency**: Dữ liệu nhất quán.
- **Isolation**: Độc lập (nhờ Locking/MVCC).
- **Durability**: Bền vững (nhờ Redo Log).

### 2. Redo Log & Undo Log

- **Redo Log**: Ghi lại thay đổi để replay khi crash (Durability).
- **Undo Log**: Ghi lại giá trị cũ để rollback (Atomicity) và MVCC (Isolation).

---

<a name="level-4"></a>

## LEVEL 4 – Advanced SQL (Triggers, Views, SP)

### 1. Stored Procedures (SP)

- Logic nằm trong DB. Giảm network round-trip.
- Khó debug, khó version control.
- **Lời khuyên**: Chỉ dùng cho tác vụ batch job nặng hoặc report phức tạp. Logic nghiệp vụ nên để ở App.

```sql
DELIMITER //
CREATE PROCEDURE GetHighValueOrders(IN minAmount DECIMAL)
BEGIN
    SELECT * FROM orders WHERE total > minAmount;
END //
DELIMITER ;
````

### 2. Triggers

- Tự động chạy khi Insert/Update/Delete.
- **Audit Log**: Ghi lại ai sửa gì.
- **Validation**: Kiểm tra dữ liệu phức tạp.
- **Nguy hiểm**: Có thể tạo chuỗi trigger (Cascading) làm chậm hệ thống không rõ nguyên nhân.

```sql
CREATE TRIGGER before_order_insert
BEFORE INSERT ON orders FOR EACH ROW
BEGIN
    IF NEW.amount < 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Amount must be positive';
    END IF;
END;
```

### 3. Views & Materialized Views

- **View**: Query ảo. Tiện lợi để ẩn query phức tạp.
- **Materialized View**: Lưu kết quả query ra bảng thật. MySQL không hỗ trợ native (phải dùng tool ngoài hoặc tự code trigger để update bảng phụ).

---

<a name="level-5"></a>

## LEVEL 5 – Replication (Master-Slave)

### 1. Nguyên lý (Binlog)

- Master ghi **Binary Log (Binlog)**.
- Slave đọc Binlog về **Relay Log** và chạy lại (Replay).

### 2. Các mô hình

- **Async** (Mặc định): Nhanh, nhưng Master chết có thể mất data chưa kịp gửi Slave.
- **Semi-Sync**: An toàn hơn. Master chờ ít nhất 1 Slave nhận được log.
- **GTID (Global Transaction ID)**: Giúp quản lý replication dễ hơn, failover chính xác hơn.

---

<a name="level-6"></a>

## LEVEL 6 – Query Optimization & EXPLAIN

### 1. EXPLAIN (Vũ khí tối thượng)

Luôn chạy `EXPLAIN` trước câu SELECT.

- `type`:
  - `ALL`: Toang (Full Table Scan).
  - `ref`: Tốt (Dùng Index).
  - `const`: Tuyệt vời (PK).
- `key`: Index nào được dùng.
- `rows`: Số dòng phải quét (càng ít càng tốt).
- `Extra`: `Using filesort`, `Using temporary` -> Cần tối ưu.

### 2. Index Merge & Composite Index

- Index `(A, B)` khác với Index `(A)` và Index `(B)`.
- **Leftmost Prefix Rule**: Index `(A, B, C)` chỉ dùng được cho query `A`, `A,B`, `A,B,C`. Không dùng được cho `B` hay `C`.

---

<a name="level-7"></a>

## LEVEL 7 – Locking & Isolation Levels

### 1. Isolation Levels

- **READ COMMITTED**: Phổ biến nhất. Tránh Dirty Read.
- **REPEATABLE READ** (Mặc định InnoDB): Tránh Non-repeatable Read. Dùng **Next-Key Lock** để tránh Phantom Read.

### 2. Deadlock

- A lock row 1, chờ row 2. B lock row 2, chờ row 1.
- MySQL tự kill 1 thằng.
- **Fix**: Luôn update các bảng/row theo thứ tự giống nhau. Giữ transaction ngắn nhất có thể.

---

<a name="level-8"></a>

## LEVEL 8 – Partitioning & Sharding

### 1. Partitioning

- Chia bảng to thành các file nhỏ trên cùng 1 server.
- `PARTITION BY RANGE (YEAR(created_at))`.
- Giúp xóa data cũ cực nhanh (Drop Partition).

### 2. Sharding (Vitess)

- MySQL không tự sharding ra nhiều máy.
- Cần chia ở App hoặc dùng Middleware như **Vitess** (YouTube dùng).

---

<a name="level-9"></a>

## LEVEL 9 – High Availability & Backup

### 1. Backup

- **mysqldump**: Logical backup. Chậm. Dùng cho DB nhỏ.
- **Percona XtraBackup**: Physical backup (copy file). Nhanh. Hot backup (không lock). Dùng cho DB lớn.

### 2. High Availability (HA)

- **MHA / Orchestrator**: Tool quản lý failover cho Master-Slave.
- **MySQL InnoDB Cluster (Group Replication)**: Giải pháp HA hiện đại, tự động bầu chọn Leader, strong consistency.

---

<a name="level-10"></a>

## LEVEL 10 – Production Tuning (my.cnf)

### Thông số "Vàng"

1. `innodb_buffer_pool_size`: **70-80% RAM**. Cache data và index. Quan trọng nhất.
2. `innodb_log_file_size`: 1GB - 4GB. Redo log lớn giúp ghi nhanh (ít checkpoint).
3. `innodb_flush_log_at_trx_commit`:
   - `= 1`: ACID chuẩn (an toàn nhất).
   - `= 2`: Ghi vào OS cache. Nhanh hơn, mất data 1s nếu mất điện.
4. `sync_binlog`: `= 1` để an toàn replication.
5. `max_connections`: Đừng set quá cao (VD: 5000). Dùng Connection Pool ở App (HikariCP) giới hạn tầm 10-50 conn/service là đủ.

> **Lời khuyên Tech Lead**: Đừng lạm dụng Stored Procedure để chứa logic. Hãy dùng MySQL làm nơi lưu trữ bền vững và xử lý quan hệ dữ liệu. Tối ưu Index và Schema là 80% công việc tuning.
