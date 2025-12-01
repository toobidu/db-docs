# REDIS FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025**
**Mục tiêu: Học xong bộ này = Tech Lead Redis thực chiến, tối ưu hiệu năng hệ thống triệu request**

---

## MỤC LỤC

1. [LEVEL 0: "Not Just A Cache" - Tư duy đúng về Redis](#level-0)
2. [LEVEL 1: Core Data Types (String, Hash, List, Set, ZSet)](#level-1)
3. [LEVEL 2: Advanced Data Types (Bitmap, HyperLogLog, Geo)](#level-2)
4. [LEVEL 3: Persistence (RDB vs AOF - Đừng để mất dữ liệu)](#level-3)
5. [LEVEL 4: Architecture (Sentinel vs Cluster)](#level-4)
6. [LEVEL 5: Caching Patterns & Eviction Policies](#level-5)
7. [LEVEL 6: Transactions & Lua Scripting (Atomicity)](#level-6)
8. [LEVEL 7: Pub/Sub & Streams (Message Broker)](#level-7)
9. [LEVEL 8: Distributed Locking (Redlock)](#level-8)
10. [LEVEL 9: Performance Tuning (Pipeline, Big Keys)](#level-9)
11. [LEVEL 10: Redis Modules (RedisJSON, RediSearch)](#level-10)

---

<a name="level-0"></a>

## LEVEL 0 – "Not Just A Cache" - Tư duy đúng về Redis

- **In-Memory Data Structure Store**: Redis không chỉ là Cache (Key-Value đơn giản). Nó là một "kho cấu trúc dữ liệu" nằm trên RAM.
- **Single-threaded**: Redis xử lý command trên 1 thread chính (Main Event Loop).
  - **Ưu điểm**: Không có race condition, không context switch, cực nhanh.
  - **Nhược điểm**: Một lệnh chậm (O(N)) sẽ block toàn bộ server. -> **Tuyệt đối tránh lệnh O(N) trên keys lớn**.

---

<a name="level-1"></a>

## LEVEL 1 – Core Data Types

### 1. String

- Cơ bản nhất. Dùng cho Cache HTML, Session, Counter.
- `SET`, `GET`, `INCR`, `DECR`, `SETNX` (Distributed Lock đơn giản).

### 2. Hash

- Lưu Object (User Profile). Tiết kiệm RAM hơn lưu String JSON.
- `HSET`, `HGET`, `HGETALL`.

### 3. List

- Linked List. Dùng cho Queue (Job Queue), Timeline (Twitter).
- `LPUSH`, `RPOP` (Queue), `LPUSH`, `LPOP` (Stack).

### 4. Set

- Tập hợp không trùng lặp. Dùng cho Tags, Friends, IP Blacklist.
- `SADD`, `SISMEMBER` (Check tồn tại O(1)), `SINTER` (Tìm điểm chung).

### 5. Sorted Set (ZSet)

- Set có kèm Score. Dùng cho Leaderboard (BXH), Priority Queue.
- `ZADD`, `ZRANGE` (Lấy Top), `ZRANK` (Lấy thứ hạng).

---

<a name="level-2"></a>

## LEVEL 2 – Advanced Data Types

### 1. Bitmap

- Thao tác trên từng bit.
- **Use case**: Điểm danh 1 triệu user online/offline mỗi ngày. Chỉ tốn ~128KB.
- `SETBIT`, `GETBIT`, `BITCOUNT`.

### 2. HyperLogLog

- Đếm số lượng phần tử duy nhất (Cardinality) với sai số thấp (<1%).
- **Use case**: Đếm Unique Visitors (UV) website lớn. Tốn cực ít RAM (12KB cố định).
- `PFADD`, `PFCOUNT`.

### 3. Geospatial

- Lưu tọa độ (Kinh độ, Vĩ độ).
- **Use case**: Tìm quán ăn gần đây (Grab/Uber).
- `GEOADD`, `GEORADIUS`.

---

<a name="level-3"></a>

## LEVEL 3 – Persistence (RDB vs AOF)

Redis lưu trên RAM, tắt máy là mất? Không nếu cấu hình đúng.

### 1. RDB (Redis Database) - Snapshot

- Chụp ảnh dữ liệu theo chu kỳ (VD: 5 phút/lần).
- **Ưu**: File gọn nhẹ, restore nhanh.
- **Nhược**: Mất dữ liệu giữa các lần chụp (tối đa 5 phút).

### 2. AOF (Append Only File) - Log

- Ghi log mọi lệnh Write vào file.
- **Ưu**: An toàn, mất tối đa 1 giây (fsync everysec).
- **Nhược**: File to, restore chậm hơn RDB.

> **Best Practice**: Bật cả hai (Hybrid). RDB để backup, AOF để đảm bảo data.

---

<a name="level-4"></a>

## LEVEL 4 – Architecture (Sentinel vs Cluster)

### 1. Replication (Master-Slave)

- 1 Master (Write/Read), nhiều Slave (Read Only).
- Dùng để Scale Read.

### 2. Sentinel (High Availability)

- Giám sát Master. Nếu Master chết, tự bầu Slave lên làm Master.
- Không chia tải Write (vẫn chỉ 1 Master).

### 3. Redis Cluster (Horizontal Scaling)

- **Sharding**: Chia data ra nhiều node (16384 hash slots).
- Multi-Master. Scale cả Write và Read.
- Client cần hỗ trợ Cluster protocol.

```mermaid
graph TD
    Client -->|Hash Slot 0-5000| Master1
    Client -->|Hash Slot 5001-10000| Master2
    Client -->|Hash Slot 10001-16383| Master3
    Master1 -.-> Slave1
    Master2 -.-> Slave2
    Master3 -.-> Slave3
```

---

<a name="level-5"></a>

## LEVEL 5 – Caching Patterns & Eviction Policies

### 1. Caching Patterns

- **Cache-Aside (Lazy Loading)**: App check Cache -> Miss -> DB -> Set Cache. (Phổ biến nhất).
- **Write-Through**: App ghi Cache -> Cache ghi DB.
- **Write-Back (Write-Behind)**: App ghi Cache -> Cache ghi DB sau (Async). Rủi ro mất data nhưng Write cực nhanh.

### 2. Eviction Policies (Khi đầy RAM)

- `noeviction`: Báo lỗi (Mặc định).
- `allkeys-lru`: Xóa key ít dùng nhất (Bất kể có hết hạn hay không). **(Khuyên dùng cho Cache thuần)**.
- `volatile-lru`: Chỉ xóa key có set TTL.
- `allkeys-lfu`: Xóa key ít được truy cập thường xuyên nhất (Tốt hơn LRU trong một số case).

---

<a name="level-6"></a>

## LEVEL 6 – Transactions & Lua Scripting

### 1. Transactions (MULTI/EXEC)

- Gom nhiều lệnh chạy tuần tự.
- **Không phải ACID** như SQL. Nếu 1 lệnh lỗi, các lệnh khác vẫn chạy (không Rollback).

### 2. Lua Scripting (Atomicity)

- Gửi đoạn code Lua lên Redis thực thi.
- **Atomic**: Đảm bảo đoạn script chạy xong mới chạy lệnh khác.
- Dùng để viết logic phức tạp cần tính toàn vẹn (VD: Rate Limiter, Inventory Check).

```lua
-- Ví dụ Rate Limit đơn giản
local current = redis.call('INCR', KEYS[1])
if tonumber(current) == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[1])
end
return current
```

---

<a name="level-7"></a>

## LEVEL 7 – Pub/Sub & Streams

### 1. Pub/Sub (Fire & Forget)

- Gửi tin nhắn cho nhiều Subscriber.
- **Nhược**: Subscriber offline là mất tin. Không lưu tin nhắn.

### 2. Redis Streams (Log Data Structure)

- Giống Kafka thu nhỏ.
- Lưu tin nhắn, hỗ trợ Consumer Group (nhiều worker cùng xử lý).
- **Use case**: Event Sourcing, Message Queue bền vững.

---

<a name="level-8"></a>

## LEVEL 8 – Distributed Locking (Redlock)

- Khi nhiều instance cùng muốn sửa 1 resource.
- Dùng `SET resource_name my_random_value NX PX 30000`.
- **Redlock Algorithm**: Thuật toán an toàn để lock trên Redis Cluster (Lock trên đa số node).

---

<a name="level-9"></a>

## LEVEL 9 – Performance Tuning

### 1. Pipelining

- Gửi 100 lệnh 1 lúc thay vì gửi 100 lần (Giảm RTT - Round Trip Time).
- Tăng throughput lên 10-50 lần.

### 2. Big Keys Problem

- Key chứa Value quá lớn (List 1 triệu item, Hash 1GB).
- Xóa hoặc đọc Big Key sẽ block Redis (vì đơn luồng).
- **Giải pháp**: Chia nhỏ (Sharding thủ công), dùng `UNLINK` (xóa async) thay vì `DEL`.

### 3. Slowlog

- `slowlog get 10`: Xem 10 lệnh chạy chậm nhất.

---

<a name="level-10"></a>

## LEVEL 10 – Redis Modules

Redis có thể cài thêm Module để mở rộng tính năng:

1. **RedisJSON**: Lưu và query JSON native (nhanh hơn lưu String).
2. **RediSearch**: Full-text Search engine (nhanh hơn Elastic cho data nhỏ/vừa).
3. **RedisGraph**: Graph Database.
4. **RedisBloom**: Bloom Filter (Check tồn tại xác suất).

> **Lời khuyên Tech Lead**:
>
> 1. **Đừng dùng `KEYS *`** trên Production. Dùng `SCAN`.
> 2. Luôn set **TTL** (Time To Live) cho Cache key. Đừng để rác vĩnh viễn.
> 3. Hiểu rõ **Single-threaded**. Một lệnh O(N) như `HGETALL` trên Hash lớn có thể giết chết hệ thống.
> 4. Redis cực nhanh, bottleneck thường là **Network Bandwidth**, không phải CPU.
