# Nhẹ từng ngày — bản HTML để tự đưa lên GitHub

Trang theo dõi 14 ngày, viết bằng HTML, CSS và JavaScript thuần. Toàn bộ giao diện và chức năng nằm trong `index.html`.

## Các file trong bộ mã

- `index.html`: mở trực tiếp để sử dụng; cũng là trang đầu khi đăng lên GitHub Pages.
- `README.md`: hướng dẫn này.
- `.nojekyll`: file rỗng để GitHub Pages phục vụ trang tĩnh mà không xử lý Jekyll.

Không cần Node.js, npm, khóa API, cơ sở dữ liệu hoặc bước build. Không có mã đăng nhập ChatGPT hoặc cấu hình hosting của Sites trong bộ file này.

## Dùng ngay trên máy

1. Giải nén bộ mã vào một thư mục cố định.
2. Mở `index.html` bằng Chrome hoặc Edge bản hiện hành.
3. Vào **Hồ sơ & dữ liệu**, chọn ngày bắt đầu và bấm **Lưu hồ sơ**.
4. Ghi bữa ăn, tiền thực trả, vận động và thói quen. Thay đổi trong nhật ký tự lưu khi nhập hợp lệ.

Nếu trình duyệt không cho lưu khi mở file trên máy, trang sẽ hiển thị cảnh báo. Khi đó hãy dùng bản đã đăng lên GitHub Pages hoặc tải JSON để giữ dữ liệu trong phiên.

## Đưa lên GitHub Pages

1. Tạo hoặc mở repository bạn muốn dùng.
2. Đưa `index.html`, `README.md` và `.nojekyll` vào **thư mục gốc** của repository trên nhánh `main`. Giải nén trước; không chỉ đưa file ZIP lên rồi bật Pages.
3. Mở **Settings → Pages**.
4. Trong **Build and deployment**, đặt **Source** thành **Deploy from a branch**.
5. Chọn nhánh **main**, thư mục **/ (root)**, rồi **Save**.
6. Chờ GitHub hoàn tất triển khai và mở đường dẫn được hiển thị trong phần Pages.

Nếu tên nhánh của bạn khác `main`, chọn nhánh thực sự chứa các file. Bản HTML này dùng được ở đường dẫn con của một project trên GitHub Pages; không cần sửa URL tài nguyên.

Hướng dẫn chính thức đã đối chiếu ngày 07/12/2026:

- [Chọn nguồn xuất bản GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Tạo trang GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

## Tính năng

- Chọn ngày trong lịch 14 ngày; ngày tương lai chỉ xem kế hoạch.
- Món ăn gợi ý và số tiền dự trù; ghi riêng món thực tế, tiền thực trả và khoản chi khác.
- Theo dõi số phút đi bộ, thói quen, nước uống, giấc ngủ, cảm giác và ghi chú.
- Cân nặng và vòng eo là thông tin tùy chọn; không cần nhập hằng ngày.
- Chốt hoặc mở lại nhật ký; biểu đồ chỉ dùng số cân bạn thực sự ghi.
- Tổng chi tiêu và trung bình trên những ngày đã xác nhận ghi đủ chi phí.
- Tải bản sao lưu JSON, nhập bản sao lưu có bước xác nhận và xuất CSV để xem bằng Excel/Sheets.
- Đổi ngày bắt đầu cho chặng mới; lịch sử cũ vẫn được giữ.
- Giao diện thích ứng cho điện thoại và máy tính.

## Cách lưu và chuyển dữ liệu

Nhật ký lưu bằng `localStorage` trên đúng trình duyệt và địa chỉ web bạn đang dùng. Mã không tự gửi nhật ký lên GitHub hay máy chủ khác.

- Các thiết bị và trình duyệt không tự đồng bộ.
- Bản mở từ file trên máy, trang Sites trước đó và trang GitHub Pages có vùng lưu khác nhau.
- Khi đổi địa chỉ hoặc thiết bị, tải **JSON** ở bản cũ, rồi **Nhập JSON** vào bản mới.
- Xóa dữ liệu trình duyệt hoặc dùng chế độ riêng tư có thể làm mất nhật ký. Nên tải JSON định kỳ.
- File CSV dùng để xem báo cáo; file JSON dùng để khôi phục toàn bộ.
- Bản sao lưu chứa thông tin bạn nhập. Chỉ đưa mã nguồn lên repository, không đưa nhật ký JSON/CSV lên cùng.

## Thông tin mặc định và chỉnh sửa

Hồ sơ mặc định đã đặt theo yêu cầu: nam, 20 tuổi, cao 171 cm, cân nặng ban đầu 70 kg, ít vận động và ngân sách 50.000đ/ngày. Ngày bắt đầu mặc định là ngày mở trang lần đầu theo múi giờ Việt Nam, được giữ khi bạn lưu hồ sơ hoặc ghi nhật ký.

Bạn có thể sửa hồ sơ bằng giao diện. Muốn đổi các giá trị có sẵn trong mã, tìm hàm `defaultData()` trong `index.html`. Các giá trị ghi cứng trong mã có thể đọc được khi bạn công bố mã; thông tin sửa qua giao diện chỉ lưu trên trình duyệt đó.

Các phần dễ tìm trong file:

- `<style>`: màu sắc, kiểu chữ và bố cục.
- `WALKS`, `STRENGTH`, `RECOVERY`: lịch vận động.
- `MEALS`: món gợi ý xoay vòng.
- `defaultData()`: hồ sơ mặc định.
- `PlanCore`: xử lý ngày tháng, dữ liệu, thống kê và kiểm tra bản sao lưu.

Nếu đặt nhiều bản ứng dụng trên các repository cùng một tên miền GitHub Pages, chúng dùng chung khóa lưu; nên đổi khóa cho từng bản để tách nhật ký. Với một bản duy nhất, có thể giữ mặc định.

Giữ nguyên khóa lưu `nhe-tung-ngay.v1` nếu muốn bản cập nhật tiếp tục đọc nhật ký cũ trên cùng địa chỉ web. Trước khi thay đổi lớn về cấu trúc dữ liệu, tải JSON để giữ bản sao.

## Phạm vi kế hoạch

Kế hoạch tập trung vào thói quen an toàn trong 14 ngày; không đặt mục tiêu giảm 10 kg trong 1–2 tuần và không hứa số cân giảm cố định. Tiền mỗi bữa là mức dự trù, chưa phải giá đã xác minh ở quán cụ thể. Nguồn tham khảo về ăn uống và vận động có trong mục **Hồ sơ & dữ liệu → Cơ sở của kế hoạch**.

## Tình trạng kiểm tra

Đã kiểm tra cú pháp JavaScript, lưu và tải lại nhật ký, tổng chi tiêu, các màn hình, ngày tương lai, xuất JSON và bố cục màn hình nhỏ. Quy tắc kiểm tra dữ liệu sao lưu đã được kiểm tra bằng mã. Thao tác nhập JSON qua bộ chọn file của trình duyệt chưa được thử trọn vẹn do quyền đưa file vào trình duyệt kiểm thử bị từ chối. Bộ mã này chưa được đăng lên repository GitHub của bạn.
