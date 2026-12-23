[Mở báo cáo trên GitHub Pages](https://taileesin-2k6.github.io/indoor-rgb-reconstruction-report/)

Báo cáo tiến độ · 23/12/2026

# Tái tạo phòng 3D từ một video RGB

High-Fidelity Indoor 3D Reconstruction from Monocular RGB Video Using Structure-from-Motion and Gaussian Splatting

MuSHRoom · Baseline RGB iPhone

## Từ video đến mô hình

Một video từ camera đơn cung cấp các quan sát RGB. Pipeline tự ước lượng nội tại, vị trí camera và điểm 3D từ những frame huấn luyện. Dữ liệu tham chiếu chỉ được đưa vào bước đánh giá sau khi dựng xong.

1. **Video RGB** Lấy khoảng 200 frame theo thời gian
2. **COLMAP SfM** SIFT, RANSAC, tam giác hóa và bundle adjustment
3. **Brush 3DGS** Gaussian PLY để xem tương tác và render ảnh
4. **COLMAP MVS** PatchMatch và hợp nhất thành point cloud dày

### Baseline chọn frame đều

MuSHRoom cung cấp chuỗi ảnh đã trích từ camera iPhone. Mỗi cảnh lấy 150 frame từ lượt quay dài, giữ riêng khoảng một phần tám để đánh giá. Cấu hình giai đoạn này dùng lấy mẫu đều theo thứ tự ảnh.

## Thực nghiệm

MuSHRoom ghi hình các phòng thật bằng iPhone và có mesh tham chiếu từ máy quét FARO. Cả ba cảnh đã chọn có gói RGB iPhone trong danh sách phát hành. [Bản phát hành RGB iPhone](https://zenodo.org/records/10230733) · [Tài liệu dataset](https://github.com/TUTvision/MuSHRoom)

| Scene | Vai trò | RGB | FARO | Baseline |
| --- | --- | --- | --- | --- |
| `kokko` | Phát triển baseline | Đang nhập | Đang nhập | Chờ RGB |
| `sauna` | Kiểm thử độc lập 1 | Trong hàng tải | Trong hàng tải | Chờ RGB |
| `activity` | Kiểm thử độc lập 2 | Trong hàng tải | Trong hàng tải | Chờ RGB |

Cấu hình lượt chạy đầu dùng cạnh ảnh tối đa 960 px cho SfM và Brush, 750.000 Gaussian, 12.000 bước huấn luyện và cạnh ảnh tối đa 640 px cho MVS. Pipeline lấy mẫu mức dùng bộ nhớ toàn GPU mỗi 250 ms.

## Đánh giá hình ảnh và hình học

### Ảnh từ góc nhìn giữ lại

Mỗi nhóm tám khoảng lấy mẫu giữ lại một ảnh RGB. SfM chỉ dùng frame huấn luyện. Sau khi cố định SfM, PnP với RANSAC định vị frame kiểm thử bằng các điểm 3D của mô hình đó. Brush nhận hai danh sách ảnh tách biệt. Báo cáo PSNR, SSIM và tỷ lệ định vị thành công. LPIPS chưa tích hợp.

### Hình học so với bản quét laser

Ước lượng Sim(3) từ các cặp tâm camera đã được đưa về hệ FARO trong bước đánh giá. Tâm camera tham chiếu và phép căn chỉnh do dataset cung cấp chỉ được đọc ở bước này. Báo cáo Accuracy, Completeness, Chamfer L1 và F-score ở 2, 5 và 10 cm. Dùng point cloud hợp nhất của MVS hoặc mesh bề mặt. Chỉ số Completeness phụ thuộc vào phần mesh laser mà video đã quan sát. 2DGS được lên lịch sau khi baseline ổn định.

Ảnh kiểm thử ở gần quỹ đạo video nên phép đo phản ánh chất lượng nội suy góc nhìn. Báo cáo số ảnh định vị được để thể hiện phạm vi của PSNR và SSIM.
