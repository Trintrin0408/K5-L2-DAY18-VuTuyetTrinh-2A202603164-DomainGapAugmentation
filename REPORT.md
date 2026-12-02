# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603164
Link fork GitHub: https://github.com/Trintrin0408/K5-L2-DAY18-VuTuyetTrinh-2A202603164-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU T4

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

| Tập | car | person | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|
| test (24 ảnh) | 98 | 24 | 117 | 3 | 2 | 23 |
| train (30 ảnh) | 139 | 15 | 132 | 7 | 15 | 38 |

Lỗi gán nhãn gặp nhiều nhất: ở tập test, model gán cả người đang đi xe đạp hoặc xe máy là `person` (ví dụ r011, r012, r014, r033), nên tôi xóa các box này theo quy tắc nhãn. Ở tập train, model gán phần đầu xe của chính chiếc xe gắn camera (dải tối ở đáy ảnh) thành `car` ở gần 30 box (ví dụ r047, r050, r056, r058), nên tôi xóa hết các box này. Ngoài ra, một số box `car` khác bị gán nhầm vào cây, đồ vật ven đường hoặc bờ rào nên tôi cũng xóa.

Tôi thêm các vật mà nhãn gán sẵn bỏ sót. Các xe được thêm (ví dụ ở r059, r079) đi giữa đường, khá rõ ràng nhưng chỉ thấy mặt sau của xe. Những người được thêm (ví dụ ở r058, r027) ở chỗ ảnh bị nhòe, chỉ thấy thân dưới và đi sát nhau.

Trường hợp khó quyết định: một số xe ở hơi xa, bị lẫn vào ven đường, chỗ cây nhìn hơi giống xe mà cũng không hẳn giống, nên tôi quyết định không gán nhãn.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 63.9

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 46.6 | 67.3 | 26.0 | 75.4 |
| synth_only | 31.6 | 42.3 | 21.0 | 95.5 |

Ở ảnh r028 trong `results/synth_only_misses.jpg`, model `synth_only` bỏ sót cả 13 vật: một số xe bị cắt ở mép ảnh, nhiều xe khác che lấp nhau; người thì hơi biến dạng, nhỏ và ở xa.

So với ảnh thật, ảnh mô phỏng trông giả hơn, ít chi tiết hơn và ít vật hơn, nhưng lại rõ nét hơn.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

**thu1 và thu2 (số lượng ảnh mô phỏng).** Giả thuyết của thu1 là thêm ảnh mô phỏng sẽ làm AP50 trên ảnh thật tăng. thu1 trộn 30 ảnh thật với 200 ảnh mô phỏng chọn ngẫu nhiên (seed 0, không lọc). thu2 giảm còn 100 ảnh mô phỏng để xem có giữ được recall không. thu1 có AP50 cao hơn (50.3, so với 46.2 của thu2 và 46.6 của real_only), nhưng recall của thu1 thấp hơn real_only (50.8 so với 57.4). Vì AP50 của thu1 cao hơn nên các lượt sau tôi dùng 200 ảnh mô phỏng.

**thu3 (augmentation đơn giản: lật ngang).** Giả thuyết là lật ngang (`fliplr` 0.5) sẽ giúp AP50 trên ảnh thật tăng. thu3 giữ nguyên 200 ảnh mô phỏng như thu1 và chỉ thêm lật ngang. Trong `results/thu3_batch.jpg`, ảnh train-s-01-0030 đã bị lật (chữ CARLA trên xe buýt bị ngược) nhưng box vẫn ôm đúng người. AP50 giảm từ 50.3 (thu1) xuống 48.3. Kết quả kém hơn nên tôi không giữ lật ngang.

**thu4 (augmentation nâng cao: mosaic).** Giả thuyết là mosaic giúp model gặp nhiều vật nhỏ và vật bị cắt mép như ảnh đường thật. thu4 giữ 200 ảnh mô phỏng như thu1 và chỉ bật `mosaic` 1.0. Trong `results/thu4_batch.jpg`, ô train-s-04-0058 được ghép từ nhiều mảnh ảnh, và box `person` nhỏ ở mép trên chỉ còn là một mẩu của người bị cắt. Mosaic giúp được xe: thu4 tìm đúng 61 xe so với 56 xe của thu1, nhưng số người tìm đúng giảm từ 6 xuống 4, nên AP50 giảm từ 50.3 xuống 47.2. Vì vậy tôi không giữ mosaic.

**thu5 (chọn lọc ảnh mô phỏng: bỏ ảnh đêm).** Ảnh thật đều chụp ban ngày nhưng một nửa số ảnh mô phỏng là cảnh đêm, nên giả thuyết là bỏ ảnh đêm sẽ giảm lệch domain. thu5 vẫn dùng 200 ảnh mô phỏng nhưng chỉ lấy trong 224 ảnh không phải ban đêm (`night: 0`). thu5 tìm đúng thêm 10 xe so với thu1 (66 so với 56) và recall tăng từ 50.8 lên 59.8, nhưng AP50 là 50.0, gần bằng 50.3 của thu1.

**thu6 (lặp ảnh thật).** Giả thuyết là lặp 30 ảnh thật 3 lần sẽ giúp ảnh thật không bị 200 ảnh mô phỏng lấn át. thu6 giữ cấu hình thu5 và đặt `real: 3`. AP50 giảm từ 50.0 xuống 47.8, nên tôi không giữ việc lặp ảnh thật. Tôi cũng không giữ việc bỏ ảnh đêm vì AP50 của thu5 không cao hơn thu1.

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

Cấu hình tôi chọn là thu1: 30 ảnh thật và 200 ảnh mô phỏng chọn ngẫu nhiên, không augmentation. thu1 có AP50 trên 24 ảnh thật là 50.3, cao hơn real_only 3.7 điểm.

Giới hạn: tập dùng để so và chọn cấu hình chỉ có 24 ảnh thật. Vì quá ít ảnh nên kết quả "thu1 tốt nhất" có thể sai.
