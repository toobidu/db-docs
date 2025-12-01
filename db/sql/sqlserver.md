# SQL SERVER FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025**
**Mục tiêu: Học xong bộ này = Tech Lead SQL Server thực chiến, làm chủ T-SQL & Performance Tuning**

---

## MỤC LỤC

1. [LEVEL 0: Microsoft Ecosystem & T-SQL](#level-0)
2. [LEVEL 1: Architecture (Relational & Storage Engine)](#level-1)
3. [LEVEL 2: Storage Structure (Pages, Extents, Files)](#level-2)
4. [LEVEL 3: Indexing Strategy (Clustered vs Heap)](#level-3)
5. [LEVEL 4: Advanced T-SQL (Triggers, SP, CTE)](#level-4)
6. [LEVEL 5: Transactions & Locking (Blocking Problem)](#level-5)
7. [LEVEL 6: Partitioning (Sliding Window)](#level-6)
8. [LEVEL 7: Performance Tuning (Query Store, XEvents)](#level-7)
9. [LEVEL 8: High Availability (Always On AG)](#level-8)
10. [LEVEL 9: Security Features (RLS, Masking)](#level-9)
11. [LEVEL 10: Azure SQL & Modernization](#level-10)

---

<a name="level-0"></a>

## LEVEL 0 – Microsoft Ecosystem & T-SQL

- **Ecosystem**: Tích hợp cực mạnh với .NET, Visual Studio, Azure.
- **SSMS (SQL Server Management Studio)**: IDE quản lý DB tốt nhất thế giới.
- **T-SQL**: Bản mở rộng của SQL chuẩn. Hỗ trợ biến, vòng lặp, try-catch, transaction control mạnh mẽ.

---

<a name="level-1"></a>

## LEVEL 1 – Architecture

### 1. Relational Engine vs Storage Engine

![SQL Server Architecture](../../assets/sqlserver_architecture.svg)

```mermaid
graph TD
    subgraph Client Application
        App[App / SSMS] -->|TDS Protocol| SNI[SNI (Network Interface)]
    end

    subgraph SQL Server Engine
        SNI --> QP[Relational Engine (Query Processor)]

        subgraph Query Processor
            Parser[Parser] --> Optimizer[Optimizer]
            Optimizer -->|Cost-Based Plan| Executor[SQL Executor]
        end

        QP --> SE[Storage Engine]

        subgraph Storage Engine
            Executor <-->|Access Methods| Access[Access Methods]
            Access <-->|Read/Write Pages| BP[Buffer Pool (RAM)]
            Access -->|Write Log| TM[Transaction Manager]
        end

        TM -->|Write-Ahead Logging| LogCache[Log Buffer]
    end

    subgraph Disk Subsystem
        BP <-->|Checkpoint/Lazy Writer| MDF[(Data Files .mdf)]
        LogCache -->|Flush| LDF[(Log Files .ldf)]
    end

    style QP fill:#d4e1f5,stroke:#333,stroke-width:2px
    style SE fill:#e1f5d4,stroke:#333,stroke-width:2px
    style BP fill:#ff9,stroke:#333,stroke-width:2px
```

- **Relational Engine**: "Bộ não". Tính toán cách lấy dữ liệu (Execution Plan).
- **Storage Engine**: "Tay chân". Thực hiện đọc/ghi đĩa, quản lý lock.

---

<a name="level-2"></a>

## LEVEL 2 – Storage Structure

### 1. Files

- **.mdf (Primary)**: Chứa System Tables và Data.
- **.ndf (Secondary)**: Chứa Data (để chia tải I/O ra nhiều ổ đĩa).
- **.ldf (Log)**: Transaction Log. **Sống còn**. SQL Server ghi Log trước (Write-Ahead Logging) rồi mới ghi Data.

### 2. Pages & Extents

- **Page**: 8KB. Đơn vị I/O nhỏ nhất.
- **Extent**: 64KB (8 pages). Đơn vị cấp phát không gian.

---

<a name="level-3"></a>

## LEVEL 3 – Indexing Strategy (Clustered vs Heap)

### 1. Heap Table

- Bảng không có Clustered Index. Dữ liệu nằm lộn xộn.
- Tìm kiếm = **Table Scan** (Đọc hết bảng). Rất chậm.

### 2. Clustered Index

- Sắp xếp dữ liệu vật lý theo Key.
- **Bảng chính là Clustered Index**.
- Mỗi bảng chỉ có **1** Clustered Index (thường là PK).

### 3. Non-Clustered Index

- Một B-Tree riêng. Lá chứa pointer trỏ về dòng dữ liệu thật (RID hoặc Clustered Key).
- Cần **Key Lookup** để lấy dữ liệu đầy đủ.
- **Include Columns**: `CREATE INDEX ... INCLUDE (ColA, ColB)` -> Giúp tạo Covering Index mà không làm tăng kích thước cây B-Tree (chỉ lưu ở lá).

---

<a name="level-4"></a>

## LEVEL 4 – Advanced T-SQL (Triggers, SP, CTE)

### 1. Stored Procedures (SP)

- Pre-compiled. Plan được cache -> Nhanh.
- Bảo mật tốt (Chỉ cấp quyền Exec).
- **Parameter Sniffing**: Vấn đề kinh điển khi Plan cũ (tạo cho tham số A) chạy chậm với tham số B.
  - Fix: `OPTION (RECOMPILE)` hoặc dùng biến local.

### 2. Triggers

- **AFTER Trigger**: Chạy sau khi Insert/Update xong.
- **INSTEAD OF Trigger**: Chạy _thay vì_ lệnh Insert/Update. Dùng để update View phức tạp.
- Dùng bảng ảo `INSERTED` và `DELETED` để truy cập dữ liệu cũ/mới.

```sql
CREATE TRIGGER trg_AuditUser
ON Users
AFTER UPDATE
AS
BEGIN
    INSERT INTO UserAudit (UserId, OldName, NewName, ChangedDate)
    SELECT i.Id, d.Name, i.Name, GETDATE()
    FROM inserted i
    JOIN deleted d ON i.Id = d.Id;
END;
```

### 3. CTE (Common Table Expressions)

- `WITH CTE_Name AS (...)`. Giúp code dễ đọc hơn Subquery lồng nhau.

---

<a name="level-5"></a>

## LEVEL 5 – Transactions & Locking (Blocking Problem)

### 1. Locking Hell (Mặc định)

- SQL Server mặc định dùng **Read Committed** nhưng implementation là **Pessimistic Locking**.
- **Reader block Writer**. **Writer block Reader**.
- Dẫn đến tình trạng treo ứng dụng (Blocking) khi tải cao.

### 2. Giải pháp: RCSI

- **Read Committed Snapshot Isolation**.
- Bật lên: `ALTER DATABASE MyDb SET READ_COMMITTED_SNAPSHOT ON`.
- Biến SQL Server thành **Optimistic Locking** (giống Oracle/Postgres). Reader đọc version cũ, không bị block bởi Writer.

---

<a name="level-6"></a>

## LEVEL 6 – Partitioning

- **Partition Function**: Chia theo tiêu chí nào (VD: Ngày tháng).
- **Partition Scheme**: Lưu ở đâu (Filegroup nào).
- **Sliding Window**: Kỹ thuật xóa data cũ cực nhanh.
  1. Tạo partition mới cho tháng tới.
  2. `SWITCH PARTITION` tháng cũ nhất sang bảng Archive (Metadata operation, < 1s).
  3. Drop bảng Archive.

---

<a name="level-7"></a>

## LEVEL 7 – Performance Tuning (Query Store, XEvents)

### 1. Query Store (Thần thánh)

- "Hộp đen" ghi lại lịch sử query và plan.
- Tự động phát hiện **Plan Regression** (Hôm qua chạy nhanh, hôm nay chạy chậm do đổi plan).
- Cho phép **Force Plan** (Ép dùng plan cũ tốt hơn).

### 2. Extended Events (XEvents)

- Thay thế SQL Profiler (nặng nề).
- Trace nhẹ nhàng, bắt Deadlock, Long running query, Wait stats.

---

<a name="level-8"></a>

## LEVEL 8 – High Availability (Always On AG)

### Always On Availability Groups

- Giải pháp HA/DR tốt nhất.
- **Primary Replica**: Read/Write.
- **Secondary Replica**: Read-only (để chạy report, backup).
- **Listener**: IP ảo. App kết nối vào Listener, tự động trỏ tới Primary hiện tại.

---

<a name="level-9"></a>

## LEVEL 9 – Security Features

### 1. Row-Level Security (RLS)

- User A chỉ thấy dòng của User A.
- Cấu hình bằng `SECURITY POLICY` trong DB. App không cần sửa `WHERE`.

### 2. Dynamic Data Masking

- Che giấu dữ liệu nhạy cảm (Email, Credit Card) với user thường.
- `Email VARCHAR(100) MASKED WITH (FUNCTION = 'email()')`.

---

<a name="level-10"></a>

## LEVEL 10 – Azure SQL & Modernization

### 1. Azure SQL Database

- PaaS. Không lo backup, patch, OS.
- **Intelligent Performance**: Tự động tạo/xóa index dựa trên workload.

### 2. Hyperscale

- Kiến trúc Cloud-native. Tách rời Compute và Storage.
- Scale storage tới 100TB. Restore DB 50TB trong vài phút (nhờ Snapshot).

> **Lời khuyên Tech Lead**: SQL Server là hệ quản trị CSDL "sướng" nhất cho Developer vì tool quá xịn. Hãy tận dụng **Query Store** để monitor và **RCSI** để giải quyết vấn đề locking.
