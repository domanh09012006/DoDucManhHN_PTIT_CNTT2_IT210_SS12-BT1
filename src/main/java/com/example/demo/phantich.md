Tại sao nó được gọi là một "Starter"?
Trong Spring Boot, "Starter" là một tập hợp các dependency được đóng gói sẵn nhằm giải quyết một bài toán cụ thể (trong
trường hợp này là xây dựng ứng dụng Web). Thay vì phải tìm kiếm và copy-paste hàng chục thẻ cấu hình trong build.gradle,
bạn chỉ cần khai báo một "starter" duy nhất.

Nó giúp chúng ta không phải khai báo những thư viện nhỏ lẻ nào?
Khi bạn thêm spring-boot-starter-web, nó tự động kéo theo các thư viện quan trọng sau:

Spring MVC: Để xử lý các request HTTP, RESTful APIs.

Embedded Tomcat: Server nhúng giúp chạy ứng dụng trực tiếp mà không cần cài đặt Tomcat rời.

Jackson: Thư viện để tự động chuyển đổi dữ liệu Java Object sang JSON và ngược lại.

Spring Boot Starter Logging: Hệ thống ghi log (thường là Logback).

Validation: Các thư viện để kiểm tra dữ liệu đầu vào (Hibernate Validator).