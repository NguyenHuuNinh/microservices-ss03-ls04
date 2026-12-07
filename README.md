# Order Service - Tư duy liên kết Microservices

## Lý do không sử dụng `@JoinColumn` hay `@ManyToOne` giữa `Order` với `Customer` và `Product`

1. **Tách biệt cơ sở dữ liệu vật lý (Database per Service):** `Customer`, `Product` và `Order` nằm ở 3 database độc lập (`customer_db`, `product_db`, `order_db`). Các hệ quản trị CSDL như PostgreSQL không hỗ trợ tạo ràng buộc khóa ngoại (`FOREIGN KEY` / `@JoinColumn`) xuyên qua các database riêng biệt.
2. **Đảm bảo tính độc lập và giảm phụ thuộc (Loose Coupling):** Việc chỉ lưu định danh `customerId` và `productId` dưới dạng kiểu nguyên thủy/wrapper (`Long`) giúp `Order Service` không cần phụ thuộc vào mã nguồn Entity của `Customer Service` hay `Product Service`.
3. **Cô lập lỗi và triển khai độc lập (Fault Isolation & Independent Deployment):** Mỗi service có thể nâng cấp, bảo trì hoặc mở rộng tài nguyên riêng mà không làm gãy cấu trúc bảng dữ liệu của service khác. Dữ liệu liên kết khi cần hiển thị đầy đủ sẽ được tổng hợp thông qua giao tiếp API (REST/gRPC) hoặc sự kiện bất đồng bộ (Message Broker).