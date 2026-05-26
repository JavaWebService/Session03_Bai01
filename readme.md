Khái niệm: Web Service là một hệ thống phần mềm được thiết kế để hỗ trợ khả năng tương tác trực tiếp giữa các máy tính (machine-to-machine) trên một mạng máy tính (thường là Internet). Nó cung cấp một tiêu chuẩn giao tiếp chung, cho phép các ứng dụng được viết bằng các ngôn ngữ lập trình khác nhau và chạy trên các nền tảng hệ điều hành khác nhau (ví dụ: một ứng dụng Java chạy trên Linux và một ứng dụng C# chạy trên Windows) có thể trao đổi dữ liệu qua lại một cách dễ dàng.

Ví dụ thực tế: * Cổng thanh toán điện tử: Khi bạn mua hàng trên Shopee và chọn thanh toán bằng MoMo. Shopee không tự xử lý tiền của bạn, mà hệ thống của họ sẽ gọi một Web Service của MoMo để truyền thông tin đơn hàng và nhận lại kết quả thanh toán.

Ứng dụng thời tiết: Ứng dụng dự báo thời tiết trên điện thoại của bạn lấy dữ liệu bằng cách gọi đến Web Service của các đài khí tượng quốc tế (như OpenWeatherMap API) để nhận dữ liệu nhiệt độ, độ ẩm hiện tại.

Ưu điểm của JSON so với XML:
1.Kích thước nhẹ, tiết kiệm băng thông: JSON biểu diễn dữ liệu bằng cặp key: value cực kỳ tinh gọn. Trong khi đó, XML bắt buộc phải sử dụng các thẻ đóng/mở dư thừa (ví dụ: <hoten>...</hoten>). Do đó, payload (kích thước cục dữ liệu) của JSON luôn nhỏ hơn, giúp truyền tải qua mạng nhanh hơn, đặc biệt quan trọng đối với các thiết bị di động.

2.Dễ đọc và dễ phân tích cú pháp (Parse): Cấu trúc của JSON được ánh xạ (map) trực tiếp 1-1 với cấu trúc Đối tượng (Object) và Mảng (Array) trong các ngôn ngữ lập trình hiện đại như JavaScript, Java, Python. Các ứng dụng Client (như Frontend Web hay Mobile) có thể trực tiếp parse JSON thành biến trong code cực kỳ nhanh chóng mà không cần đến các thư viện bóc tách thẻ tag phức tạp như khi làm việc với XML.
