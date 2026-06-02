JWT không hợp lệ vì tạo token bằng key này:

Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);

Nhưng khi xác minh token lại dùng key khác:

Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);

Mỗi lần gọi:

Keys.secretKeyFor(SignatureAlgorithm.HS256)

thì JJWT sẽ sinh ra một Secret Key mới hoàn toàn.

JWT hoạt động theo nguyên tắc:

Tạo token  -> ký bằng Secret Key A
Xác minh   -> phải dùng lại đúng Secret Key A

Nếu xác minh bằng Secret Key B, chữ ký JWT sẽ không khớp, nên hệ thống báo:

Invalid JWT