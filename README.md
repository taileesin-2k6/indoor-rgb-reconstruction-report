[Mở báo cáo trên GitHub Pages](https://taileesin-2k6.github.io/indoor-rgb-reconstruction-report/)

Báo cáo tiến độ · 23/12/2026

# Tái tạo phòng 3D từ một video RGB

High-Fidelity Indoor 3D Reconstruction from Monocular RGB Video Using Structure-from-Motion and Gaussian Splatting

Chờ quyền tải ScanNet++ V2

## Từ video đến mô hình

Một video từ camera đơn cung cấp các quan sát RGB. Pipeline tự ước lượng nội tại, vị trí camera và điểm 3D từ những frame huấn luyện. Dữ liệu tham chiếu chỉ được đưa vào bước đánh giá sau khi dựng xong.

1. **Video RGB**Lấy khoảng 200 frame theo thời gian
2. **COLMAP SfM**SIFT, RANSAC, tam giác hóa và bundle adjustment
3. **Brush 3DGS**Gaussian PLY để xem tương tác và render ảnh
4. **COLMAP MVS**PatchMatch và hợp nhất thành point cloud dày

### Thử nghiệm chọn frame thích nghi

Mỗi khoảng thời gian có tối đa bốn ứng viên. Baseline lấy ứng viên giữa, còn biến thể thích nghi chọn bằng độ sắc nét và chuyển động ảnh. Độ sắc nét được đo bằng phương sai Laplacian. Lucas–Kanade theo dõi góc qua hai frame và lọc track bằng kiểm tra tiến–lùi. Điểm chọn ưu tiên frame sắc nét có độ dịch chuyển vừa phải để giữ chồng lấp.

So sánh hai cách trên cùng video, số frame, tập kiểm thử, cấu hình COLMAP và ngân sách huấn luyện Brush. Chỉ điều chỉnh biến thể trên cảnh phát triển, rồi khóa cấu hình trước hai cảnh độc lập.

## Thực nghiệm

ScanNet++ cấp token cá nhân sau khi duyệt yêu cầu truy cập. Trang tải chính thức yêu cầu đăng nhập. [Trang dự án ScanNet++](https://scannetpp.mlsg.cit.tum.de/scannetpp/)

| Scene | Vai trò | RGB | Benchmark |
| --- | --- | --- | --- |
| `b20a261fdf` | Phát triển baseline | Chờ quyền tải | Chưa đo |
| `8b5caf3398` | Kiểm thử độc lập 1 | Chờ quyền tải | Chưa đo |
| `39f36da05b` | Kiểm thử độc lập 2 | Chờ quyền tải | Chưa đo |

Cấu hình khởi điểm đặt cạnh dài tối đa 1.200 px, giới hạn Brush ở 750.000 Gaussian và 30.000 bước. Pipeline lấy mẫu mức dùng bộ nhớ toàn GPU mỗi 250 ms. Giá trị đó là đỉnh quan sát được và có thể bỏ lỡ các đỉnh ngắn hơn khoảng lấy mẫu.

### Kiểm tra kỹ thuật trên clip tự tạo

Trong lượt chạy 32 frame, COLMAP đăng ký 28/28 frame huấn luyện và định vị được 4/4 frame giữ lại. Sau 12 bước, Brush xuất một Gaussian PLY và bốn ảnh render. Lượt kiểm tra riêng xác nhận hai cách trích frame giữ cùng bốn ảnh kiểm thử và khác nhau ở 23/28 ảnh huấn luyện. MVS xuất 144.876 điểm dày. Trên clip cạnh dài 640 px, đỉnh VRAM quan sát là 658 MiB ở bước Brush và 229 MiB ở lượt tính bản đồ độ sâu MVS. Đã kiểm tra đầu ra JSON của cả đánh giá RGB và hình học, cùng quy tắc xuất CSV chỉ so điểm ảnh trên giao của các góc nhìn hợp lệ. Clip này chỉ kiểm tra luồng xử lý và các đầu ra.

## Đánh giá hình ảnh và hình học

### Ảnh từ góc nhìn giữ lại

Mỗi nhóm tám khoảng thời gian giữ lại một RGB frame. SfM chỉ dùng frame huấn luyện. Sau khi cố định SfM, PnP với RANSAC định vị frame kiểm thử bằng các điểm 3D của mô hình đó. Brush nhận hai danh sách ảnh tách biệt. Báo cáo PSNR, SSIM và tỷ lệ định vị thành công. LPIPS chưa tích hợp.

### Hình học so với bản quét laser

Ước lượng Sim(3) từ các cặp tâm camera tương ứng trong bước đánh giá. Báo cáo Accuracy, Completeness, Chamfer L1 và F-score ở 2, 5 và 10 cm. Dùng point cloud hợp nhất của MVS hoặc mesh bề mặt. Chỉ số Completeness phụ thuộc vào phần mesh laser mà video đã quan sát. 2DGS được lên lịch sau khi baseline ổn định.

Ảnh kiểm thử ở gần quỹ đạo video nên phép đo phản ánh chất lượng nội suy góc nhìn. Nếu hai cách chọn frame định vị được số ảnh kiểm thử khác nhau, so sánh PSNR và SSIM trên giao của các ảnh hợp lệ rồi công bố tỷ lệ định vị cho từng cách.
