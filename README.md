# YarnLoop · by @lenmomam

Nhật ký đan & móc len — web app chạy offline (PWA), dữ liệu chỉ lưu trên máy người dùng.

Mở app: xem mục GitHub Pages của repo này.

## Có gì mới ở v1.4.2
- **Phần áo** có sẵn danh sách để chọn nhanh: Cầu vai sau (Back yoke), Vai phải (Right shoulder), Vai trái (Left shoulder), Cầu vai (Yoke), Thân (Body), Tay áo (Sleeves), Viền cổ (Neck edge), Hoàn thiện (Finish).
- Tên tự gõ được lưu vào danh sách để lần sau chọn lại. Bấm × để bỏ tên khỏi danh sách.
- Khi xuất pattern tiếng Anh, tiêu đề phần chỉ lấy tên tiếng Anh. Tên tự gõ dạng "Nẹp áo (Button band)" sẽ thành "Button band".

## Có gì mới ở v1.4.1
- Ghi chú kỹ thuật **M1L / M1R** viết lại theo kiểu "Từ mặt phải / Từ mặt trái" (tiếng Anh: "From the RS / From the WS"). Hộp "Về cách tăng mũi" trong pattern hiện từng dòng rõ ràng.
- Máy đã cài bản cũ sẽ tự đổi sang ghi chú mới, trừ khi bạn đã tự sửa ghi chú này.

## Có gì mới ở v1.4.0
- **Xuất pattern bố cục kiểu PetiteKnit** từ "Các đoạn":
  - Mỗi đoạn có thêm **Phần áo** (Thân sau, Vai phải, Thân trước, Vai trước trái…). Các đoạn liền nhau cùng phần áo được gom dưới một tiêu đề.
  - Mẫu lặp ghi thành "Hàng 1 (mặt phải): … (đã tăng 2 mũi)" rồi "Lặp lại hàng 1 và 2 tổng cộng 10 lần. Lúc này trên que có tổng cộng 78 mũi." (bản tiếng Anh: "Row 1 (RS)…", "Work Rows 1 and 2 a total of 10 times…").
  - Mỗi đoạn chọn được mặt phải/trái: tự động, hàng đầu RS, hàng đầu WS, hoặc đan vòng. Có thêm số mũi đầu đoạn (khi bắt hoặc nhặt mũi mới) và ghi chú cuối đoạn ("Cắt sợi, để mũi chờ…").
  - PDF có trang bìa (ảnh, size, nguyên liệu, gauge), hộp "Về cách tăng/giảm mũi" lấy từ thư viện Kỹ thuật, và tên mẫu + số trang ở chân mỗi trang A4.
  - Pattern Studio có nút **📄 Xem trang** để xem trước từng trang trước khi in hoặc lưu PDF.
- Bộ đếm hiện hàng đang đan là mặt phải hay mặt trái.

## Có gì mới ở v1.3.0
- **Bộ đếm theo đoạn** (🧩 Các đoạn trong trang dự án):
  - Chia dự án thành các đoạn theo thứ tự: đan thẳng N hàng, hoặc **lặp k hàng × n lần** (vd: Tăng cổ: lặp 4 hàng × 27 lần).
  - Bộ đếm vẫn đếm **tổng số hàng**, đồng thời hiện "hàng trong đoạn 9/108 · hàng mẫu lặp 1/4 · lần lặp 3/27". Xong đoạn thì tự sang đoạn sau và đếm lại từ hàng 1, không cần reset.
  - Mỗi hàng trong mẫu lặp có ghi chú riêng và số mũi tăng (+) / giảm (−). App báo "⬆ Tăng 2 mũi ở hàng này", "Còn 1 hàng nữa tới hàng tăng mũi"; nhập số mũi bắt đầu thì app tính số mũi sau mỗi hàng.
  - **Độ dài áng chừng** theo gauge hàng (rows / 10 cm): của đoạn đang đan và tổng đã đan.
  - Nút "▶ Đến đoạn này", sắp xếp lại đoạn; trình xem file pattern cũng hiện đoạn đang đan. Xuất pattern có thêm mục "Các đoạn".

## Có gì mới ở v1.2.0
- **File pattern** (📂): nạp pattern của người khác dạng ảnh, PDF, Word (.docx), .txt/.md, hoặc lưu link.
  - PDF được chuyển thành ảnh từng trang lúc nạp (vẫn lấy được chữ để gửi sang "Mẫu áo tham chiếu"); docx giữ tiêu đề, chữ đậm/màu, danh sách, bảng, ảnh, link.
  - Trên trang: bút vẽ, bút dạ quang, tẩy, ghim ghi chú, dấu ✓, thước đánh dấu hàng đang đan, gắn số row vào vị trí trên trang; hoàn tác.
  - Bộ đếm row ngay trong trang xem; bật "Tự nhảy theo row" để thước tự chạy tới đúng chỗ.
  - Một file dùng chung được cho nhiều dự án. Sao lưu có kèm các trang file pattern.
- **Kỹ thuật** (🧰): thư viện chung có sẵn 18 kỹ thuật phổ biến (song ngữ), chia theo phần áo; thêm ảnh, link video, ghi chú của bạn.
  - Tên kỹ thuật trong ghi chú row tự hiện thành nhãn bấm xem giải thích. Pattern Studio tự liệt kê kỹ thuật đã dùng và in kèm phần giải thích khi xuất.
  - Mẫu áo tham chiếu có tag; trang Tìm kiếm tìm được theo tag, kỹ thuật và file pattern.
- **Đồng bộ điện thoại ↔ máy tính**:
  - Cách 1 (không cần cài gì): Cài đặt → "Tạo file chuyển máy" → mở file đó trên máy kia và chọn **Gộp**. Bản nào sửa sau sẽ thắng, không mất dữ liệu riêng của mỗi máy.
  - Cách 2: **Google Drive** — đăng nhập 1 lần trên mỗi máy, app tự đồng bộ khi mở/đóng app và sau mỗi thay đổi (dữ liệu nằm trong thư mục "YarnLoop" trên Drive của bạn).

### Bật đồng bộ Google Drive (việc của chủ app, làm 1 lần)
1. Vào https://console.cloud.google.com → tạo project → bật **Google Drive API**.
2. "OAuth consent screen": loại External, thêm scope `.../auth/drive.file`, thêm email của bạn vào Test users (hoặc Publish app).
3. "Credentials" → Create OAuth client ID → loại **Web application** → Authorized JavaScript origins: `https://vinhnh92.github.io`.
4. Dán Client ID (dạng `xxxx.apps.googleusercontent.com`) vào hằng `GDRIVE_CLIENT_ID` trong `index.html`, hoặc dán trong app: Cài đặt → Đồng bộ → "Dành cho chủ app: Google Client ID".

## Có gì mới ở v1.1.0
- **Ghi chú row có trường "Số row"**: nhập Từ–Đến thì số row tự tính, hoặc nhập Số row thì Đến tự điền. Số hàng đã đan tự cập nhật theo row lớn nhất đã ghi (nếu bộ đếm đang lớn hơn thì giữ nguyên số của bộ đếm).
- **Mẫu áo tham chiếu**:
  - Lưu số mũi và số đo theo từng size, gauge, len và ảnh sơ đồ của mẫu.
  - Có sẵn bộ mốc chuẩn cho 4 kiểu dựng: bottom-up, top-down raglan, round/European yoke, drop shoulder.
  - Dán text pattern vào là app tự tách các dãy số theo size.
  - Khi gắn mẫu vào dự án, app quy đổi số mũi theo gauge của bạn ở từng mốc (lấy size gần nhất).
- **Chart màu kiểu pixel**:
  - 1 ô = 1 mũi. Vẽ bằng bút, tẩy, đổ màu, đường thẳng, hình chữ nhật; đánh dấu mũi K/P.
  - Hoàn tác, phóng to và dùng 2 ngón để zoom.
  - Nhập ảnh để tự chuyển thành chart; cảnh báo sợi nổi dài hơn 5 mũi; thống kê màu.
  - Xuất PNG, in kèm pattern; hàng đang đan được tô sáng theo Row Counter.
- **Ảnh cuộn len trong kho**: tối đa 4 ảnh cho mỗi loại len, ảnh đầu làm hình đại diện. App lấy màu chủ đạo từ ảnh để gợi ý màu cho chart.
- **Sao lưu** có tuỳ chọn kèm ảnh hoặc không kèm ảnh.
