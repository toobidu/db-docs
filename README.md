# 🚀 Backend Masterclass: From Zero to Tech Lead

> **Kho tàng kiến thức Backend thực chiến, từ cơ bản đến chuyên sâu (Architecture, Tuning, Scaling).**

Chào mừng bạn đến với bộ tài liệu **Backend Masterclass**. Đây không phải là những hướng dẫn "Hello World" cơ bản. Đây là lộ trình và kiến thức đúc kết để đưa bạn từ một Junior Developer trở thành một **Tech Lead** hoặc **Software Architect**.

Mỗi chủ đề được thiết kế theo cấu trúc **10 Levels**, đi sâu vào bản chất, kiến trúc (Architecture), tối ưu hiệu năng (Performance Tuning) và các bài toán thực tế (Production Use Cases).

---

## 📚 Mục Lục (Table of Contents)

### 🗄️ Database Systems

Làm chủ dữ liệu là làm chủ hệ thống.

#### 1. SQL (Relational Databases)

- **[PostgreSQL](./db/sql/postgresql.md)**: "The World's Most Advanced Open Source Relational Database". Học về Indexing (GIN, GiST), Partitioning, MVCC, và Tuning.
- **[MySQL](./db/sql/mysql.md)**: Hệ quản trị CSDL phổ biến nhất. (Đang cập nhật)
- **[SQL Server](./db/sql/sqlserver.md)**: Giải pháp Enterprise từ Microsoft. (Đang cập nhật)
- **[Oracle](./db/sql/oracle.md)**: Ông vua của các hệ thống Core Banking/Telecom. (Đang cập nhật)

#### 2. NoSQL (Non-Relational Databases)

- **[MongoDB](./db/nosql/mongodb.md)**: Document-oriented DB. Tư duy Schema Design, Aggregation Pipeline, và Sharding.
- **[Cassandra](./db/nosql/cassandradb.md)**: Wide-column Store. Thiết kế cho Write-heavy và High Availability (Masterless).

### ⚡ Caching & Distributed Systems

Tăng tốc độ và khả năng mở rộng của hệ thống.

- **[Redis](./cache/redis.md)**: Không chỉ là Cache. Làm chủ các cấu trúc dữ liệu (HyperLogLog, Geo, Bitmap), Distributed Lock (Redlock), và Lua Scripting.
- **[Hazelcast](./cache/hazelcast.md)**: In-Memory Data Grid (IMDG). Distributed Computing, Clustering, và CP Subsystem (Raft).

---

## 🎯 Triết Lý "Zero to Tech Lead"

Tài liệu trong repo này tập trung vào những gì?

1.  **Deep Dive Architecture**: Không chỉ biết dùng lệnh, mà phải hiểu nó chạy thế nào bên dưới (B-Tree vs LSM Tree, Single-threaded vs Multi-threaded).
2.  **Performance Tuning**: Tại sao query chậm? Làm sao để tối ưu RAM/CPU? Config nào quan trọng nhất?
3.  **Production Readiness**: High Availability (HA), Replication, Sharding, Disaster Recovery (DR).
4.  **Trade-offs**: Không có công nghệ nào hoàn hảo. Tech Lead là người biết chọn công nghệ phù hợp nhất cho bài toán (Redis vs Hazelcast, SQL vs NoSQL).

---

## 🛠️ Đóng Góp (Contribution)

Mọi đóng góp đều được hoan nghênh! Nếu bạn thấy có lỗi sai, hoặc muốn bổ sung thêm các chủ đề mới (Kafka, RabbitMQ, Elasticsearch, System Design...), hãy tạo **Pull Request** hoặc mở **Issue**.

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

> _Kiến thức là để chia sẻ. Hãy cùng nhau xây dựng cộng đồng Backend Việt Nam chất lượng cao!_ 🇻🇳
