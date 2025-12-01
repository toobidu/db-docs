# HAZELCAST FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025**
**Mục tiêu: Học xong bộ này = Tech Lead Hazelcast, làm chủ In-Memory Data Grid (IMDG) cho hệ thống phân tán**

---

## MỤC LỤC

1. [LEVEL 0: Hazelcast vs Redis - Khi nào dùng cái nào?](#level-0)
2. [LEVEL 1: Distributed Data Structures (Map, Set, List, Queue)](#level-1)
3. [LEVEL 2: Clustering & Data Partitioning (Sharding tự động)](#level-2)
4. [LEVEL 3: Distributed Computing (Mang code tới dữ liệu)](#level-3)
5. [LEVEL 4: Near Cache (Client-side Caching)](#level-4)
6. [LEVEL 5: CP Subsystem (Strong Consistency - Raft)](#level-5)
7. [LEVEL 6: Event Listeners & Interceptors (Reactive)](#level-6)
8. [LEVEL 7: Querying & Indexing (SQL-like)](#level-7)
9. [LEVEL 8: WAN Replication (Multi-site Disaster Recovery)](#level-8)
10. [LEVEL 9: Persistence (Hot Restart Store)](#level-9)
11. [LEVEL 10: Spring Boot Integration & Best Practices](#level-10)

---

<a name="level-0"></a>

## LEVEL 0 – Hazelcast vs Redis - Khi nào dùng cái nào?

- **Redis**: Cấu trúc dữ liệu trên RAM, đơn luồng, viết bằng C. Phù hợp Cache thuần, tốc độ cực cao, cấu trúc dữ liệu đơn giản.
- **Hazelcast**: In-Memory Data Grid (IMDG), đa luồng, viết bằng Java.
  - **Nhúng (Embedded)**: Chạy ngay trong process Java của ứng dụng (Siêu nhanh, không network latency).
  - **Distributed Computing**: Gửi code (Runnable) đến các node chứa data để chạy (MapReduce).
  - **Java-native**: Tích hợp cực sâu với Java Collections.

> **Chọn Hazelcast khi**: Bạn code Java, cần Distributed Computing, cần Strong Consistency (CP), hoặc muốn mô hình Embedded không cần cài server riêng.

---

<a name="level-1"></a>

## LEVEL 1 – Distributed Data Structures

Hazelcast cài đặt lại các Interface chuẩn của Java nhưng phân tán trên nhiều máy.

### 1. IMap (Distributed Map)

- Giống `java.util.Map` nhưng data nằm rải rác trên cluster.
- Hỗ trợ `lock()`, `putIfAbsent()`, `eviction`.

### 2. MultiMap

- Một key chứa nhiều value.

### 3. IQueue & ITopic

- **IQueue**: Distributed Queue (FIFO). Đảm bảo thứ tự.
- **ITopic**: Pub/Sub (One-to-Many).

---

<a name="level-2"></a>

## LEVEL 2 – Clustering & Data Partitioning

### 1. Auto-Discovery

- Các node Hazelcast tự tìm thấy nhau (Multicast, TCP/IP, Kubernetes, AWS).
- Thêm node mới -> Data tự động cân bằng lại (Rebalancing) mà không dừng hệ thống.

### 2. Partitioning Logic

- Mặc định chia 271 partitions.
- Key được hash để quyết định nằm ở partition nào.
- **Backup**: Mỗi partition có bản sao ở node khác (High Availability). Node chết, data không mất.

```mermaid
graph LR
    Client -->|Put Key A| Node1[Node 1: Part 1, Backup 2]
    Client -->|Put Key B| Node2[Node 2: Part 2, Backup 1]
    Node1 -.->|Sync Backup| Node2
    Node2 -.->|Sync Backup| Node1
```

---

<a name="level-3"></a>

## LEVEL 3 – Distributed Computing (Killer Feature)

Khác biệt lớn nhất với Redis: **Mang tính toán đến nơi chứa dữ liệu** (thay vì kéo dữ liệu về để tính).

### 1. EntryProcessor

- Gửi logic update vào node giữ key.
- **Atomic**: Không cần lock key, xử lý ngay trên thread giữ key.
- **Hiệu năng**: Nhanh hơn `get` -> `modify` -> `put` rất nhiều.

### 2. ExecutorService

- Chạy task đa luồng trên toàn bộ cluster.

---

<a name="level-4"></a>

## LEVEL 4 – Near Cache (Client-side Caching)

- Cache cục bộ ngay tại phía Client (hoặc App Server).
- **Lợi ích**: Read cực nhanh (Microsecond) vì không cần Network Call.
- **Cơ chế**: Khi data ở Server thay đổi, Server gửi invalidation message để Client xóa cache cũ.

---

<a name="level-5"></a>

## LEVEL 5 – CP Subsystem (Strong Consistency)

Mặc định Hazelcast là **AP** (Availability & Partition Tolerance). Nhưng nó có module **CP** dựa trên thuật toán **Raft**.

### 1. FencedLock

- Distributed Lock an toàn hơn lock thường (tránh trường hợp zombie process).

### 2. AtomicLong / AtomicReference

- Đếm số, update giá trị atomic tuyệt đối chính xác trên môi trường phân tán.

---

<a name="level-6"></a>

## LEVEL 6 – Event Listeners & Interceptors

### 1. EntryListener

- Lắng nghe sự kiện: EntryAdded, EntryUpdated, EntryRemoved, EntryExpired.
- Dùng để trigger logic khi cache thay đổi.

### 2. Interceptor

- Can thiệp vào quá trình `put`/`get` trước khi nó thực sự xảy ra (VD: Validate data, Log audit).

---

<a name="level-7"></a>

## LEVEL 7 – Querying & Indexing

### 1. Predicates (SQL-like Query)

- Query trên Map values.
- `map.values(Predicates.sql("age > 20 AND active = true"))`.

### 2. Indexing

- Đánh Index cho field trong Value để query nhanh.
- Hỗ trợ Sorted Index, Hash Index, Bitmap Index.

---

<a name="level-8"></a>

## LEVEL 8 – WAN Replication

- Replicate data giữa 2 cluster ở 2 Data Center khác nhau (VD: HN và HCM).
- Dùng cho Disaster Recovery (DR).
- Enterprise Feature (Bản trả phí hoặc bản Open Source giới hạn).

---

<a name="level-9"></a>

## LEVEL 9 – Persistence (Hot Restart Store)

- Lưu trạng thái RAM xuống đĩa.
- Khi restart cluster (hoặc crash), load lại data cực nhanh vào RAM.
- Không cần load lại từ Database gốc (tránh Cache Stampede).

---

<a name="level-10"></a>

## LEVEL 10 – Spring Boot Integration & Best Practices

### 1. Spring Cache

- Dùng annotation `@Cacheable`, `@CacheEvict` với Hazelcast làm backend.
- Cấu hình dễ dàng với `hazelcast.yaml`.

### 2. Best Practices

- **Serialization**: Dùng `Portable` hoặc `DataSerializable` thay vì Java Serialization mặc định (chậm và tốn CPU).
- **Split-Brain Protection**: Cấu hình Quorum để tránh 2 nửa cluster hoạt động độc lập khi mất mạng.
- **Graceful Shutdown**: Luôn shutdown node đúng cách để data kịp migrate sang node khác.

> **Lời khuyên Tech Lead**: Nếu hệ thống của bạn là **Java Microservices**, hãy cân nhắc Hazelcast Embedded. Nó biến các service của bạn thành một "siêu máy tính" chia sẻ RAM với nhau, tốc độ giao tiếp là tốc độ RAM, bỏ qua hoàn toàn network overhead của Redis.
