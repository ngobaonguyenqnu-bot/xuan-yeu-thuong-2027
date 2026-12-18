# Xuân Yêu Thương 2027

Website truyền thông chiến dịch **Xuân Yêu Thương 2027 – Chở Xuân về Làng Châu**, do CLB Tình nguyện Những Người Bạn thực hiện.

## Cấu trúc chính thức
Website sử dụng 7 mục điều hướng:
1. Trang chủ
2. Về chương trình
3. Hoạt động
4. Tin tức
5. Hành trình
6. Thư viện
7. Đồng hành

Xem đặc tả đầy đủ tại [WEBSITE_STRUCTURE.md](./WEBSITE_STRUCTURE.md).

## Phạm vi
Đây là website truyền thông công khai. Không có tra cứu kết quả tuyển tình nguyện viên, quản lý thu chi, quản lý thành viên hoặc cổng quyên góp/thanh toán trực tuyến. Nút “Chung tay góp xuân” dẫn đến kênh liên hệ để kết nối đồng hành.

## Chạy thử
Mở `index.html` bằng trình duyệt. Bản hiện tại là HTML tĩnh, chưa cần cài đặt package.

## Deploy Vercel
Import repository `ngobaonguyenqnu-bot/xuan-yeu-thuong-2027`.
- Framework Preset: Other
- Build Command: để trống
- Output Directory: `. ` (chọn `.`)
- Install Command: để trống

Sau khi deploy, thêm domain `xuanyeuthuong2027.clbnhunguoiban.io.vn` trong Project Settings → Domains và cấu hình DNS theo hướng dẫn Vercel.

## Trước khi công bố
1. Thay ảnh minh họa bằng hình ảnh thực tế được phép sử dụng.
2. Xác nhận nội dung hoạt động, lịch trình và thông tin địa phương.
3. Cập nhật logo, danh sách đơn vị đồng hành, tin tức và thông tin liên hệ chính thức.
4. Website hiện là bản truyền thông tĩnh; CMS/trang quản trị `/admin` là giai đoạn phát triển tiếp theo, cần cơ sở dữ liệu và xác thực quản trị.
