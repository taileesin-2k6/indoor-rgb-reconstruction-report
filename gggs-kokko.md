# COLMAP + GGGS trên MuSHRoom kokko

Báo cáo thực nghiệm cục bộ cho đồ án tái tạo phòng 3D từ RGB iPhone. Đợt đầu chạy khoảng 52 phút, có ba cấu hình huấn luyện hoàn chỉnh, hai lượt dừng sớm và một lượt kiểm tra kernel. Giữ nguyên baseline. Chưa chạy GGGS trên sauna và activity.

## Dữ liệu và phương pháp

COLMAP incremental tự ước lượng camera từ RGB. Cụm SfM được kiểm chứng có 35 ảnh tái tạo và RMSE căn chỉnh tâm camera 2,53 cm trên 32 ảnh có tham chiếu. Trong 19 ảnh giữ lại, 7 ảnh định vị được bằng PnP từ RGB. Các lượt SfM bao phủ rộng hơn có quỹ đạo bị gập hoặc sai lệch lớn. GGGS, MVS và 2DGS dùng cùng mô hình camera 35 ảnh để so sánh hình học. FARO và pose tham chiếu chỉ được dùng sau khi tái tạo để căn chỉnh và đánh giá.

Dùng GGGS chính thức tại commit `23b418c2f0f19b30b251acad6fe13445dae968c7`, Torch 2.8 + CUDA 12.8 với extension biên dịch cho Blackwell sm_120. Bản thử bổ sung danh sách ảnh tái tạo và giữ lại, tham số TSDF quy mô phòng và tên tệp ảnh render. Trích mesh bằng TSDF Open3D trên CPU. Lượt này chưa chạy Marching Tetrahedra. [Paper GGGS](https://arxiv.org/abs/2601.17835) · [Mã nguồn chính thức](https://github.com/HKUST-SAIL/Gaussian-Splatting-with-Stochastic-Solids)

## Hình học

| Phương pháp | Accuracy toàn cảnh | Completeness toàn cảnh | Chamfer L1 toàn cảnh | F@5 / F@10 toàn FARO | F@5 / F@10 vùng quan sát |
|---|---:|---:|---:|---:|---:|
| COLMAP MVS point cloud | 0,137 m | 0,959 m | 1,097 m | 30,9% / 37,1% | 49,7% / 58,0% |
| 2DGS mesh | 0,463 m | 0,548 m | 1,011 m | 18,3% / 28,7% | 24,0% / 37,3% |
| GGGS cấu hình 3, mesh trước lọc cụm | 0,319 m | 0,876 m | 1,195 m | 30,7% / 34,9% | 47,2% / 52,7% |
| GGGS cấu hình 3, mesh sau lọc cụm | 0,320 m | 1,028 m | 1,347 m | 30,2% / 33,9% | 47,1% / 51,8% |

Các phương pháp dùng cùng Sim(3) và mẫu FARO. Tập quan sát là 51,2% diện tích mẫu FARO, xác định bằng trường nhìn và raycast che khuất từ 35 camera. Recall vùng quan sát dùng tập đó. Precision vẫn so tất cả điểm dự đoán với toàn bộ FARO để giữ hình phạt cho các bề mặt thừa.

Ở ba góc giữ lại và các góc tổng quan render trong Blender, nhận ra hành lang, cửa trượt và khu ghế. Trần và một phần sàn bị thủng, mặt tường còn gợn, mép tủ và vùng cửa sổ có bề mặt dựng sai. Render Gaussian và mesh có chất lượng khác nhau ở các khu vực này.

## Render và tài nguyên

Cấu hình 3 chạy 7.000 bước ở nửa độ phân giải, giữ khoảng 1,21 triệu Gaussian. Trên 7 ảnh giữ lại định vị được, điểm trung bình là PSNR 17,81 dB, SSIM 0,692 và LPIPS 0,377 (AlexNet), 0,425 (VGG). MVS và 2DGS chưa có render trên cùng ảnh giữ lại trong đợt này.

| Công đoạn cấu hình 3 | Thời gian | Đỉnh VRAM quan sát |
|---|---:|---:|
| Huấn luyện | 277,4 s | 7.700 MiB |
| Render | 9,0 s | 992 MiB |
| Trích mesh TSDF | 23,3 s | 998 MiB |

Mức cao nhất trong ba lượt hoàn chỉnh là 7.702 MiB trên tổng 8.151 MiB vật lý. Peak được lấy mẫu định kỳ. Dữ liệu này chỉ chứng minh khả năng chạy trên cụm 35 ảnh.

## Kết luận đợt đầu

Chưa đạt mức F@5 tối thiểu 40% của một cảnh khi chấm toàn bộ FARO, kể cả mức 60% tại 5 cm và 80% tại 10 cm đặt cho trung bình ba cảnh. Giới hạn chính là thiếu quỹ đạo COLMAP đáng tin cậy bao phủ cả phòng, cùng các lỗi bề mặt ở cửa sổ và vùng ít quan sát. Đã dừng tối ưu ở ba cấu hình hoàn chỉnh. Chưa khóa cấu hình phòng hoàn chỉnh để chạy hai cảnh kiểm thử.
