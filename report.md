# Báo cáo Day 17 · Neural Network Architectures

Mọi lượt dùng 55.000 ảnh train và 2 epoch. Các accuracy dưới đây lấy từ `results.csv`; cấu hình được chọn theo validation, không theo test.

## 1. MLP và CNN

| Model | Tham số | Val accuracy (3 seed, %) |
|---|---:|---:|
| MLP | 50.890 | 95,26 ± 0,37 |
| CNN | 9.098 | 98,09 ± 0,12 |

CNN đạt validation cao hơn 2,83 điểm phần trăm với khoảng 5,6 lần ít tham số hơn. `unfold` biến mỗi vùng ảnh thành một cột; cùng một kernel được nhân với mọi cột. Việc chia sẻ trọng số giúp CNN phát hiện cùng một nét ở nhiều vị trí mà không cần bộ trọng số riêng cho từng vị trí.

## 2. Xáo trộn pixel

Ở seed 0, MLP có `val_acc` 94,90% trên ảnh thường và 95,28% khi cả ảnh train, val và test dùng cùng hoán vị pixel cố định. CNN giảm từ 98,18% xuống 94,56%. MLP học từ vector phẳng nên không phụ thuộc nhiều vào thứ tự không gian liền kề. CNN dựa vào các vùng lân cận và kernel dùng chung; hoán vị phá vỡ cấu trúc đó.

## 3. Thử nghiệm thay đổi tại seed 0

| Cấu hình | Val acc (%) | Val shift4 (%) | Tham số | p95 (ms) | Train (s) |
|---|---:|---:|---:|---:|---:|
| CNN gốc `w8-flatten` | 98,18 | 61,40 | 9.098 | 0,840 | 22,9 |
| CNN + augmentation `w8-flatten-aug2` | 98,02 | 90,94 | 9.098 | 0,637 | 26,8 |
| CNN + BatchNorm `w8-flatten-bn` | 98,16 | 64,16 | 9.146 | 0,874 | 33,6 |
| LSTM `default` | 96,98 | 49,82 | 24.714 | 1,707 | 16,4 |

Ngưỡng chọn là 97,68% (`98,18% - 0,50` điểm phần trăm). Augmentation và BatchNorm đạt ngưỡng; augmentation có `val_shift4` cao nhất nên được chọn. LSTM là kiến trúc khác CNN được thử, nhưng không đạt ngưỡng. Augmentation không tăng số tham số và cải thiện đáng kể độ bền khi dịch, với thời gian train seed 0 cao hơn 3,9 giây; thời gian dự đoán đo được thấp hơn CNN gốc trong lượt này.

## 4. Cấu hình chọn và rủi ro

Chọn CNN `w8-flatten-aug2` (`--augment 2`). Qua seed 0/1/2, `val_acc` là 98,02% / 97,90% / 97,82%, trung bình 97,91 ± 0,10%; `val_shift4` là 90,94% / 89,52% / 89,86%, trung bình 90,11 ± 0,74%. CNN gốc đạt lần lượt trung bình 98,09 ± 0,12% và 60,33 ± 1,40%. Trên test, cấu hình chọn đạt `test_acc` trung bình 98,50 ± 0,08%, `shift2_acc` 97,73 ± 0,09% và `shift4_acc` 91,05 ± 0,60%. Nó có 9.098 tham số, p95 dự đoán trung vị 0,701 ms và train trung bình 28,7 giây.

Rủi ro còn lại: augmentation chỉ mô phỏng dịch tối đa 2 pixel khi train; độ bền này không đảm bảo với chữ viết có độ lệch, độ dày nét hoặc kiểu dáng khác nhiều so với MNIST.

## Bonus · Diffusion

TinyUNet (349.633 tham số) được huấn luyện 3 epoch trên 20.000 ảnh train; loss cuối là 0,0445. Cùng checkpoint và seed 0 sinh 64 ảnh bằng DDIM với eta=1. Trên CPU, 200 lần gọi mất 38,33 s, 20 lần mất 3,48 s và 5 lần mất 1,65 s. 200 lần tạo nét số rõ hơn; 20 lần nhanh hơn khoảng 11 lần nhưng một số nét kém rõ; 5 lần nhanh nhất nhưng ảnh còn nhiều nhiễu và chữ số khó nhận hơn. Độ trễ mỗi lần gọi không hoàn toàn cố định do chi phí khởi động và lấy mẫu.

| Lần gọi mạng | Thời gian cho 64 ảnh | Ảnh |
|---:|---:|---|
| 200 | 38,33 s | `samples_200.png` |
| 20 | 3,48 s | `samples_20.png` |
| 5 | 1,65 s | `samples_5.png` |
