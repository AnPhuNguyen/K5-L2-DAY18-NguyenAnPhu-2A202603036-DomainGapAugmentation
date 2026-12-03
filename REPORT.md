# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603037
Link fork GitHub: https://github.com/AnPhuNguyen/K5-L2-DAY18-NguyenAnPhu-2A202603036-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): …

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

- Kết quả từ lệnh `labels`:
```
test: 75 car, 15 person · so với gán sẵn: giữ nguyên 89, chỉnh 1, thêm 0, xóa 53
train: 114 car, 3 person · so với gán sẵn: giữ nguyên 116, chỉnh 1, thêm 0, xóa 60
```

- Lỗi gán nhãn:
    * Một số box annotate không vừa với 12 x 12 px
    * Gán nhãn person cho cả người lái xe máy, đạp xe đạp
    
- Trường hợp khó quyết định: 
    * r026: 2 box car liền nhau vì vị trí đó trong ảnh nhìn giống như xe xếp hàng dọc, tại vị trí lần lượt như sau 
        + (200, 163) – (220, 177) px
        + (209, 159) – (236, 175) px

- Trích dẫn ít nhất 2 tên ảnh
    * [r011.jpg](data\images\test_real\r011.jpg)
    * [r026.jpg](data\images\test_real\r026.jpg)
    * [r020.jpg](data\images\test_real\r020.jpg)
    * [r014.jpg](data\images\test_real\r014.jpg)


## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 55.5

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 46.4 | 75.2 | 17.6 | 81.7 |
| synth_only | 40.0 | 48.8 | 31.1 | 95.5 |


## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

…

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

- kết quả từ lệnh `python scripts/lab.py compare`:

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 46.4 | 75.2 | 17.6 | 62.2 | 77.8 | 81.7 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 40.0 | 48.8 | 31.1 | 34.4 | 73.8 | 95.5 

- Cấu hình đã chọn: GPU - CUDA

- Chênh lệch AP50 so với `real_only`: 13,8
