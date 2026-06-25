# Related Work — SNN-Flood Paper

> File này đồng bộ với `SNN-Flood_De-cuong-Paper.md` (cập nhật 25/06/2026).  
> Mỗi paper được xếp vào nhóm theo vai trò trong paper, không theo thứ tự bảng chữ cái.

---

## Nhóm A — Flood mapping từ SAR (bối cảnh ứng dụng & baseline)

| # | Paper (tác giả, tiêu đề, venue/năm) | Dataset | Phương pháp | Vai trò với SNN-Flood |
|---|--------------------------------------|---------|-------------|----------------------|
| A1 | Bonafilia et al. — *Sen1Floods11: A Georeferenced Dataset to Train and Test Deep Learning Flood Algorithms for Sentinel-1*, CVPR EarthVision **2020** | Sen1Floods11 | Dataset benchmark + Otsu weak label | **Nguồn dữ liệu chính** — trích dẫn khi mô tả dataset; định nghĩa split gốc |
| A2 | Rambour et al. — *Flood Segmentation on Sentinel-1 SAR Imagery with Semi-Supervised Learning*, NeurIPS ClimateCHANGE workshop **2021** | Sen1Floods11 | Semi-supervised CNN (EfficientNet-UNet) | **Baseline IoU/F1 trực tiếp** trên đúng bộ dữ liệu này; setup weak-supervised giống ta |
| A3 | Zhao et al. — *Residual Wave Vision U-Net for Flood Mapping using Dual-Polarization Sentinel-1 SAR*, IEEE TGRS **2024** | Sen1Floods11 + thêm | U-Net biến thể (wavelet + residual) | **Baseline SOTA accuracy** — mốc IoU cao nhất để đối chiếu |
| A4 | Jakubik et al. (NASA–IBM) — *Foundation Models for Generalist Geospatial AI (Prithvi)*, HuggingFace **2023** | Sen1Floods11 (trong số nhiều dataset) | Foundation model (93M params, ViT-based) | **Mốc accuracy trần** (IoU ~0.877); định vị đối lập: NASA dùng model nặng ↔ ta nhắm energy-efficient |

> **Điểm nối NASA:** Sen1Floods11 là benchmark do NASA/Cloud to Street bảo trợ. Prithvi của NASA–IBM đánh giá trên chính dataset này nhưng không đo năng lượng. Đây là luận cứ cho research gap: cộng đồng đang đi hướng mô hình ngày càng nặng (→ Prithvi), SNN-Flood đi hướng ngược lại — **energy-efficient** mà vẫn có thể triển khai thực tế.

---

## Nhóm B — SNN cho semantic segmentation (kiến trúc & đo energy)

| # | Paper (tác giả, tiêu đề, venue/năm) | Dataset | Phương pháp | Vai trò với SNN-Flood |
|---|--------------------------------------|---------|-------------|----------------------|
| B1 | Kim & Panda — *Beyond Classification: Directly Training Spiking Neural Networks for Semantic Segmentation*, arXiv **2022** (arXiv:2110.07742) | **PASCAL VOC2012, DDD17** (event-based) | Spiking encoder-decoder + surrogate gradient (BNTT), T=5 timestep | **Kiến trúc lõi** — bám sát để xây Spiking U-Net; cách train với BPTT qua time |
| B2 | Su et al. — *Energy-Efficient Spiking Segmenter for Frame and Event-Based Images*, IEEE TNNLS **2023** | Frame & event camera | SNN segmenter + đo Synaptic Operations (SOP) để tính energy | **Framework đo energy chuẩn** — copy công thức SynOps × E_AC; báo cáo ~2.75× tiết kiệm |
| B3 | (tác giả chưa ghi) — *Boundary-Aware Multi-scale Spiking Neural Network for Image Semantic Segmentation*, Springer **2025** | Cityscapes, ADE20K | Multi-scale SNN + boundary-aware loss | Tham khảo kiến trúc: multi-scale hợp với biên lũ phức tạp; có thể dùng boundary loss |

> **Ghi chú B1 (quan trọng):** Paper gốc dùng PASCAL VOC2012 và DDD17 — KHÔNG phải Cityscapes. Đừng nhầm khi viết Related Work.

---

## Nhóm C — SNN trên ảnh SAR (chứng minh khả thi + encode)

| # | Paper (tác giả, tiêu đề, venue/năm) | Dataset | Phương pháp | Vai trò với SNN-Flood |
|---|--------------------------------------|---------|-------------|----------------------|
| C1 | (tác giả) — *High-efficiency and Low-energy Ship Recognition based on SNN in SAR Images*, Remote Sensing **2022** | SAR ship detection | Rate coding: SAR intensity → spike firing rate; SNN classifier | **Bằng chứng SNN hoạt động tốt trên SAR** — trích dẫn ở 2.3; cơ sở encode SAR→spike |
| C2 | (tác giả) — *Spiking Neural Networks for SAR Interferometric Phase Unwrapping: Energy-Efficient Processing*, arXiv **2025** (arXiv:2506.20782) | InSAR | SNN cho xử lý SAR phase, phân tích energy | Khung lý luận energy-efficient trên SAR — trích dẫn ở motivation + energy claim |

---

## Research Gap (viết vào cuối Section 2)

```
Nhóm A: flood mapping SAR bằng CNN/Transformer/Foundation model
         → không ai đo năng lượng, không phù hợp triển khai edge

Nhóm B: SNN cho segmentation ảnh tự nhiên/event camera
         → chưa ai thử trên ảnh SAR hay bài toán flood

Nhóm C: SNN trên SAR nhưng chỉ cho classification/phase unwrapping
         → chưa có flood segmentation

→ KHOẢNG TRỐNG: chưa công trình nào kết hợp SNN + flood mapping + SAR
→ SNN-Flood lấp đúng gap này trên Sen1Floods11
```

---

## Paragraph mẫu cho Section 2 (Related Work)

### 2.1 — Flood mapping từ SAR

> Flood extent mapping từ ảnh SAR Sentinel-1 đã được nghiên cứu rộng rãi với các phương pháp deep learning. Bonafilia et al. [A1] giới thiệu Sen1Floods11, bộ dữ liệu benchmark gồm 446 chip hand-labeled và hơn 4.000 chip nhãn yếu (Otsu), trở thành chuẩn đánh giá cho cộng đồng. Trên bộ dữ liệu này, Rambour et al. [A2] đề xuất semi-supervised CNN đạt IoU __%F1 _%; Zhao et al. [A3] nâng mức SOTA với Residual Wave U-Net. Gần đây, mô hình nền (foundation model) Prithvi của NASA–IBM [A4] được đánh giá trên Sen1Floods11 đạt IoU ~0.877, tuy nhiên toàn bộ các hướng tiếp cận trên đều không xét đến chi phí năng lượng tính toán, khiến chúng khó triển khai trên thiết bị biên năng lượng thấp.

### 2.2 — SNN cho semantic segmentation

> Spiking Neural Networks (SNN) gần đây đã chứng minh khả năng áp dụng cho bài toán semantic segmentation. Kim và Panda [B1] đề xuất phương pháp train trực tiếp SNN bằng surrogate gradient, đạt kết quả cạnh tranh trên PASCAL VOC với số timestep nhỏ (T=5). Su et al. [B2] xây dựng khung đo năng lượng chuẩn dựa trên Synaptic Operations (SynOps), cho thấy SNN tiết kiệm ~2.75× so với ANN tương đương. Boundary-Aware Multi-scale SNN [B3] bổ sung nhận biết biên đối tượng — đặc tính hữu ích cho bài toán phân đoạn vùng ngập có biên phức tạp.

### 2.3 — SNN trên ảnh SAR

> Khả năng áp dụng SNN trên ảnh SAR đã được chứng minh trong một số nghiên cứu. [C1] encode cường độ SAR thành xung spike bằng rate coding và thực hiện nhận dạng tàu thuyền với hiệu quả năng lượng cao. [C2] áp dụng SNN cho bài toán giải cuộn pha InSAR, trình bày khung phân tích energy-efficient cho xử lý SAR. Tuy nhiên, **chưa có công trình nào** áp dụng SNN cho flood extent mapping — đặc biệt trên bộ dữ liệu chuẩn Sen1Floods11.

### 2.4 — Research gap (câu kết đoạn)

> Theo hiểu biết của chúng tôi (*to the best of our knowledge*), SNN-Flood là một trong những công trình đầu tiên đề xuất kiến trúc SNN cho phân đoạn lũ lụt từ ảnh SAR Sentinel-1, đồng thời so sánh hệ thống accuracy–energy so với các baseline CNN trên bộ dữ liệu Sen1Floods11.

---

## Bảng metrics cần thu thập từ paper baseline

> Điền số sau khi đọc paper gốc. Để trống nếu paper không báo cáo chỉ số đó.

| Model | Nguồn | Setup split | IoU (Water) | F1 | Precision | Recall | Ghi chú |
|-------|-------|-------------|-------------|-----|-----------|--------|---------|
| Otsu thresholding | A1 | — | ~__% | — | — | — | Baseline phi học |
| Semi-supervised CNN | A2 | Official Sen1Floods11 | __% | __% | — | — | EfficientNet-UNet |
| Residual Wave U-Net | A3 | Sen1Floods11 | __% | __% | — | — | SOTA hiện tại |
| Prithvi (NASA–IBM) | A4 | Sen1Floods11 | ~87.7% | — | — | — | Foundation model, 93M params |
| U-Net (ta tự chạy) | Baseline | Setup B | — | — | — | — | Điền sau khi chạy |
| **SNN-Flood (ours)** | This work | Setup B | — | — | — | — | Điền sau khi chạy |

> **⚠️ Lưu ý setup:** Paper [A2] và [A3] có thể dùng split khác ta. Khi báo cáo bảng so sánh phải ghi rõ setup train/test của mỗi dòng. Xem mục "Setup A vs B" trong `SNN-Flood_De-cuong-Paper.md`.

---

## Bảng so sánh đa mô hình accuracy vs energy (điền sau khi chạy)

> Dùng cho Section 5.X của paper. Năng lượng tính: E = SynOps × 0.9pJ (SNN) hoặc FLOPs × 4.6pJ (ANN) tại 45nm (Horowitz 2014).

| Model | Nhóm | IoU | F1 | Params (M) | FLOPs / SynOps | Energy (mJ/img) | × so U-Net |
|-------|------|-----|----|------------|----------------|-----------------|------------|
| Otsu threshold | Cổ điển | — | — | 0 | ~0 | ~0 | — |
| U-Net | CNN mạnh | — | — | — | FLOPs | — | 1× (ref) |
| DeepLabv3+ | CNN mạnh | — | — | — | FLOPs | — | — |
| MobileNet-UNet | CNN nhẹ | — | — | — | FLOPs | — | — |
| U-Net INT8 (quantized) | CNN nén | — | — | — | FLOPs×0.25 | — | — |
| ANN2SNN (conversion) | SNN | — | — | — | SynOps | — | — |
| SegFormer-B0 (SOTA) | Transformer | — | — | 3.7 | FLOPs | — | — |
| **SNN-Flood (ours)** | SNN direct | — | — | — | SynOps | — | **X×** |

---

## Ghi chú kỹ thuật: encode SAR → Spike

Dựa trên paper [C1] và pipeline normalize đã có trong `sen1floods11_dataset.py`:

```
Input SAR sau normalize: pixel ∈ [0, 1]  (VV, VH)
     ↓  rate coding
Spike train qua T timesteps:
     P(spike tại bước t) = giá trị pixel
     → neuron bắn trung bình r = giá trị pixel lần/timestep

Tham số cần thử:
  T ∈ {4, 8, 16}  — SAR ít noise hơn event camera nên T nhỏ (~4–8) thường đủ
  Encoding: rate coding (đơn giản) hoặc direct coding (giá trị thực → input lớp 1)
  Thử: direct coding trước (nhanh hơn, nhiều paper SNN segmentation dùng)
```

---

## Paper bổ sung nên đọc thêm (nếu cần làm dày)

| Paper | Lý do |
|-------|-------|
| *Spike2Former: Efficient Spiking Transformer for High-performance Image Segmentation* (arXiv 2412.14587, 2024) | SNN Transformer hybrid — nếu reviewer hỏi so sánh với SNN Transformer |
| *A Spiking Neural Network for Image Segmentation* (arXiv 2106.08921, 2021) | Một trong các paper SNN segmentation sớm nhất — thêm vào nếu cần lịch sử |
| *SpikingJelly: An Open-Source Machine Learning Infrastructure Platform for Spike-Based Intelligence* (Science Advances 2023) | Cite framework nếu dùng SpikingJelly |
| *snnTorch: Accelerating Neuromorphic AI with PyTorch* (Frontiers 2022) | Cite framework nếu dùng snnTorch |
