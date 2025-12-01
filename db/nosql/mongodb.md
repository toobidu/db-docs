# MONGODB FROM ZERO TO TECH LEAD – PHIÊN BẢN CHI TIẾT NHẤT 2025

**Ngày cập nhật: 01/12/2025**
**Mục tiêu: Học xong bộ này = Tech Lead MongoDB thực chiến, không cần đọc thêm tài liệu nào khác**

---

## MỤC LỤC

1. [LEVEL 0: Tư duy Document & JSON](#level-0)
2. [LEVEL 1: Architecture (Replica Set & Oplog)](#level-1)
3. [LEVEL 2: CRUD & Query Language (Nâng cao)](#level-2)
4. [LEVEL 3: Indexing Strategy (ESR Rule)](#level-3)
5. [LEVEL 4: Aggregation Framework (Pipeline)](#level-4)
6. [LEVEL 5: Schema Design Patterns (Thực chiến)](#level-5)
7. [LEVEL 6: Transactions & Change Streams (Trigger)](#level-6)
8. [LEVEL 7: Sharding (Horizontal Scaling)](#level-7)
9. [LEVEL 8: Security & Schema Validation](#level-8)
10. [LEVEL 9: Monitoring & Troubleshooting](#level-9)
11. [LEVEL 10: Production Checklist & Tuning](#level-10)

---

<a name="level-0"></a>

## LEVEL 0 – Tư duy Document & JSON

_(Dành cho người mới bắt đầu)_

- **Flexible Schema**: Không có nghĩa là "No Schema". Nó nghĩa là bạn chịu trách nhiệm về Schema trong code của mình.
- **Embedding vs Referencing**:
  - **Embedding**: Join sẵn dữ liệu. Tối ưu cho Read. (Ví dụ: Order chứa luôn danh sách Item).
  - **Referencing**: Chuẩn hóa. Tối ưu cho Write, tránh trùng lặp. (Ví dụ: User và Order).
- **BSON**: Binary JSON. Hỗ trợ kiểu dữ liệu phong phú (Date, Decimal128, ObjectId).

---

        S1 -.->|Heartbeat| P
        S2 -.->|Heartbeat| P
        S1 <-->|Heartbeat| S2
    end
    Client[Client App] -->|Write/Read| P
    Client -.->|Read Preference: Secondary| S1
    Client -.->|Read Preference: Secondary| S2

    style P fill:#ff9900,stroke:#333,stroke-width:4px
    style S1 fill:#f9f,stroke:#333,stroke-width:2px
    style S2 fill:#f9f,stroke:#333,stroke-width:2px

````

### 2. Write Concern (w)

- `w: 1` (Default): Primary nhận là xong. Nhanh nhưng rủi ro.
- `w: "majority"`: Đa số node nhận mới xong. An toàn tuyệt đối (không mất data khi rollback).

---

<a name="level-2"></a>

## LEVEL 2 – CRUD & Query Language (Nâng cao)

### 1. Update Operators

- `$set`, `$unset`: Gán/Xóa field.
- `$inc`, `$mul`: Cộng/Nhân số học.
- `$push`, `$pull`, `$addToSet`: Thao tác mảng atomic.
- `$min`, `$max`: Chỉ update nếu giá trị mới nhỏ/lớn hơn.

### 2. Array Query

- `elemMatch`: Tìm document có phần tử mảng thỏa mãn _tất cả_ điều kiện con.

```javascript
// Tìm user có skill Java level > 8
db.users.find({
  skills: { $elemMatch: { name: "Java", level: { $gt: 8 } } },
});
````

---

<a name="level-3"></a>

## LEVEL 3 – Indexing Strategy (ESR Rule)

Quy tắc vàng **ESR**: **E**quality (Bằng) -> **S**ort (Sắp xếp) -> **R**ange (Khoảng).

### 1. Compound Index

- Thứ tự field cực kỳ quan trọng.
- Ví dụ: Query `find({ age: 25 }).sort({ name: 1 })`
  - Index `{ age: 1, name: 1 }`: Tốt (ES).
  - Index `{ name: 1, age: 1 }`: Kém (Sort trước Equality -> Phải scan nhiều).

### 2. Covered Query

- Query chỉ lấy field có trong Index -> Không cần đọc Document gốc -> Siêu nhanh.
- `db.users.find({ name: "Dung" }, { _id: 0, name: 1 })` (với index `name`).

---

<a name="level-4"></a>

## LEVEL 4 – Aggregation Framework (Pipeline)

Thay thế SQL phức tạp.

```mermaid
graph LR
    Input --> Match[($match) Filter]
    Match --> Group[($group) Aggregate]
    Group --> Lookup[($lookup) Join]
    Lookup --> Output
```

### Các Stage quan trọng

- `$match`: Filter sớm nhất có thể (để dùng Index).
- `$lookup`: Left Outer Join.
- `$unwind`: Tách mảng thành nhiều document (Flatten).
- `$bucket`: Phân nhóm theo khoảng (Histogram).
- `$merge`: Ghi kết quả sang collection khác (Materialized View).

---

<a name="level-5"></a>

## LEVEL 5 – Schema Design Patterns (Thực chiến)

### 1. Attribute Pattern

- Khi sản phẩm có nhiều thuộc tính động.
- Thay vì: `{ color: "red", size: "M", weight: "1kg" }`
- Dùng: `{ attrs: [ { k: "color", v: "red" }, { k: "size", v: "M" } ] }`
- Index: `{ "attrs.k": 1, "attrs.v": 1 }`.

### 2. Bucket Pattern (IoT)

- Gom nhiều sensor data vào 1 document theo giờ/phút.
- Giảm số lượng document, tối ưu index size.

### 3. Subset Pattern

- User có 1000 friend, nhưng chỉ cần hiển thị 5 friend mới nhất.
- Lưu 5 friend vào mảng trong User doc, 995 friend còn lại lưu bảng riêng.

---

<a name="level-6"></a>

## LEVEL 6 – Transactions & Change Streams (Trigger)

### 1. ACID Transactions (Multi-document)

- `session.startTransaction()`, `commitTransaction()`, `abortTransaction()`.
- **Lưu ý**: Chỉ dùng khi thực sự cần (chuyển tiền). Performance cost cao hơn single-doc operation.

### 2. Change Streams (Trigger thực chiến)

- Lắng nghe thay đổi (Insert/Update/Delete) realtime.
- Dùng để:
  - Sync data sang ElasticSearch/Redis.
  - Gửi Notification.
  - Audit Log.

```javascript
const changeStream = db.collection("orders").watch();
changeStream.on("change", (next) => {
  console.log("Có đơn hàng mới:", next.fullDocument);
});
```

---

<a name="level-7"></a>

## LEVEL 7 – Sharding (Horizontal Scaling)

### 1. Ranged Sharding

- Chia theo khoảng giá trị (VD: ID 0-1000, 1001-2000).
- Tốt cho Range query.
- Dễ bị **Hotspot** nếu insert tuần tự (Monotonically Increasing Key).

### 2. Hashed Sharding

- Băm Shard Key.
- Phân bố đều data.
- Tốt cho Write distribution.
- Không hỗ trợ Range query hiệu quả.

### 3. Zone Sharding

- Gắn data vào Shard cụ thể theo địa lý (Data Locality).
- VD: User VN lưu ở Shard VN, User US lưu ở Shard US.

---

<a name="level-8"></a>

## LEVEL 8 – Security & Schema Validation

### 1. Schema Validation

- MongoDB không bắt buộc schema, nhưng có thể **ép** schema.

```javascript
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name: { bsonType: "string" },
        email: { regex: /@/ },
      },
    },
  },
});
```

### 2. Encryption

- **Encryption at Rest**: Mã hóa file dữ liệu.
- **Client-Side Field Level Encryption (CSFLE)**: Mã hóa field nhạy cảm (thẻ tín dụng) _trước_ khi gửi lên DB. Admin DB cũng không đọc được.

---

<a name="level-9"></a>

## LEVEL 9 – Monitoring & Troubleshooting

### 1. Profiler & Explain

- `db.setProfilingLevel(1, { slowms: 100 })`: Log query chậm.
- `.explain("executionStats")`:
  - `totalKeysExamined` vs `totalDocsExamined`.
  - Nếu `totalDocsExamined` >> `nReturned` -> Query thiếu Index hoặc Index kém.

### 2. Current Op

- `db.currentOp()`: Xem query nào đang chạy, đang lock, đang chờ gì.
- `db.killOp(opid)`: Kill query treo.

---

<a name="level-10"></a>

## LEVEL 10 – Production Checklist & Tuning

### 1. OS Tuning

- **XFS Filesystem**: Bắt buộc cho WiredTiger engine.
- **Transparent Huge Pages (THP)**: Phải **Disable**. (Gây lag memory).
- **ulimit**: Tăng open files (64000+).
- **Swap**: Set swappiness về 1 (hạn chế swap).

### 2. Connection Pooling

- Đừng mở connection vô tội vạ.
- Node.js driver mặc định poolSize = 5. Production nên tăng lên 20-50 tùy load.

### 3. Indexing

- Xóa Index thừa (Unused Index). Index thừa làm chậm Write và tốn RAM.
- Index phải vừa đủ RAM (Working Set).

> **Lời khuyên Tech Lead**: Đừng mang tư duy SQL (Join, Normalization) vào MongoDB. Hãy nghĩ về **Access Pattern** (Cách ứng dụng đọc dữ liệu) để thiết kế Schema. "Data that is accessed together, should be stored together".
