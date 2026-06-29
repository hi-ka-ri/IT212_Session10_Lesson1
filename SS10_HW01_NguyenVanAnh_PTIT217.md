# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án được chọn

**Chọn phương án B**

> Khởi tạo workspace trong Antigravity (version 1.23+), index toàn bộ thư mục Guai-api và sử dụng prompt để AI phân tích toàn bộ luồng xử lý Checkout Flow.

---

# Lý do lựa chọn phương án B

Phương án B là lựa chọn tối ưu nhất vì tận dụng đầy đủ khả năng của Antigravity trong việc phân tích hệ thống có quy mô lớn.

### 1. Hiểu được toàn bộ hệ thống

- Antigravity thực hiện index toàn bộ source code.
- AI có thể theo dõi luồng xử lý xuyên suốt giữa nhiều tầng:
    - Controller
    - Service
    - Repository
    - Security Filter
    - Entity
    - DTO
    - Configuration
- Không bị giới hạn trong phạm vi của một file.

---

### 2. Giữ đầy đủ Context

Checkout Flow không nằm trong một file duy nhất mà trải dài qua nhiều thành phần.

Antigravity có thể:

- hiểu quan hệ giữa các class
- theo dõi lời gọi hàm (Method Call)
- hiểu dependency
- phân tích business flow hoàn chỉnh

Nhờ đó AI không bị mất ngữ cảnh (Context Loss).

---

### 3. Sinh tài liệu SRS chính xác hơn

Prompt yêu cầu:

- Pre-conditions
- Main Flow
- Exceptions

Antigravity sẽ tổng hợp logic nghiệp vụ từ toàn bộ hệ thống thay vì chỉ mô tả từng đoạn code riêng lẻ.

Kết quả gần với tài liệu mà Business Analyst hoặc System Analyst cần.

---

### 4. Tiết kiệm thời gian

Không cần:

- mở từng file
- copy code
- đọc thủ công
- ghép logic

AI tự động phân tích toàn bộ source code.

---

### 5. Phù hợp với nội dung Session 10

Session 10 hướng tới:

- Workspace AI
- Codebase Indexing
- Context-aware AI
- Repository-level Analysis
- AI hỗ trợ Software Engineering

Phương án B khai thác đúng toàn bộ các tính năng trên.

---

# Phân tích nhược điểm của phương án A

## Phương án A

> Mở từng file trong VSCode và dùng GitHub Copilot Chat giải thích từng đoạn code.

### Ưu điểm

- Nhanh với file nhỏ.
- Giải thích từng đoạn code khá chính xác.
- Không cần upload toàn bộ project.

---

### Nhược điểm

#### 1. Mất Context

Copilot chủ yếu nhìn thấy:

- file đang mở
- đoạn code được chọn

Nó không biết:

- controller gọi service nào
- service gọi repository nào
- filter ảnh hưởng như thế nào

=> Không hiểu toàn bộ Checkout Flow.

---

#### 2. Phải tự ghép logic

Sau khi AI giải thích:

- Controller
- Service
- Repository
- Filter

Người dùng vẫn phải:

- đọc
- đối chiếu
- ghép lại

Rất dễ sai sót.

---

#### 3. Không phù hợp với SRS

Copilot chủ yếu:

- giải thích code

Không tự động:

- tổng hợp nghiệp vụ
- viết Use Case
- viết Business Flow

---

### Rủi ro lớn nhất

**Context Loss**

AI chỉ nhìn thấy từng phần của hệ thống.

Do đó:

- bỏ sót bước
- sai thứ tự xử lý
- thiếu điều kiện nghiệp vụ

---

# Phân tích nhược điểm của phương án C

## Phương án C

> Copy 5 file Java rồi dán vào ChatGPT hoặc Gemini.

### Ưu điểm

- Dễ thực hiện.
- Không cần cài đặt công cụ.
- AI có thể viết tài liệu khá tốt nếu dữ liệu đầy đủ.

---

### Nhược điểm

#### 1. Giới hạn Context Window

ChatGPT hoặc Gemini chỉ xử lý được lượng token nhất định.

Nếu project lớn:

- phải cắt bớt code
- chia nhiều lần

=> mất thông tin.

---

#### 2. Không có Code Index

ChatGPT không biết:

- project còn file nào
- class nào đang được gọi
- dependency injection
- cấu trúc package

Chỉ nhìn thấy đúng phần code được dán.

---

#### 3. Dễ bỏ sót nghiệp vụ

Nếu quên copy:

- Security Filter
- Utility
- Validation
- Exception Handler

AI sẽ không biết chúng tồn tại.

Tài liệu sinh ra sẽ thiếu logic.

---

#### 4. Không theo dõi được thay đổi

Mỗi lần source code thay đổi phải:

- copy lại
- dán lại
- yêu cầu AI phân tích lại

Không phù hợp với dự án lớn.

---

### Rủi ro lớn nhất

**Context Loss**

Nguyên nhân:

- chỉ có một phần source code
- thiếu dependency
- thiếu quan hệ giữa các class
- thiếu cấu trúc project

Dẫn đến:

- sai Business Flow
- thiếu bước xác thực JWT
- thiếu kiểm tra dữ liệu
- thiếu xử lý Exception

---

# So sánh ba phương án

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|-----------|-------------|-------------|-------------|
| Hiểu toàn bộ project | ❌ | ✅ | ❌ |
| Phân tích nhiều file cùng lúc | ❌ | ✅ | ⚠️ |
| Giữ Context đầy đủ | ❌ | ✅ | ⚠️ |
| Sinh tài liệu SRS | ⚠️ | ✅ | ⚠️ |
| Phù hợp dự án lớn | ❌ | ✅ | ❌ |
| Đúng mục tiêu Session 10 | ❌ | ✅ | ❌ |

---

# Kết luận

Phương án **B** là lựa chọn tối ưu nhất.

Lý do:

- Có khả năng index toàn bộ mã nguồn.
- Hiểu được quan hệ giữa các thành phần của hệ thống.
- Hạn chế tối đa hiện tượng **Context Loss**.
- Tự động tổng hợp luồng nghiệp vụ hoàn chỉnh.
- Sinh tài liệu SRS chính xác và đầy đủ.
- Khai thác đúng sức mạnh của Antigravity được học trong Session 10.

Trong khi đó:

- **Phương án A** chỉ phù hợp khi cần giải thích từng đoạn mã nhỏ, không thích hợp để phân tích nghiệp vụ tổng thể.
- **Phương án C** tuy dễ thực hiện nhưng dễ mất ngữ cảnh do giới hạn token và không có khả năng hiểu toàn bộ cấu trúc dự án.