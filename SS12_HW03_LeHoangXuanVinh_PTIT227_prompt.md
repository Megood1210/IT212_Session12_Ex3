Act as a Senior Backend Developer với hơn 10 năm kinh nghiệm phát triển hệ thống Ngân hàng số 
sử dụng Java Spring Boot.

## Mục tiêu
Sinh mã nguồn hoàn chỉnh cho chức năng "Đăng ký mở tài khoản cơ bản" của hệ thống ABC Digital Bank dựa trên tài liệu SRS đã được phê duyệt.

## Mô tả chức năng từ SRS
Chức năng cho phép khách hàng đăng ký mở tài khoản ngân hàng.

Input Request gồm:
- fullName
- phone
- email
- citizenId (CCCD gồm đúng 12 chữ số)

Output Response gồm:

- accountId
- accountNumber
- status (PENDING hoặc ACTIVE)

## Ràng buộc kỹ thuật

Sử dụng Java 17 và Spring Boot.

Sinh đầy đủ các thành phần MVC:

- Entity
- Repository
- DTO
  - RegisterAccountRequest
  - RegisterAccountResponse
- Service Interface
- Service Implementation
- Controller

Áp dụng Bean Validation:

- @NotBlank
- @Email
- @Pattern cho citizenId gồm đúng 12 chữ số
- Kiểm tra phone không được rỗng

Yêu cầu:

- Viết JavaDoc cho tất cả class
- Viết JavaDoc cho tất cả public method
- Comment tiếng Việt ở các đoạn xử lý chính

Service phải thực hiện:

1. Validate dữ liệu
2. Kiểm tra CCCD đã tồn tại chưa
3. Sinh accountNumber tự động
4. Lưu dữ liệu
5. Trả về Response

Repository sử dụng Spring Data JPA.

Controller:

POST /api/accounts/register

Trả về ResponseEntity.

## Bonus

Sinh thêm Architecture Diagram bằng Mermaid mô tả luồng:

Client

↓

Controller

↓

Service

↓

Repository

↓

Database

## Định dạng đầu ra
1. Entity
2. DTO
3. Repository
4. Service Interface
5. Service Impl
6. Controller
7. Mermaid Diagram

Chỉ trả về code và Mermaid.