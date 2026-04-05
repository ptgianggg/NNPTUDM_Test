# 🚀 Hướng Dẫn Test API Walkzy - 13 Model Chuẩn

Tài liệu này cung cấp 13 mẫu dữ liệu (JSON Payload) chuẩn để bạn test các chức năng trên Postman.

## 📌 Thông tin chung
- **Base URL:** `http://localhost:3001/api` (Hoặc địa chỉ IP bạn đang dùng)
- **Headers:** 
  - `Content-Type: application/json`
  - `token: Bearer <access_token>` (Dành cho các route bảo mật)

---

### 1. User (Người dùng)
**Endpoint:** `POST /user/sign-up` | `POST /user/sign-in` | `PUT /user/update-user/<id>`

```json
{
    "name": "Nguyen Van A",
    "email": "testuser@gmail.com",
    "password": "password123",
    "confirmPassword": "password123",
    "phone": 0987654321,
    "address": "123 Ly Thuong Kiet, Q10, HCM",
    "city": "Ho Chi Minh",
    "role": "customer"
}
```

### 2. Role (Phân quyền)
**Endpoint:** `POST /role/create`

```json
{
    "name": "ADMIN",
    "description": "Quản trị viên toàn hệ thống",
    "permissions": ["CREATE_PRODUCT", "DELETE_USER", "MANAGE_ORDERS"]
}
```

### 3. Product (Sản phẩm)
**Endpoint:** `POST /product/create`

```json
{
    "name": "Nike Air Force 1 '07",
    "type": "Sneaker",
    "price": 2800000,
    "countInStock": 50,
    "rating": 5,
    "description": "Giày Nike chính hãng 100%, thiết kế cổ điển.",
    "image": "https://example.com/nike-af1.jpg",
    "brand": "Nike",
    "discount": 10,
    "selled": 0
}
```

### 4. Category (Danh mục)
**Endpoint:** `POST /category/create`

```json
{
    "name": "Giày Chạy Bộ",
    "description": "Các loại giày dành cho vận động viên và người tập thể dục",
    "image": "https://example.com/category-running.jpg",
    "slug": "giay-chay-bo"
}
```

### 5. Brand (Thương hiệu)
**Endpoint:** `POST /brand/create`

```json
{
    "name": "Adidas",
    "description": "Thương hiệu thể thao đến từ Đức",
    "logo": "https://example.com/adidas-logo.png",
    "website": "https://adidas.com"
}
```

### 6. Cart (Giỏ hàng)
**Endpoint:** `POST /cart/add`

```json
{
    "userId": "ID_NGUOI_DUNG_O_DAY",
    "productId": "ID_SAN_PHAM_O_DAY",
    "amount": 2,
    "variation": {
        "size": "42",
        "color": "White"
    }
}
```

### 7. Order (Đơn hàng)
**Endpoint:** `POST /order/create`

```json
{
    "orderItems": [
        {
            "name": "Nike Air Force 1",
            "amount": 1,
            "image": "https://example.com/nike.jpg",
            "price": 2800000,
            "product": "ID_SAN_PHAM_O_DAY"
        }
    ],
    "shippingAddress": {
        "fullName": "Nguyen Van A",
        "address": "123 Ly Thuong Kiet",
        "city": "HCM",
        "phone": 0987654321
    },
    "paymentMethod": "COD",
    "itemsPrice": 2800000,
    "shippingPrice": 30000,
    "totalPrice": 2830000,
    "user": "ID_NGUOI_DUNG_O_DAY"
}
```

### 8. Review (Đánh giá)
**Endpoint:** `POST /review/create`

```json
{
    "product": "ID_SAN_PHAM_O_DAY",
    "user": "ID_NGUOI_DUNG_O_DAY",
    "name": "Nguyen Van A",
    "rating": 5,
    "comment": "Giày rất đẹp và đi êm chân!",
    "image": "https://example.com/review-photo.jpg"
}
```

### 9. Voucher (Mã giảm giá)
**Endpoint:** `POST /voucher/create`

```json
{
    "code": "WALKZY2024",
    "discount": 50000,
    "expiryDate": "2024-12-31",
    "minOrderValue": 500000,
    "isActive": true
}
```

### 10. Promotion (Chương trình khuyến mãi)
**Endpoint:** `POST /promotion/create`

```json
{
    "name": "Siêu Sale Mùa Hè",
    "description": "Giảm giá toàn bộ sản phẩm Nike lên đến 30%",
    "discountValue": 30,
    "type": "percentage",
    "startDate": "2024-06-01",
    "endDate": "2024-06-30"
}
```

### 11. Banner (Hình ảnh quảng cáo)
**Endpoint:** `POST /banner/create`

```json
{
    "title": "Summer Collection 2024",
    "image": "https://example.com/banner-summer.jpg",
    "link": "/product?category=summer",
    "isActive": true,
    "position": "top_home"
}
```

### 12. Supplier (Nhà cung cấp)
**Endpoint:** `POST /supplier/create`

```json
{
    "name": "Nike Việt Nam",
    "contactName": "Mr. Nam",
    "email": "contact@nike.vn",
    "phone": "02812345678",
    "address": "Khu công nghiệp VSIP, Bình Dương"
}
```

### 13. Warehouse (Kho hàng)
**Endpoint:** `POST /warehouse/create`

```json
{
    "name": "Kho Tổng Thủ Đức",
    "location": "Thủ Đức, TP. Hồ Chí Minh",
    "isMain": true,
    "capacity": 100000
}
```

---

## 🛠 Cách sử dụng trên Postman
1. **Mở Postman:** Tạo một Collection mới tên là `Walkzy Project`.
2. **Setup Environment:** Chỉnh biến `url` thành `http://localhost:3001/api`.
3. **Copy mã JSON:** Chọn tab **Body** -> **raw** -> **JSON** và dán các mẫu trên vào.
4. **Gửi Request:** Nhấn **Send** và kiểm tra kết quả trả về.

> [!NOTE]
> Nhớ thay thế các giá trị như `ID_SAN_PHAM_O_DAY` hoặc `ID_NGUOI_DUNG_O_DAY` bằng các ID thực tế bạn lấy được từ Database sau khi tạo User hoặc Product.
