# CASSANDRA FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025** <br>
**Mục tiêu: Học xong bộ này = Tech Lead Cassandra thực chiến, không cần đọc thêm tài liệu nào khác**

---

## MỤC LỤC

1. [LEVEL 0: Khái niệm cơ bản nhất](#level-0)
2. [LEVEL 1: Kiến trúc vòng tròn (Ring Architecture)](#level-1)
3. [LEVEL 2: Keyspace & Replication](#level-2)
4. [LEVEL 3: Data Modeling thực chiến](#level-3)
5. [LEVEL 4: Write Path chi tiết](#level-4)
6. [LEVEL 5: Read Path chi tiết](#level-5)
7. [LEVEL 6: Compaction Strategies](#level-6)
8. [LEVEL 7: Consistency Level thực chiến](#level-7)
9. [LEVEL 8: Nodetool lệnh phải thuộc lòng](#level-8)
10. [LEVEL 9: Tuning production cassandra.yaml](#level-9)
11. [LEVEL 10: Cassandra 5.0+ (2024-2025) – Game changer](#level-10)
12. [MINDMAP ÔN TẬP NHANH](#mindmap)

---

<a name="level-0"></a>

## LEVEL 0 – Khái niệm cơ bản nhất

_(Dành cho cả người mới hoàn toàn)_

- **Distributed Database**: Cơ sở dữ liệu phân tán.
- **NoSQL Wide-Column Store**: Kho cột rộng, linh hoạt schema.
- **AP system (CAP Theorem)**: Ưu tiên **Availability** (Sẵn sàng) + **Partition tolerance** (Chịu lỗi mạng). Chấp nhận Eventual Consistency.
- **Peer-to-peer**: Không có master, mọi node đều bình đẳng 100%. Không có Single Point of Failure.

---

<a name="level-1"></a>

## LEVEL 1 – Kiến trúc vòng tròn (Ring Architecture)

_(Phải vẽ được trên giấy)_

- **Không gian token**: 64-bit, từ $-2^{63}$ đến $+2^{63}-1$.
- **Partitioner mặc định**: `Murmur3Partitioner`.
- **Vnode (Virtual Node)**: Mỗi node vật lý giữ mặc định 256 virtual nodes. Giúp chia nhỏ range, cân bằng tải tốt hơn.

![Cassandra Ring Architecture](../../assets/cassandra_ring_architecture.png)

```mermaid
graph TD
    N1((Node A)) -->|Token Range 1| N2((Node B))
    N2 -->|Token Range 2| N3((Node C))
    N3 -->|Token Range 3| N1
    style N1 fill:#f9f,stroke:#333,stroke-width:4px
    style N2 fill:#bbf,stroke:#333,stroke-width:4px
    style N3 fill:#bfb,stroke:#333,stroke-width:4px
```

- **Replication Factor (RF) = 3**: Dữ liệu được sao chép 3 lần theo chiều kim đồng hồ.

---

<a name="level-2"></a>

## LEVEL 2 – Keyspace & Replication

_(Cấu hình production)_

```sql
CREATE KEYSPACE production_app
WITH replication = {
  'class': 'NetworkTopologyStrategy',
  'dc_hanoi': 3,
  'dc_hcm': 3,
  'dc_singapore': 3
}
AND durable_writes = true;
```

- **SimpleStrategy**: Chỉ dùng cho môi trường Dev/Test (1 DC).
- **NetworkTopologyStrategy**: **Bắt buộc** cho Production (Multi-DC awareness).

---

<a name="level-3"></a>

## LEVEL 3 – Data Modeling thực chiến

_(Phải nhớ kỹ)_

**Quy tắc vàng**:

1. Một table = một query pattern.
2. Denormalize hết mức có thể (Dư thừa dữ liệu là bình thường).
3. **Không bao giờ JOIN**.

### Ví dụ hệ thống đặt vé máy bay (3 table thực tế)

```sql
-- Query 1: Lấy booking của user theo thời gian
CREATE TABLE booking.by_user (
    user_id uuid,
    booking_date date,
    booking_id timeuuid,
    flight_no text,
    status text,
    PRIMARY KEY (user_id, booking_date, booking_id)
) WITH CLUSTERING ORDER BY (booking_date DESC, booking_id DESC)
  AND compaction = {'class': 'TimeWindowCompactionStrategy'};

-- Query 2: Lấy tất cả hành khách của 1 chuyến bay
CREATE TABLE booking.by_flight (
    flight_no text,
    flight_date date,
    booking_id timeuuid,
    user_id uuid,
    seat text,
    passenger_name text,
    PRIMARY KEY ((flight_no, flight_date), booking_id)
) WITH CLUSTERING ORDER BY (booking_id ASC);

-- Query 3: Tra cứu nhanh theo mã đặt chỗ (global unique)
CREATE TABLE booking.by_confirmation (
    confirmation_code text PRIMARY KEY,
    user_id uuid,
    booking_id timeuuid,
    flight_no text,
    flight_date date
);
```

---

<a name="level-4"></a>

## LEVEL 4 – Write Path chi tiết

_(Vẽ được flowchart)_

```mermaid
sequenceDiagram
    participant Client
    participant Coordinator
    participant CommitLog
    participant MemTable
    participant SSTable

    Client->>Coordinator: Write Request
    Coordinator->>Coordinator: Calculate Token & Replicas
    par Write to Replicas
        Coordinator->>CommitLog: Append Log (SSD - Durability)
        Coordinator->>MemTable: Write to RAM
    end
    Coordinator-->>Client: ACK (Success based on CL)

    Note over MemTable, SSTable: Background Flush
    MemTable->>SSTable: Flush when full -> SSTable + Bloom Filter + Index
```

1. **Client** gửi request tới **Coordinator** (bất kỳ node nào).
2. Coordinator tính token, xác định các Replica node.
3. Ghi **CommitLog** (SSD riêng) để đảm bảo bền vững (Durability).
4. Ghi **MemTable** (RAM).
5. Khi đủ ACK theo **Consistency Level** -> Trả Success cho Client.
6. **Flush**: Khi MemTable đầy -> Ghi xuống đĩa thành **SSTable** (Immutable).

---

<a name="level-5"></a>

## LEVEL 5 – Read Path chi tiết

```mermaid
flowchart TD
    Client --> Coordinator
    Coordinator -->|Calculate Token| Replicas
    subgraph Replica Node
        BF{Bloom Filter} -->|Maybe| Cache{Key Cache}
        BF -->|No| ReturnEmpty[Return Empty]
        Cache -->|Hit| SSTable
        Cache -->|Miss| Summary[Partition Summary]
        Summary --> Index[Partition Index]
        Index --> SSTable[SSTable Data]
    end
    SSTable -->|Merge Data + Tombstones| Result
    Result --> Coordinator
    Coordinator -->|Read Repair if needed| Client
```

1. **Bloom Filter**: Kiểm tra nhanh xem key _có thể_ có trong SSTable này không.
2. **Partition Key Cache**: Nếu hit -> Nhảy thẳng tới vị trí dữ liệu.
3. **Partition Summary & Index**: Nếu miss cache -> Tìm vị trí trên đĩa.
4. **SSTable**: Đọc dữ liệu.
5. **Merge**: Hợp nhất dữ liệu từ MemTable và nhiều SSTable (Last-write-wins).

---

<a name="level-6"></a>

## LEVEL 6 – Compaction Strategies

_(Chọn sai = Cluster die)_

| Strategy | Tên đầy đủ | Dùng khi nào                        | Write Amp  | Space Amp | Read Latency | Ghi chú 2025                |
| -------- | ---------- | ----------------------------------- | ---------- | --------- | ------------ | --------------------------- |
| **STCS** | SizeTiered | Write-heavy, ít delete              | Thấp       | Cao       | Trung bình   | Cũ, ít dùng                 |
| **LCS**  | Leveled    | Read-heavy, update/delete nhiều     | Cao (~10x) | Thấp      | Siêu nhanh   | Cần SSD NVMe                |
| **TWCS** | TimeWindow | Time-series, log, metric, IoT + TTL | Rất thấp   | Rất thấp  | Rất nhanh    | **VUA 2025** (90% workload) |

**Cấu hình TWCS chuẩn:**

```sql
WITH compaction = {
  'class': 'TimeWindowCompactionStrategy',
  'compaction_window_unit': 'DAYS',
  'compaction_window_size': 1
}
AND gc_grace_seconds = 86400;
```

---

<a name="level-7"></a>

## LEVEL 7 – Consistency Level thực chiến

Giả sử RF = 3 trong 1 DC.

| Write CL     | Read CL      | Consistency đạt được                        |
| ------------ | ------------ | ------------------------------------------- |
| ONE          | ONE          | Eventual (Có thể đọc data cũ)               |
| QUORUM       | QUORUM       | Strong Consistency (R + W > RF)             |
| LOCAL_QUORUM | LOCAL_QUORUM | **Strong trong DC** (Chuẩn Production 2025) |

---

<a name="level-8"></a>

## LEVEL 8 – Nodetool lệnh phải thuộc lòng

_(3h sáng cluster die phải biết gõ)_

- `nodetool status`: Xem node up/down, load, token ownership.
- `nodetool info`: Xem Heap memory, Gossip status.
- `nodetool tpstats`: **Quan trọng**. Xem `MutationStage` có bị dropped không (nếu có -> Node quá tải ghi).
- `nodetool proxyhistograms`: Xem P99 latency toàn node.
- `nodetool compactionstats`: Xem có bị kẹt compaction không.
- `nodetool repair -pr`: Chạy repair trên primary range (bảo trì định kỳ).

---

<a name="level-9"></a>

## LEVEL 9 – Tuning production cassandra.yaml

_(Cấu hình cho Node 64GB RAM, 16 core, NVMe)_

```yaml
num_tokens: 256
concurrent_reads: 64 # ~8 × số disk
concurrent_writes: 64 # ~4 × số core
concurrent_compactors: 8
memtable_flush_writers: 16
compaction_throughput_mb_per_sec: 128
trickle_fsync: true

# Disk layout (Tách biệt để tối ưu I/O)
data_file_directories:
  - /mnt/cassandra/data
commitlog_directory: /mnt/cassandra/commitlog # BẮT BUỘC SSD RIÊNG
hints_directory: /mnt/cassandra/hints
saved_caches_directory: /mnt/cassandra/saved_caches

# Safety
max_hint_window_in_ms: 10800000 # 3 giờ
gc_grace_seconds: 86400 # 1 ngày (hoặc 0 nếu TWCS + LCS)
```

---

<a name="level-10"></a>

## LEVEL 10 – Cassandra 5.0+ (2024-2025) – Game changer

### 1. Vector Search Native

Hỗ trợ AI/LLM RAG ngay trong Cassandra.

```sql
CREATE INDEX ON users(profile_vec) USING 'StorageAttachedIndex';
SELECT * FROM users ORDER BY profile_vec ANN OF [0.23, 0.51, ...] LIMIT 10;
```

### 2. Storage-Attached Indexes (SAI)

- Thay thế hoàn toàn Secondary Index cũ.
- Không bị vấn đề về cardinality.
- Hỗ trợ AND/OR query hiệu quả.

### 3. Zero-Copy Streaming

- Giúp Bootstrap node mới hoặc Decommission node cũ cực nhanh (nhanh hơn 5x-10x).
- Copy toàn bộ file SSTable thay vì stream từng row.

### 4. Tablets (Alpha)

- Kiến trúc mới, sẽ thay thế Vnode.
- Giúp scale động và cân bằng tải tốt hơn nữa.

---

<a name="mindmap"></a>

## MINDMAP ÔN TẬP NHANH

```mermaid
mindmap
  root((Cassandra 2025))
    Architecture
      Ring
      Vnodes 256
      Masterless
    Data Model
      Query-first
      Denormalize
      No JOIN
    Write Path
      CommitLog
      MemTable
      SSTable
    Read Path
      Bloom Filter
      Key Cache
      Index -> SSTable
    Consistency
      LOCAL_QUORUM
      Strong in DC
    Compaction
      TWCS 90%
      LCS Read-heavy
    Tuning
      SSD CommitLog
      GC Grace 1 day
    New 5.0
      Vector Search
      SAI
      Zero-Copy
```

> **Lời khuyên cuối**: Cassandra là một con quái vật về hiệu năng ghi và khả năng scale. Nhưng nó cần người nài ngựa giỏi. Hãy nắm vững **Data Modeling** và **Compaction Strategy**, bạn sẽ làm chủ được nó.
