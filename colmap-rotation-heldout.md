# Kiểm thử bộ lọc hướng quay COLMAP trên Sauna và Activity

Đồ án tái tạo từ RGB iPhone. Bộ lọc hướng quay đã được phát triển trên Kokko, sau đó khóa cấu hình trước khi thử hai cảnh độc lập. Mỗi cảnh dùng cùng ảnh long capture, cùng dữ liệu SIFT đã ghép và cùng Incremental COLMAP. Lượt bật lọc chỉ thay đổi các cặp ảnh được giữ lại. Pose và point cloud công bố được dùng sau khi tái tạo để căn chỉnh Sim(3) và đánh giá trên cùng danh tính ảnh. Đợt này chỉ có SfM và point cloud thưa.

| Cảnh | Camera cụm chính, tắt → bật | Điểm thưa, tắt → bật | Ảnh chung với tham chiếu ở cả hai lượt | RMSE vị trí, tắt → bật |
|---|---:|---:|---:|---:|
| Sauna | 601 → 601 | 116.523 → 112.528 | 486 | 2,36 → 2,20 m |
| Activity | 734 → 721 | 84.597 → 80.950 | 711 | 0,66 → 0,71 m |

## Sauna

Hai lượt giữ đúng cùng 601 ảnh trong cụm chính. Số cụm giảm từ ba xuống hai. Sai lệch vị trí trung vị giảm từ 1,86 m xuống 1,67 m trên 486 ảnh chung, nhưng nhiều vị trí vẫn lệch vài mét. Một lỗi quan trọng là ghép nhầm các mảng vách gỗ có hướng nhìn gần giống nhau: camera có thể sai vị trí dù hướng quay gần đúng. Bản công bố có 545 camera và 117.608 điểm thưa.

## Activity

So riêng mỗi lượt với tập ảnh tham chiếu mà nó đăng ký được cho RMSE 1,26 m trên 724 ảnh và 0,71 m trên 711 ảnh. Sự cải thiện biểu kiến đi kèm việc một nhóm ảnh sai lệch bị tách sang cụm phụ. Trên đúng 711 ảnh chung, sai lệch vị trí trung vị tăng từ 13,4 cm lên 23,1 cm và RMSE cũng tăng. Bản công bố có 745 camera và 92.656 điểm thưa. Camera trong bản phát hành khớp pose Polycam, nên đây là tham chiếu của tác giả với nguồn pose khác một lượt SfM độc lập.

## Kết luận

Bộ lọc giúp sửa cú gập lớn ở Kokko. Trên hai cảnh giữ lại, nó cải thiện nhẹ Sauna nhưng quỹ đạo vẫn lệch lớn, và trên Activity nó làm xấu đi kết quả trên cùng tập ảnh. Vì vậy chưa có bằng chứng để bật bộ lọc hướng quay như một giải pháp độc lập mặc định cho video indoor. Kiểm tra hướng quay không đủ để phát hiện ghép nhầm những vị trí khác nhau có hướng nhìn gần giống nhau. Không điều chỉnh ngưỡng theo Sauna hay Activity.

[Nguồn mô hình MuSHRoom](https://zenodo.org/records/13986996) · [Ghi chú của tác giả về Activity](https://github.com/TUTvision/MuSHRoom/issues/3)
