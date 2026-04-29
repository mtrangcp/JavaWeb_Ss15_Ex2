Trong Spring Data JPA:
@Query(...) mặc định được hiểu là câu lệnh SELECT để truy vấn dữ liệu.

Nhưng đoạn code đang dùng: UPDATE Order ...
là câu lệnh thay đổi dữ liệu (UPDATE).

Nếu không thêm annotation: @Modifying
thì Spring không thực thi update xuống database đúng cách.

Ngoài ra nên có:@Transactional
để commit transaction.

Vì vậy:
Không lỗi biên dịch
Có thể không báo lỗi runtime rõ ràng
Nhưng DB không cập nhật

