# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (theo cấu hình mặc định của lab).
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): Bộ test gồm 30 ảnh lấy từ 3 video/clip ghi hình. Trong đó, `car` là lớp có số lượng đối tượng xuất hiện nhiều, `pedestrian` xuất hiện ít hơn và `truck` có số lượng tương đối ít. Phân bố dữ liệu giữa các lớp chưa đồng đều.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** Chọn 20 ảnh từ các đoạn ghi, ưu tiên sự đa dạng về bối cảnh và thời điểm xuất hiện, hạn chế chọn các ảnh gần như trùng lặp. Mục đích là tạo tập dữ liệu huấn luyện ban đầu có tính đại diện.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): Chỉ gán nhãn khi đối tượng có thể nhận diện tương đối rõ ràng, Không gán nhãn các đối tượng quá nhỏ hoặc không đủ thông tin để xác định chính xác.

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.588 | 0.755 | 0.733 | 0.744 | 0.833 | 0.139 | 0.794 |
| round0 | 20 | 0.587 | 0.789 | 0.743 | 0.765 | 0.868 | 0.344 | 0.549 |
| round1 | 35 | 0.659 | 0.812 | 0.772 | 0.792 | 0.900 | 0.385 | 0.691 |
| round2 | 50 | 0.713 | 0.847 | 0.822 | 0.834 | 0.929 | 0.460 | 0.751 |

Nhận xét:
- Round0 đạt mAP50 = 0.587, gần như không thay đổi so với baseline (0.588).
- Round1 cải thiện mAP50 lên 0.659.
- Round2 tiếp tục cải thiện mAP50 lên 0.713, cao nhất trong các phase.
- Precision tăng từ 0.755 ở baseline lên 0.847 ở round2.
- Recall tăng từ 0.733 lên 0.822.
- F1 tăng từ 0.744 lên 0.834.
- Car đạt AP50 = 0.929 ở round2, là lớp có kết quả tốt nhất.
- Truck tăng từ 0.139 lên 0.460, tuy nhiên vẫn là lớp có AP50 thấp nhất.
- Pedestrian đạt AP50 = 0.751 ở round2, phục hồi đáng kể so với round0.


## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 47 / 6 / 3 / 14 / 12 | d19_012.jpg, d19_060.jpg, d19_097.jpg, d19_177.jpg, d19_237.jpg |
| round2 | 15/15 | 46 / 3 / 0 / 6 / 1 | d19_008.jpg, d19_051.jpg, d19_119.jpg, d19_193.jpg, d19_271.jpg |

Nhận xét:

- Round1 có 47 box được giữ nguyên, 6 box được chỉnh sửa, 3 box đổi lớp, 14 box được bổ sung và 12 box bị xóa.
- Round2 có 46 box được giữ nguyên, 3 box được chỉnh sửa, không có box đổi lớp, 6 box được bổ sung và 1 box bị xóa.
- Round1 cần nhiều chỉnh sửa và bổ sung hơn, cho thấy model ở giai đoạn đầu còn nhiều dự đoán chưa chính xác.
- Sang round2, số box cần chỉnh sửa, thêm và xóa giảm đáng kể, cho thấy chất lượng nhãn gợi ý đã có tiến triển.
- Cả hai vòng đều hoàn thành 15/15 ảnh được lựa chọn, tổng cộng 30 ảnh được kiểm tra.
- Các ảnh được chọn dựa trên độ bất định của model, ưu tiên những trường hợp model chưa chắc chắn về đối tượng dự đoán.

## 4. Phân tích

- **So sánh model sau train với baseline COCO:**
  - Round0 có mAP50 = 0.587.
  - Round1 tăng lên 0.659.
  - Round2 đạt 0.713, tăng 0.125 so với baseline (0.588).
  - AP50 car tăng từ 0.833 lên 0.929.
  - AP50 truck tăng từ 0.139 lên 0.460.
  - AP50 pedestrian giảm ở round0 nhưng phục hồi lên 0.751 ở round2.
  - Nhìn chung, qua hai vòng active learning, model cải thiện chất lượng phát hiện trên bộ test.

- **Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao?**
  - Truck có mức cải thiện AP50 tuyệt đối lớn nhất, tăng 0.321 so với baseline (0.139 lên 0.460).
  - Car có chất lượng phát hiện tốt nhất, đạt AP50 = 0.929 ở round2.
  - Truck vẫn là lớp yếu nhất vì AP50 chỉ đạt 0.460. Nguyên nhân có thể do số lượng mẫu ít, kích thước đối tượng, tình trạng che khuất hoặc sự đa dạng về hình dạng.
  - Pedestrian đạt AP50 = 0.751, thấp hơn baseline 0.794 nhưng đã cải thiện rõ rệt so với round0 và round1.

- **Lỗi theo ID ảnh:**
  - **Bỏ sót (FN):** Một số đối tượng xuất hiện nhỏ, bị che khuất hoặc nằm sát mép ảnh chưa được model phát hiện, đặc biệt ở lớp `truck` và `pedestrian`.
  - **Nhận nhầm (FP):** Model có thể tạo bounding box cho các vùng có hình dạng hoặc đặc điểm gần giống đối tượng cần nhận diện, dẫn đến dự đoán thừa.

- **Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0?**
  - Vòng 0 sử dụng 20 ảnh được lựa chọn ban đầu để xây dựng tập huấn luyện.
  - Round1 và round2 lựa chọn ảnh dựa trên độ bất định của model.
  - Model ưu tiên những ảnh có confidence gần 0.5, tức là những trường hợp model chưa chắc chắn khi phát hiện đối tượng.
  - Cách lựa chọn này giúp tập trung công sức gán nhãn vào những ảnh khó, có tiềm năng cải thiện chất lượng model.

## 5. Giới hạn

- **Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào?**
  - Bộ test có số lượng ảnh tương đối nhỏ và chỉ đến từ ba đoạn ghi nên chưa đại diện đầy đủ cho mọi điều kiện giao thông.
  - Kết quả AP50 và mAP50 có thể bị ảnh hưởng bởi đặc điểm riêng của các đoạn ghi, số lượng đối tượng và sự mất cân bằng giữa các lớp.
  - Vì vậy, kết quả chỉ phản ánh hiệu suất trên bộ test hiện tại, chưa thể khẳng định model tổng quát tốt trên các môi trường giao thông khác.

- **Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ?**
  - Tôi dừng ở round2 sau khi hoàn thành hai vòng active learning theo yêu cầu của bài lab.
  - Kết quả mAP50 tăng từ 0.588 ở baseline lên 0.713 ở round2, cho thấy việc bổ sung dữ liệu qua active learning mang lại hiệu quả tích cực.
  - Nếu có thêm hai giờ, tôi sẽ kiểm tra các ảnh có độ bất định cao, rà soát lỗi bỏ sót và nhận nhầm, đặc biệt ở lớp truck và pedestrian. Sau đó có thể thực hiện round3 nếu model còn chọn được ảnh phù hợp và đánh giá lại kết quả.