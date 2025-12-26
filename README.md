# n8n Workflow: Hệ thống Tự động Quản lý & Theo dõi Đơn hàng WooCommerce

Workflow này giúp tự động hóa quy trình xử lý đơn hàng sau khi khách mua trên WooCommerce: từ việc gửi dữ liệu sang đơn vị vận chuyển, gửi mail xác nhận, đến việc định kỳ kiểm tra trạng thái đơn hàng (Tracking) để thông báo cho khách hoặc cảnh báo Admin nếu có sự cố.

## 🚀 Tính năng chính

1.  **Nhận đơn hàng tự động:** Kích hoạt ngay khi có đơn mới từ WooCommerce (Webhook).
2.  **Tích hợp vận chuyển:** Gửi thông tin đơn hàng sang hệ thống vận chuyển (HTTP Request - POST).
3.  **Thông báo khách hàng:** Gửi email xác nhận đơn hàng tự động qua Gmail.
4.  **Theo dõi vận đơn (Tracking Loop):**
    * Tự động kiểm tra trạng thái đơn hàng định kỳ (HTTP Request - GET).
    * Tính toán thời gian vận chuyển.
5.  **Logic xử lý thông minh (Switch Node):**
    * ✅ **Giao thành công:** Gửi email cảm ơn khách hàng.
    * ⚠️ **Sự cố/Kẹt hàng:** Gửi cảnh báo cho Admin nếu đơn bị lỗi (`Failed`, `Returned`) hoặc đang giao nhưng bị kẹt quá 5 ngày.
    * 🔄 **Đang vận chuyển:** Tiếp tục đợi và kiểm tra lại sau (Vòng lặp).

## 🛠️ Cấu trúc Workflow

Workflow bao gồm các node chính sau:

1.  **Webhook:** Nhận sự kiện `Order Created` từ WooCommerce.
2.  **HTTP Request (Receive Order):** Gửi dữ liệu đơn hàng (Tên, địa chỉ, tiền...) sang Backend App vận chuyển để tạo vận đơn.
3.  **Gmail (Xác nhận):** Gửi email báo khách "Đã nhận đơn".
4.  **Wait 1:** Đợi một khoảng thời gian (ví dụ: 1 ngày) trước khi bắt đầu kiểm tra trạng thái.
5.  **HTTP Request (Check Status):**
    * Gọi API Backend để lấy trạng thái mới nhất: `GET /api/n8n/check-status/:id`
    * API trả về trạng thái chuẩn hóa (`In Transit`, `Delivered`, `Failed`...).
6.  **Code (Javascript):**
    * Tính toán số ngày đã trôi qua.
    * Phân loại trạng thái để định hướng cho Node Switch (`DELIVERED`, `CRITICAL`, `OK`).
7.  **Switch:** Chia luồng xử lý dựa trên kết quả từ Node Code.
8.  **Wait 2:** Nếu đơn đang đi bình thường (`OK`), đợi thêm (ví dụ: 12 tiếng) rồi quay vòng lại bước **Check Status**.

## ⚙️ Cài đặt & Cấu hình

### 1. Yêu cầu
* **n8n:** Phiên bản Self-hosted hoặc Cloud.
* **WooCommerce:** Đã cài đặt plugin n8n hoặc cấu hình Webhook.
* **Gmail Credential:** Để gửi email.

### 2. Hướng dẫn sử dụng
1.  **Import Workflow:** Tải file `.json` trong repository này và import vào n8n.
2.  **Cấu hình Webhook:** Copy URL Webhook trong n8n và dán vào phần *Settings -> Advanced -> Webhooks* của WooCommerce.
3.  **Cập nhật API Endpoint:**
    * Tại node **HTTP Request (Check Status)**, sửa URL thành domain backend thực tế của bạn:
    * `https://your-domain.com/api/n8n/check-status/{{ $('Webhook').first().json.body.id }}`
4.  **Cấu hình Email:** Cập nhật thông tin người nhận trong các node Gmail (Admin email).

## 📝 Lưu ý quan trọng
* **Vòng lặp (Loop):** Workflow sử dụng cơ chế vòng lặp quay lại node `Check Status`. Hãy đảm bảo node `Wait` được cấu hình thời gian hợp lý (ví dụ: 6-12 tiếng) để tránh spam request lên server.
* **Bảo mật:** File JSON workflow đã được loại bỏ các API Key nhạy cảm. Vui lòng điền lại Credentials của bạn sau khi import.

---
*Dự án được xây dựng trên n8n để tối ưu hóa vận hành E-commerce.*
