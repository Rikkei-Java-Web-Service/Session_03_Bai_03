# Bài tập 3: Thực hành với Postman (dùng API mẫu)

## Mục tiêu
Làm quen Postman thông qua API giả lập [https://jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com) (không cần tự tạo backend).

## Các bước thực hiện

### 1. GET tất cả bài viết
- **URL**: `https://jsonplaceholder.typicode.com/posts`
- **Method**: GET
- **Kết quả**: Nhấn Send -> status 200 OK, body trả về mảng JSON gồm 100 bài viết. Xem tab Headers thấy Content-Type: application/json.

### 2. GET một bài viết cụ thể
- **URL**: `https://jsonplaceholder.typicode.com/posts/1`
- **Method**: GET
- **Kết quả**: Nhấn Send -> chỉ nhận object của bài viết id=1.

### 3. POST tạo bài viết mới
- **URL**: `https://jsonplaceholder.typicode.com/posts`
- **Method**: POST
- **Body**: chọn `raw` -> `JSON`, sau đó nhập:
  ```json
  {
    "title": "Bai tap Postman",
    "body": "Noi dung bai viet",
    "userId": 1
  }
  ```
- **Kết quả**: Gửi -> status 201 Created, response trả về object kèm id mới (ví dụ id: 101).

### 4. DELETE một bài viết
- **URL**: `https://jsonplaceholder.typicode.com/posts/1`
- **Method**: DELETE
- **Kết quả**: Gửi -> status 200 OK (API giả lập vẫn trả 200 dù không xóa thật).

## Kết quả
- Toàn bộ các request đã được lưu vào collection tên `BaiTap_WebService` và export ra file `BaiTap_WebService.postman_collection.json`. Bạn có thể import trực tiếp file này vào Postman để xem và chạy thử các request.
