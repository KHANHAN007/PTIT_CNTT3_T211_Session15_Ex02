CSRF trong web truyền thống dùng session/cookie để đăng nhập. Trình duyệt tự gửi cookie theo mỗi request, nên kẻ xấu có thể dụ người dùng bấm vào link/form độc hại để gửi request thay họ.

Với REST API stateless/token-based, client thường gửi token qua header, ví dụ:

Authorization: Bearer <token>

Token này không tự động bị trình duyệt gửi như cookie, nên nguy cơ CSRF thấp hơn. Vì vậy REST API dùng JWT/token thường có thể tắt CSRF cho /api/** một cách hợp lý. Spring Security mặc định bật CSRF cho các method không an toàn như POST, PUT, DELETE.

Không nên tắt CSRF mù quáng cho web truyền thống vì nếu hệ thống vẫn dùng cookie/session, attacker có thể lợi dụng phiên đăng nhập còn hiệu lực để gửi request thay người dùng, ví dụ đổi mật khẩu, chuyển tiền, xóa dữ liệu. Với app dùng cookie/session, nên giữ CSRF hoặc dùng CookieCsrfTokenRepository.