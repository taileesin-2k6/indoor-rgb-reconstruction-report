# Demo Kokko từ 428 ảnh RGB với COLMAP + GGGS

COLMAP nhận đủ 428 ảnh iPhone của MuSHRoom. Kiểm tra tính nhất quán của các mối nối trên toàn quỹ đạo, rồi chạy lại COLMAP trên đồ thị đã xác minh, cho một cụm chính với 167 camera. Trên 151 camera có tham chiếu, RMSE căn chỉnh là 4,08 cm. GGGS dùng 167 ảnh và camera này để dựng. FARO chỉ tham gia căn chỉnh và đánh giá sau khi đã lưu đầu ra cùng mã băm.

## Hình học

Mesh sau lọc cụm có 461.710 đỉnh và 887.326 tam giác. Độ phủ vùng FARO nhìn thấy từ ít nhất một camera, có tính che khuất, là 82,2%. Precision dùng tất cả các điểm dự đoán đối chiếu toàn bộ FARO. Với vùng quan sát, recall lấy mẫu trên phần FARO đã quan sát.

| Phạm vi | F-score 5 cm | F-score 10 cm | Accuracy trung bình | Completeness trung bình | Chamfer L1 |
|---|---:|---:|---:|---:|---:|
| Toàn bộ FARO | 55,77% | 68,19% | 0,179 m | 0,394 m | 0,573 m |
| Phần FARO thấy từ ít nhất một camera | 60,61% | 72,88% | 0,179 m | 0,287 m | 0,466 m |

Ảnh Blender cùng góc nhìn thể hiện được bếp, hành lang và khu ghế; hình học vẫn còn lỗ ở trần, nhiễu quanh đồ nội thất và bề mặt thừa gần cửa sổ. So với GGGS 35 góc trước, F-score toàn FARO tăng, trên một bộ camera và cấu hình bộ nhớ khác. Đây là bản demo dùng toàn bộ nguồn RGB cho SfM; ảnh render đã tham gia dựng, nên không có điểm PSNR/SSIM/LPIPS trên ảnh giữ lại. Không có kết quả GGGS cho sauna và activity ở mốc này.

## Tài nguyên

Một lượt GGGS 7.000 bước, nạp ảnh trên CPU và giới hạn một triệu Gaussian, lưu 996.302 Gaussian. Huấn luyện 235,6 s, đỉnh VRAM 2.589 MiB. Trích mesh 16,5 s và 881 MiB VRAM ở lượt khôi phục. Render 167 ảnh mất 82,5 s và 987 MiB VRAM. Đỉnh RAM máy khi trích mesh là khoảng 11,8 GiB. Lượt trích đầu bị gián đoạn khi Open3D cấp phát RAM. Lượt khôi phục giảm số block TSDF cấp phát ban đầu từ 300.000 xuống 65.536; 4.378 block thực tế được dùng để tích hợp 167 ảnh, giữ nguyên kích thước voxel và ngưỡng cắt độ sâu.

Lượt này vượt mức 40% F-score 5 cm trên một cảnh. Điểm trên cả ba cảnh và tiêu chí hình học toàn phòng vẫn chưa được xác nhận.
