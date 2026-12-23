[Mở báo cáo trên GitHub Pages](https://taileesin-2k6.github.io/indoor-rgb-reconstruction-report/)

Báo cáo tiến độ · 23/12/2026

# Tái tạo phòng 3D từ một video RGB

High-Fidelity Indoor 3D Reconstruction from Monocular RGB Video Using Structure-from-Motion and Gaussian Splatting

MuSHRoom · Baseline ba cảnh

## Từ video đến mô hình

Một video từ camera đơn cung cấp các quan sát RGB. Pipeline tự ước lượng nội tại, vị trí camera và điểm 3D từ những frame huấn luyện. Dữ liệu tham chiếu chỉ được đưa vào bước đánh giá sau khi dựng xong.

1. **Video RGB** Lấy khoảng 200 frame theo thời gian
2. **COLMAP SfM** SIFT, RANSAC, tam giác hóa và bundle adjustment
3. **Brush 3DGS** Gaussian PLY để xem tương tác và render ảnh
4. **COLMAP MVS** PatchMatch và hợp nhất thành point cloud dày

### Baseline chọn frame đều

MuSHRoom cung cấp chuỗi ảnh đã trích từ camera iPhone. Mỗi cảnh lấy 150 frame từ lượt quay dài, giữ riêng khoảng một phần tám để đánh giá. Cấu hình giai đoạn này dùng lấy mẫu đều theo thứ tự ảnh.

## Thực nghiệm

[Tải bảng benchmark CSV](benchmark.csv)

MuSHRoom ghi hình các phòng thật bằng iPhone và có mesh tham chiếu từ máy quét FARO. Cả ba cảnh đã chọn có gói RGB iPhone trong danh sách phát hành. [Bản phát hành RGB iPhone](https://zenodo.org/records/10230733) · [Tài liệu dataset](https://github.com/TUTvision/MuSHRoom)

| Scene | Vai trò | RGB | FARO | Baseline |
| --- | --- | --- | --- | --- |
| kokko | Phát triển baseline | 428 ảnh | Đã nhập | Brush và MVS hoàn tất |
| sauna | Kiểm thử độc lập 1 | 702 ảnh | Đã nhập | Brush và MVS hoàn tất |
| activity | Kiểm thử độc lập 2 | 759 ảnh | Đã nhập | Brush và MVS hoàn tất |

Cấu hình lượt chạy đầu dùng cạnh ảnh tối đa 960 px cho SfM và Brush, 750.000 Gaussian, 12.000 bước huấn luyện và cạnh ảnh tối đa 640 px cho MVS. Pipeline lấy mẫu mức dùng bộ nhớ toàn GPU mỗi 250 ms. Đỉnh tổng bộ nhớ quan sát được là 3.557 MiB trên GPU có 8.151 MiB. Một số lượt chạy chồng lấp trên GPU, nên số đo là mức dùng toàn thiết bị tại thời điểm lấy mẫu.

### Kết quả bước đầu trên kokko

| Mapper COLMAP | Frame train đăng ký | Frame test định vị | PSNR | SSIM | Điểm MVS |
| --- | --- | --- | --- | --- | --- |
| Incremental | 35 / 131 | 7 / 19 | 17,75 dB | 0,720 | 110.150 |
| Global | 108 / 131 | 10 / 19 | 17,99 dB | 0,722 | 178.365 |

Hai lượt dùng cùng 150 ảnh lấy mẫu đều. Hàng incremental dùng cụm SfM lớn nhất trong bốn cụm. Hàng global có một cụm. Điểm trong mỗi hàng tính trên ảnh kiểm thử định vị được của lượt đó. Trên 6 ảnh hợp lệ chung, PSNR của incremental và global lần lượt là 17,88 và 18,91 dB, SSIM lần lượt là 0,739 và 0,750. Đỉnh VRAM quan sát khi chạy Brush tương ứng là 1.444 và 1.615 MiB.

![Ảnh iPhone giữ lại của kokko](media/kokko-rgb.jpg)

Ảnh iPhone giữ lại

![Ảnh kokko do Brush render từ mô hình incremental](media/kokko-brush.jpg)

Brush · Lượt incremental

Ví dụ lấy ảnh có PSNR trung vị trong bảy góc nhìn định vị được. Ảnh RGB thuộc [MuSHRoom của Xuqian Ren, CC BY 4.0](https://zenodo.org/records/10230733).

### Kiểm thử độc lập

| Scene | Frame train đăng ký | Frame test định vị | PSNR | SSIM | Điểm MVS |
| --- | --- | --- | --- | --- | --- |
| sauna | 111 / 131 | 7 / 19 | 15,58 dB | 0,624 | 156.722 |
| activity | 117 / 131 | 4 / 19 | 14,05 dB | 0,514 | 98.731 |

## Đánh giá hình ảnh và hình học

### Ảnh từ góc nhìn giữ lại

Mỗi nhóm tám khoảng lấy mẫu giữ lại một ảnh RGB. SfM chỉ dùng frame huấn luyện. Sau khi cố định SfM, PnP với RANSAC định vị frame kiểm thử bằng các điểm 3D của mô hình đó. Brush nhận hai danh sách ảnh tách biệt. Báo cáo PSNR, SSIM và tỷ lệ định vị thành công. LPIPS chưa tích hợp.

### Hình học so với bản quét laser

Ước lượng Sim(3) từ các cặp tâm camera đã được đưa về hệ FARO trong bước đánh giá. Tâm camera tham chiếu và phép căn chỉnh do dataset cung cấp chỉ được đọc ở bước này. Báo cáo Accuracy, Completeness, Chamfer L1 và F-score ở 2, 5 và 10 cm. Dùng point cloud hợp nhất của MVS hoặc mesh bề mặt. Chỉ số Completeness phụ thuộc vào phần mesh laser mà video đã quan sát. 2DGS được huấn luyện 7.000 bước trên mô hình SfM incremental của kokko rồi trích bề mặt bằng TSDF.

### Hình học so với FARO

| Phương pháp | RMSE căn chỉnh | Accuracy | Completeness | Chamfer L1 | F-score @ 5 cm |
| --- | --- | --- | --- | --- | --- |
| kokko · Incremental · MVS | 0,025 m | 0,137 m | 0,959 m | 1,097 m | 0,309 |
| kokko · Global · MVS | 2,189 m | 0,733 m | 2,834 m | 3,567 m | 0,000 |
| kokko · Incremental · 2DGS mặc định | 0,025 m | 0,342 m | 1,902 m | 2,243 m | 0,00013 |
| kokko · Incremental · 2DGS trích lại mesh | 0,025 m | 0,463 m | 0,548 m | 1,011 m | 0,182 |
| sauna · Global · MVS | 2,905 m | 0,914 m | 3,022 m | 3,936 m | 0,000 |
| activity · Global · MVS | 4,181 m | 0,078 m | 4,573 m | 4,651 m | 0,000 |

Căn chỉnh Sim(3) có sai số lớn trên kokko · Global · MVS (2,189 m), sauna · Global · MVS (2,905 m), activity · Global · MVS (4,181 m). Các điểm hình học này cần được đọc cùng với sai số căn chỉnh. Đối chứng MVS và 2DGS dùng cùng mô hình SfM incremental. Accuracy và Completeness trong bảng là khoảng cách trung bình hai chiều, tính bằng mét.

Trong 2DGS mặc định, ngưỡng cắt TSDF là 0,96 đơn vị SfM. Trích lại từ cùng checkpoint ở ngưỡng 12,15, tức phân vị 99 của độ sâu quan sát được từ COLMAP, cải thiện Completeness từ 1,902 m xuống 0,548 m. So với MVS, lượt trích lại phủ nhiều bề mặt hơn nhưng có sai số Accuracy lớn hơn và F-score 5 cm thấp hơn. Thử nghiệm ngưỡng này được thực hiện trên cảnh phát triển.

![So sánh hình học Kokko từ MVS, 2DGS mặc định và 2DGS dùng ngưỡng độ sâu SfM](media/kokko-geometry.png)

Cùng góc nhìn và cùng khung tọa độ SfM của kokko. Dữ liệu được lấy mẫu và hiển thị trong khung cố định theo vùng trung tâm của point cloud MVS.

Ảnh kiểm thử ở gần quỹ đạo video nên phép đo phản ánh chất lượng nội suy góc nhìn. Báo cáo số ảnh định vị được để thể hiện phạm vi của PSNR và SSIM.
