# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603164
Link fork GitHub: https://github.com/Trintrin0408/K5-L2-DAY18-VuTuyetTrinh-2A202603164-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

…

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 63.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 46.6 | 67.3 | 26.0 | 75.4 |
| synth_only | 31.6 | 42.3 | 21.0 | 95.5 |

…

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 46.6 | 67.3 | 26.0 | 57.4 | 71.4 | 75.4 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 31.6 | 42.3 | 21.0 | 27.0 | 78.6 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 50.3 | 66.3 | 34.4 | 50.8 | 72.9 | 99.8 |
| thu5 | 30+200+0 | 400 | 480 | 10 | 50.0 | 70.4 | 29.6 | 59.8 | 69.5 | 99.8 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 48.3 | 68.1 | 28.5 | 53.3 | 69.1 | 99.8 |
| thu6 | 90+200+0 | 400 | 480 | 10 | 47.8 | 70.3 | 25.2 | 57.4 | 76.1 | 99.5 |
| thu4 | 30+200+0 | 400 | 480 | 10 | 47.2 | 67.7 | 26.8 | 53.3 | 73.0 | 98.1 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 46.2 | 66.1 | 26.4 | 56.6 | 73.4 | 100.0 |

…
