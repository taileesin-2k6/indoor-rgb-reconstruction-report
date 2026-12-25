# COLMAP hiện đại đối chứng trên Kokko

Cùng 428 ảnh RGB long capture bản gốc, độ phân giải 738×994. Lượt mới giữ nguyên cấu hình đã chạy trên Sauna và Activity: COLMAP 4.3.0.dev0 commit 62292fe7, DaD/LoMa-B128, AnyCalib, FlexGlue FP16 với ghép tuần tự và tìm lại góc đã quay, Global Mapper. Không đưa pose, nội tại hay điểm 3D của tác giả vào dựng. Đây là so sánh cả pipeline, gồm nhiều bước thay đổi cùng lúc. [Tài liệu COLMAP](https://colmap.github.io/features.html) · [Dữ liệu tác giả](https://zenodo.org/records/13986996)

| Phương pháp | Camera cụm chính | Điểm thưa | RMSE vị trí trên cùng 319 ảnh | Trung vị vị trí trên 319 ảnh | Trung vị góc |
|---|---:|---:|---:|---:|---:|
| SIFT gốc | 355/428 | 28.076 | 97,55 cm | 85,02 cm | 9,01° |
| SIFT + lọc hướng quay | 354/428 | 27.823 | 10,54 cm | 1,34 cm | 0,25° |
| COLMAP mới | 428/428 | 50.801 | 7,83 cm | 1,22 cm | 0,24° |

Các số camera dùng đúng 319 danh tính chung với mô hình công bố và giữ cả ngoại lai. COLMAP mới xuất một cụm. Trên toàn bộ 348 ảnh có đối chiếu với mô hình tác giả, 345 ảnh lệch dưới 10 cm. Ba ảnh lệch lớn so với bản COLMAP công bố lại khớp gần hơn với Polycam. Hai nguồn tham chiếu bất đồng tại các ảnh này. 80 ảnh còn lại không có pose trong bản sparse công bố nên không được xác nhận bằng phép đo này.

Trong cùng khung phòng, khoảng cách trung vị từ point cloud tái tạo đến điểm gần nhất của tác giả là 33,84 cm (SIFT), 1,16 cm (SIFT lọc) và 4,82 cm (COLMAP mới). Chiều ngược lại là 23,15, 1,35 và 1,76 cm. COLMAP mới có nhiều điểm và phủ rộng hơn, nên thước đo này ghi nhận độ khác nhau giữa hai lần lấy mẫu điểm, không thay thế đánh giá bề mặt với FARO.

Lượt GPU mất 12,9 phút và đạt đỉnh 4.960 MiB VRAM quan sát. So với hai lượt còn lại, COLMAP mới được ưu tiên cho bộ camera trên Kokko nhờ độ phủ và sai số trên ảnh chung. Chưa có kết luận về chất lượng mesh GGGS từ bộ camera này.
