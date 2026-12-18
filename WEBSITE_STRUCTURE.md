# Cấu trúc website chính thức — Xuân Yêu Thương 2027

**Tên chương trình:** Xuân Yêu Thương 2027  
**Thông điệp:** Chở Xuân về Làng Châu  
**Đơn vị thực hiện:** CLB Tình nguyện Những Người Bạn  
**Địa điểm:** Làng Châu, xã Chư Krey, tỉnh Gia Lai  
**Tên miền mục tiêu:** https://xuanyeuthuong2027.clbnhunguoiban.io.vn/

Tài liệu này là đặc tả nội dung và điều hướng chính thức để phát triển website truyền thông của chương trình.

## 1. Phạm vi sản phẩm

Website phục vụ truyền thông công khai: giới thiệu chương trình, cập nhật hoạt động và tin tức, lưu giữ tư liệu, công khai đơn vị đồng hành, tiếp nhận liên hệ hợp tác.

**Không triển khai trong website này:**
- Tra cứu kết quả tuyển tình nguyện viên.
- Quản lý thu chi, sổ quỹ hoặc nghiệp vụ kế toán.
- Hệ thống quản lý thành viên, điểm danh hoặc vận hành nội bộ.
- Cổng quyên góp/thanh toán trực tuyến.

Nút “Chung tay góp xuân” là lời mời kết nối và đồng hành truyền thông; không được hiểu là chức năng thu tiền trực tuyến.

## 2. Điều hướng chính thức — 7 mục

1. **Trang chủ** — Banner chủ đạo, thông điệp, giới thiệu ngắn, hoạt động nổi bật, tin mới, hình ảnh hành trình, đơn vị đồng hành và lời mời kết nối.
2. **Về chương trình** — Câu chuyện, lý do thực hiện, mục tiêu, ý nghĩa, thông điệp, đơn vị tổ chức và địa điểm.
3. **Hoạt động** — Các hoạt động được Ban Chủ nhiệm xác nhận, ví dụ chuyến xe yêu thương, trao quà Tết, vui xuân cùng em, hoạt động cộng đồng và giao lưu văn hóa. Không công bố hoạt động dự kiến như sự kiện đã diễn ra.
4. **Tin tức** — Thông báo, tin chuẩn bị, hoạt động vận động đồng hành, tin từ Ban Chủ nhiệm và câu chuyện từ chương trình.
5. **Hành trình** — Khởi động; kết nối và vận động nguồn lực; chuẩn bị hậu cần; thực hiện tại Làng Châu; tổng kết và tri ân.
6. **Thư viện** — Album ảnh, video, hậu trường, khoảnh khắc và video tổng kết.
7. **Đồng hành** — Nhà tài trợ chính, các đơn vị tài trợ, đối tác truyền thông, đơn vị bảo trợ, cá nhân đồng hành và thư cảm ơn.

CTA chính: **CHUNG TAY GÓP XUÂN**, dẫn đến phần liên hệ/kết nối.

## 3. Nhận diện và trải nghiệm

- Phong cách: Tết Việt Nam, ấm áp, giàu cảm xúc; kết hợp chi tiết văn hóa Tây Nguyên phù hợp và có kiểm chứng.
- Màu chủ đạo: đỏ son `#8B1822`, vàng kim `#D8AD55`, trắng kem `#FFF9EF`.
- Chữ: Be Vietnam Pro cho nội dung; Playfair Display cho tiêu đề trang trí.
- Ưu tiên mobile-first, responsive, tải nhanh, điều hướng dễ hiểu và hỗ trợ truy cập.
- Hình ảnh minh họa phải được thay bằng tư liệu thực tế có quyền sử dụng trước khi công bố.

## 4. Trang quản trị nội dung (giai đoạn phát triển tiếp theo)

Đường dẫn dự kiến: `/admin`. Chỉ dành cho tài khoản được cấp quyền.

Các khu vực quản trị:
- Tổng quan.
- Bài viết: tạo, sửa, lưu nháp, xuất bản, ẩn/gỡ và lên lịch.
- Danh mục nội dung.
- Thư viện: tải lên và quản lý ảnh, album, video.
- Đơn vị đồng hành: tên, logo, nhóm đồng hành, liên kết và thứ tự hiển thị.
- Banner/trang chủ.
- Tài khoản và phân quyền quản trị.
- Cài đặt website, SEO và thông tin liên hệ.

CMS là công cụ biên tập nội dung, không phải hệ thống quản lý thu chi hay quản lý TNV. Chỉ triển khai sau khi thống nhất nền tảng lưu trữ dữ liệu, xác thực, phân quyền, sao lưu và quy trình bảo mật.

## 5. Nguyên tắc nội dung

- Chỉ đăng lịch trình, số liệu, tên đơn vị và kết quả đã được Ban Chủ nhiệm xác nhận.
- Phân biệt rõ nội dung dự kiến, đang triển khai và đã hoàn thành.
- Không tự tạo tên nhà tài trợ, logo, số liệu đóng góp hoặc lời chứng thực.
- Có sự đồng ý phù hợp khi đăng hình ảnh cá nhân, đặc biệt là trẻ em.
- Thông tin liên hệ và đường dẫn phải được kiểm tra trước khi xuất bản.

## 6. Các giai đoạn phát triển

1. Hoàn thiện giao diện và nội dung công khai theo 7 mục.
2. Chuẩn hóa dữ liệu bài viết, album, video và đơn vị đồng hành.
3. Xây dựng CMS `/admin` với xác thực và phân quyền an toàn.
4. Kiểm thử trên điện thoại/máy tính, SEO, hiệu năng và khả năng truy cập.
5. Kết nối tên miền, triển khai production và bàn giao quy trình cập nhật.

## 7. Trạng thái hiện tại

Repository hiện có bản giao diện HTML tĩnh ban đầu tại `index.html`. Đây là nền móng giao diện, chưa phải CMS hoàn chỉnh. Một số nội dung và hình ảnh còn là mẫu minh họa, cần được rà soát trước khi công bố.
