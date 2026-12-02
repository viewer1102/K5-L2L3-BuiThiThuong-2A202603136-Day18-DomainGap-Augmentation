# Báo cáo Day 18

Mã số: 2A202603136  
Link fork GitHub: https://github.com/viewer1102/K5-L2L3-BuiThiThuong-2A202603136-Day18-DomainGap-Augmentation  
Nơi train và thiết bị (CPU/GPU): Máy cá nhân chạy Windows, CPU.

## 1. Dữ liệu và rà nhãn

| Tập | Số ảnh | Giữ nguyên | Chỉnh | Thêm | Xóa | Box sau rà |
|---|---:|---:|---:|---:|---:|---:|
| Test thật | 24 | 124 | 4 | 2 | 15 | 130 |
| Train thật | 30 | 145 | 2 | 5 | 30 | 152 |

Số liệu được tái tính theo quy tắc của lệnh `labels` bằng cách đối chiếu XML đã xuất với nhãn gán sẵn. Lỗi tôi gặp nhiều nhất là người đang đi xe đạp bị gán nhãn `person`. Theo quy tắc của bài, tôi xóa hai box `person` ở vị trí hai người đi xe đạp bên phải đường trong `r011.jpg`. Tôi cũng thường gặp nhãn `car` gán vào phần xe gắn camera lọt vào khung hình, ví dụ ở mép dưới ảnh `r030.jpg`. Hai nhóm lỗi này là lý do tôi xóa nhiều box hơn số box chỉnh hoặc thêm.

Trường hợp khó quyết định là `r058.jpg`, nơi ô che khuất một phần người cạnh cột đèn giao thông. Tôi lấy phần người còn nhìn thấy để xác định biên box. Do thời gian rà hạn chế, tôi ưu tiên xóa các nhãn sai rõ ràng để kịp chạy train. Tôi dành ít thời gian hơn cho việc tìm vật thể bị bỏ sót và chỉnh biên box, nên bộ nhãn có thể vẫn còn thiếu box hoặc có box chưa sát vật thể.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 66.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 45.3 | 61.2 | 29.4 | 77.0 |
| synth_only | 32.9 | 46.2 | 19.6 | 99.8 |

Cùng model `synth_only` đạt 99.8 AP50 trên ảnh mô phỏng và 32.9 trên ảnh thật. Trong `results/synth_only_misses.jpg`, box đỏ của người gần giữa `r028.jpg`, ngay bên trái cụm xe đỗ, cho thấy model chưa có dự đoán khớp. Cảnh thật có nhiều xe đỗ sát nhau và nhiều chi tiết nền. Trong các mẫu như `train-s-01-0018.jpg` ở `results/synth_only_batch.jpg`, người mô phỏng đứng trên nền đường trống cạnh xe buýt và dễ tách khỏi cảnh hơn.

## 3. Quá trình thử nghiệm

Các lượt thử dùng seed 0, 400 bước, ảnh 480 và freeze 10. Ảnh CARLA được chọn theo số lượng cấu hình, không đặt bộ lọc thời tiết, số vật thể hay danh sách loại trừ. Hai lượt augmentation dùng cấu hình dữ liệu của `thu2` làm mốc và áp dụng biến đổi lúc train.

- **thu1.** Giả thuyết thêm 200 ảnh CARLA vào 30 ảnh thật sẽ tăng AP50 trên ảnh thật. AP50 chung đạt 45.9 (+0.6 so với `real_only`). Điểm xe tăng từ 61.2 lên 66.6, còn điểm người giảm từ 29.4 xuống 25.2. Lượt sau giảm lượng ảnh CARLA để xem lớp người có cải thiện không.
- **thu2.** Giả thuyết giảm từ 200 xuống 100 ảnh CARLA sẽ cải thiện kết quả trên ảnh thật. AP50 chung đạt 50.1 (+4.2 so với `thu1`), điểm người tăng lên 36.3 và điểm xe giảm còn 63.9. Chọn lượt này làm mốc để thử riêng hai phép augmentation.
- **thu3.** Giả thuyết lật ngang (`fliplr: 0.5`) giúp model học vật thể ở cả hai phía khung hình. AP50 chung tăng 5.4 điểm so với `thu2`, lên 55.5. Trong `results/thu3_batch.jpg`, mẫu `train-s-01-0056.jpg` có chữ trên thân xe buýt bị đảo chiều, và box lớp 0 vẫn bao quanh người mặc đỏ. Giữ `thu3` làm ứng viên tốt nhất.
- **thu4.** Giả thuyết mosaic (`mosaic: 0.5`) tăng đa dạng ngữ cảnh cho vật thể. AP50 chung giảm 6.1 điểm so với `thu2`, xuống 44.0, trong đó AP50 người giảm 16.4 điểm. Ở ô mang tên `train-s-01-0030.jpg` trong `results/thu4_batch.jpg`, thấy đường ghép cảnh và box người sát mép phải. Đây là một dấu hiệu để xem xét khi phân tích kết quả. Ảnh batch riêng lẻ chưa xác định được nguyên nhân giảm điểm. Chọn cấu hình lật ngang của `thu3`.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 45.3 | 61.2 | 29.4 | 54.6 | 68.9 | 77.0 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.9 | 46.2 | 19.6 | 29.2 | 86.4 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 55.5 | 68.4 | 42.6 | 59.2 | 78.6 | 99.7 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 50.1 | 63.9 | 36.3 | 55.4 | 76.6 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 45.9 | 66.6 | 25.2 | 55.4 | 69.9 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 44.0 | 68.0 | 19.9 | 56.2 | 70.2 | 99.8 |

Cấu hình đã chọn là `thu3`, gồm 30 ảnh thật, 100 ảnh CARLA và lật ngang lúc train. Cấu hình đạt 55.5 AP50 trên 24 ảnh thật, tăng 10.2 điểm so với `real_only`. AP50 xe tăng 7.2 điểm và AP50 người tăng 13.2 điểm. Vì cùng 24 ảnh được dùng để so nhiều lượt rồi chọn cấu hình, mức tăng có thể phụ thuộc vào tập ảnh này. Cần đánh giá lại trên tập ảnh thật độc lập để biết mức cải thiện có duy trì hay không.
