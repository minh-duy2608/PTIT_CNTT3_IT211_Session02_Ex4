Công ty hiện có hai hệ thống:

- Legacy Core Banking: xử lý giao dịch tài chính cốt lõi, yêu cầu bảo mật và độ tin cậy rất cao.
- Microservices: phục vụ ứng dụng web/mobile, cần hiệu suất và khả năng mở rộng linh hoạt.

 * Phân tích SOAP
SOAP  là giao thức Web Service sử dụng XML.

 Ưu điểm
- Hỗ trợ bảo mật mạnh với WS-Security.
- Hỗ trợ transaction phân tán.
- Có chuẩn WSDL mô tả dịch vụ rõ ràng.
- Hỗ trợ nhiều giao thức: HTTP, SMTP, FTP.

 Nhược điểm
- Dữ liệu XML lớn và nặng.
- Hiệu suất thấp hơn REST.
- Phát triển và bảo trì phức tạp.

---

* Phân tích REST
REST là kiến trúc Web Service dựa trên HTTP

* Ưu điểm
- Sử dụng JSON nhẹ và nhanh.
- Hiệu suất cao.
- Stateless giúp dễ scale hệ thống.
- Dễ phát triển và tích hợp với web/mobile.

* Nhược điểm
- Không hỗ trợ transaction mạnh như SOAP.
- Bảo mật phụ thuộc JWT, OAuth hoặc Token.

4. So sánh SOAP và REST
| Tiêu chí    | SOAP             | REST       |
|-------------|------------------|------------|
| Dữ liệu     | XML              | JSON       |
| Hiệu suất   | Chậm hơn         | Nhanh hơn  |
| Bảo mật     | WS-Security mạnh | JWT, OAuth |
| Transaction | Hỗ trợ tốt       | Hạn chế    |
| Độ phức tạp | Cao              | Thấp       |
| Mở rộng     | Khó hơn          | Tốt        |
| Phát triển  | Chậm             | Nhanh      |


* Đề xuất cho hệ thống
-> Legacy Core Banking → SOAP

Lý do:
- Yêu cầu bảo mật cực cao.
- Hỗ trợ WS-Security.
- Hỗ trợ distributed transaction.
- Đảm bảo tính toàn vẹn dữ liệu.
- Phù hợp với hệ thống doanh nghiệp cũ.

* Microservices → REST
Lý do:
- Hiệu suất cao.
- JSON nhẹ hơn XML.
- Dễ mở rộng.
- Dễ tích hợp với mobile/web.
- Phát triển nhanh.

* Kiến trúc đề xuất
Mobile/Web Client -> REST API Gateway -> Microservices -> Integration Layer -> SOAP Legacy Banking
REST xử lý tương tác người dùng.
SOAP xử lý nghiệp vụ ngân hàng cốt lõi.

 

* Kết luận

Hệ thống Legacy Core Banking nên sử dụng SOAP vì tính bảo mật và transaction mạnh.

Hệ thống Microservices nên sử dụng REST vì hiệu suất cao, dễ mở rộng và phát triển nhanh.