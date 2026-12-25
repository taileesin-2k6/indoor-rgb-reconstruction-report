# Kiểm thử COLMAP mới trên Sauna và Activity

Dùng COLMAP 4.3.0.dev0 chính thức, commit 62292fe746f7a8d4be37bd92c5ac978d3d31e540, CUDA 12.8 và ONNX Runtime GPU trên RTX 5060 Laptop. Quy trình khóa trước khi chấm: điểm DaD với descriptor LoMa-B128, AnyCalib khởi tạo nội tại, FlexGlue FP16, ghép theo thứ tự quay có tìm lại góc đã đi qua, và Global Mapper. Đầu vào chỉ gồm toàn bộ ảnh long capture RGB. Pose và point cloud công bố chỉ được đọc để căn chỉnh và đánh giá sau khi đóng băng kết quả. Đây là so sánh cả pipeline, vì nhiều bước thay đổi cùng lúc. [COLMAP Feature Matching](https://colmap.github.io/features.html) · [Tài liệu CLI](https://colmap.github.io/cli.html)

| Cảnh | Ảnh chung | RMSE vị trí SIFT gốc / SIFT lọc / COLMAP mới | Trung vị COLMAP mới | Camera cụm chính COLMAP mới | Điểm thưa |
|---|---:|---:|---:|---:|---:|
| Sauna | 486 | 2,363 / 2,201 / 0,449 m | 6,77 cm | 701/702, một cụm | 95.966 |
| Activity | 711 | 0,661 / 0,707 / 0,095 m | 1,74 cm | 759/759, một cụm | 108.234 |

Các phép so trên cùng danh tính ảnh có pose ở cả ba lượt và bản công bố, sau căn chỉnh Sim(3), giữ ngoại lai. Trung vị sai lệch hướng quay giảm từ 175,85° xuống 1,26° ở Sauna và 2,34° xuống 0,57° ở Activity, so với SIFT gốc. Sai lệch gần 180° của Sauna cũ xuất hiện khi căn chỉnh cả mô hình sai bố cục.

Khoảng cách trung vị từ điểm thưa tái tạo tới điểm thưa gần nhất trong bản tác giả, tính trên toàn bộ point cloud, giảm từ 24,95 xuống 5,62 cm ở Sauna, và từ 9,91 xuống 3,88 cm ở Activity. Đây là độ khớp giữa hai point cloud thưa.

Sauna còn năm ảnh liên tiếp lệch 2,73–3,87 m so với cả bản sparse và Polycam. Hai số dư lớn khác trùng với bất đồng giữa hai bộ pose do tác giả công bố. Activity còn ba ảnh lệch 1,27–1,51 m trên toàn tập đối chiếu. Bản tham chiếu Activity khớp pose Polycam. [Nguồn tham chiếu MuSHRoom](https://zenodo.org/records/13986996) · [Ghi chú Activity](https://github.com/TUTvision/MuSHRoom/issues/3)

Chạy đủ hai cảnh mất khoảng 47 phút, đỉnh VRAM lấy mẫu 4.960 MiB. Kết quả chỉ đến COLMAP SfM. Chưa đánh giá mesh, độ sâu hay GGGS.
