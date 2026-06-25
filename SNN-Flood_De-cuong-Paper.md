# SNN-Flood: A Spiking Neural Network Approach to Energy-Efficient Flood Extent Mapping from SAR Imagery
### Đề cương paper hội nghị — phiên bản xin ý kiến thầy

| | |
|--|--|
| **Tác giả** | TranNhatPhi (phivt1234@gmail.com) |
| **Ngày** | 25/06/2026 |
| **Trạng thái** | Draft — chưa nộp, đang xin ý kiến thầy hướng dẫn |

---

## 0. Thông tin định hướng

| Mục | Nội dung |
|-----|----------|
| **Loại paper** | Conference paper (6–8 trang) |
| **Hội nghị nhắm tới** | ⚠️ Xem mục 0.1 bên dưới — IGARSS 2026 đã đóng deadline |
| **Dataset** | Sen1Floods11 (Bonafilia et al., 2020) — Sentinel-1 SAR, VV+VH |
| **Bài toán** | Binary semantic segmentation: water (1) / non-water (0) |
| **Đóng góp lõi** | Theo hiểu biết của chúng tôi (to the best of our knowledge), một trong những công trình đầu tiên áp dụng SNN cho flood extent mapping trên SAR, tiết kiệm năng lượng mà giữ độ chính xác cạnh tranh |

---

## 0.1 Deadline hội nghị thực tế (cập nhật tháng 6/2026)

> ⚠️ **IGARSS 2026 đã đóng** (abstract deadline ~Jan 2026, hội nghị tháng 7/2026). Không kịp nộp.

| Hội nghị | Lĩnh vực | Deadline ước tính | Hội nghị |
|----------|----------|-------------------|----------|
| **IGARSS 2027** ★ Ưu tiên 1 | Remote sensing + flood | ~Jan 2027 | Jul/Aug 2027 |
| **AAAI 2027** | AI tổng quát | ~Aug 2026 ← **SẮP TỚI** | Feb 2027 |
| **IJCNN 2027** | Neural networks + SNN | ~Jan–Feb 2027 | Jun 2027 |
| **EarthVision @ CVPR 2027** | Remote sensing + DL | ~Mar 2027 | Jun 2027 |
| **ICONS 2027** | Neuromorphic | ~Apr 2027 | Jul 2027 |
| IEEE TGRS / Remote Sensing (MDPI) | Journal (rolling) | Bất kỳ lúc nào | 3–6 tháng review |

**Đề xuất:** Nhắm **IGARSS 2027** (phù hợp nhất chủ đề) + chuẩn bị song song bản journal cho **IEEE TGRS**. Hỏi thầy về deadline AAAI 2027 nếu muốn nộp sớm (deadline ~tháng 8/2026 — còn ~2 tháng).

> 🔴 **Hỏi thầy:** Thầy nhắm hội nghị nào? Deadline IGARSS 2027 cần xác nhận chính xác trên trang web IEEE IGARSS.

---

## 1. Câu "claim" trung tâm (one-sentence pitch)

> *"Chúng tôi đề xuất SNN-Flood — theo hiểu biết của chúng tôi, một trong những mô hình nơ-ron xung (spiking) đầu tiên cho lập bản đồ ngập lụt từ ảnh SAR Sentinel-1 — đạt IoU xấp xỉ U-Net (chênh < Y%) trong khi giảm khoảng X lần chi phí năng lượng tính toán (đo bằng SynOps), mở đường cho triển khai trên thiết bị biên/neuromorphic cho cảnh báo lũ thời gian thực."*

> ⚠️ X và Y là số bạn điền sau khi chạy thí nghiệm. Đừng hứa con số trước.

---

## 2. Ba đóng góp chính (Contributions) — viết ở cuối Introduction

1. **Đóng góp ứng dụng:** Theo hiểu biết của chúng tôi (to the best of our knowledge), lần đầu đưa SNN vào bài toán flood extent mapping trên SAR (Sen1Floods11), một lĩnh vực tới nay chỉ dùng CNN/Transformer.
2. **Đóng góp kỹ thuật:** Đề xuất kiến trúc *Spiking U-Net* + sơ đồ mã hóa SAR→spike phù hợp với đặc thù ảnh dB 2 kênh (VV/VH), train trực tiếp bằng surrogate gradient.
3. **Đóng góp định lượng:** Phân tích đánh đổi accuracy–energy có hệ thống (SynOps, số spike, ước lượng năng lượng) so với baseline ANN, chứng minh hiệu quả năng lượng.

---

## 3. Cấu trúc paper (section-by-section)

### Abstract (~200 từ)
Vấn đề (lũ lụt cần lập bản đồ nhanh, SAR xuyên mây/đêm) → khoảng trống (mô hình DL hiện tại ngốn năng lượng, khó triển khai biên) → giải pháp (SNN-Flood) → kết quả chính (1 con số accuracy + 1 con số energy) → ý nghĩa.

### 1. Introduction
- Bối cảnh: lũ lụt & nhu cầu bản đồ ngập nhanh; vì sao SAR (xuyên mây, ngày/đêm) tốt hơn quang học.
- Vấn đề: mô hình DL truyền thống tốn năng lượng → khó chạy trên vệ tinh/UAV/edge.
- Giải pháp đề xuất + 3 contributions (mục 2 ở trên).

### 2. Related Work
- 2.1 Flood mapping từ SAR bằng deep learning (U-Net, nested U-Net, semi-supervised).
- 2.2 Spiking Neural Networks cho computer vision & semantic segmentation.
- 2.3 SNN cho ảnh remote sensing / SAR.
- → Kết đoạn: chỉ ra **khoảng trống** = chưa ai ghép SNN + flood SAR.

### 3. Dataset & Preprocessing
- Mô tả Sen1Floods11: 446 hand-label (test), ~4.384 Otsu weak-label (train/val), 11 vùng địa lý, chip 512×512, 2 kênh dB.
- Tiền xử lý: mask NaN → label=-1, clip dB [-50,0], normalize [0,1].
- **⚠️ Cần chốt với thầy — 2 setup có thể chọn:**
  - **Setup A (weak-supervised):** Train ~3.937 chip Otsu weak → test toàn bộ 446 chip hand-label. *Ưu:* nhiều data train. *Nhược:* số IoU khác paper hiện tại → khó so sánh.
  - **Setup B (official split):** Dùng file CSV split gốc của Sen1Floods11, chia 446 hand-label thành train/val/test (~252/89/89). *Ưu:* so sánh được với [Flood Seg. Semi-Supervised 2021] và các baseline khác. *Nhược:* ít hand-label train hơn.
  - **Khuyến nghị:** Setup B cho kết quả chính, Setup A làm ablation "weak-supervised scenario".

### 4. Method (phần lõi)
- 4.1 Tổng quan kiến trúc SNN-Flood (Spiking U-Net: encoder–decoder, skip connection).
- 4.2 Spiking neuron model (LIF — Leaky Integrate-and-Fire), tham số ngưỡng/leak.
- 4.3 Mã hóa input SAR→spike (direct/rate coding qua T timesteps).
- 4.4 Giải mã output (membrane potential ở lớp cuối → logit → mask).
- 4.5 Loss: CrossEntropy(ignore_index=-1) + Dice, chống mất cân bằng lớp.
- 4.6 Huấn luyện: surrogate gradient (BPTT), optimizer, lịch học.

### 5. Experiments
- 5.1 Setup: phần cứng, framework (snnTorch/SpikingJelly), siêu tham số, T.
- 5.2 Metrics: **Accuracy** (IoU, F1, Precision, Recall) + **Energy** (SynOps, spike rate, năng lượng ước lượng).
- 5.3 Baselines: U-Net (ANN) cùng cấu hình; nếu được thêm 1 SOTA gần đây.
- 5.4 Kết quả chính: bảng accuracy vs energy (điểm nhấn của paper).
- 5.5 **So sánh chuyên sâu SNN vs CNN** (xem mục 5.X bên dưới) — head-to-head nhiều kiến trúc CNN.
- 5.6 Ablation: số timestep T, kiểu encoding, loss, ngưỡng neuron.
- 5.7 Qualitative: hình SAR → mask dự đoán → ground truth (vài vùng khác nhau).

#### 5.X So sánh đa mô hình (bước bổ sung)
Mục tiêu: chứng minh SNN-Flood đạt cân bằng accuracy–energy tốt nhất **so với mọi nhóm đối thủ**, đặc biệt chặn lập luận "CNN nhẹ/nén cũng tiết kiệm năng lượng".

**5 nhóm đối chứng (xếp theo phổ accuracy–energy):**

1. **Sàn cổ điển — Otsu thresholding:** gần như 0 năng lượng, không học. Cho thấy DL đáng giá và đặt mốc accuracy thấp nhất.
2. **CNN mạnh — U-Net, DeepLabv3+:** accuracy cao, năng lượng cao. Baseline accuracy chính.
3. **CNN tiết kiệm — MobileNet-UNet / EfficientNet-UNet + bản INT8 (quantized/pruned):** *đối thủ năng lượng thật sự* — cùng "vũ khí" tiết kiệm như SNN. Bắt buộc có để claim đứng vững.
4. **SNN khác — ANN2SNN conversion:** so sánh nội bộ họ SNN, chứng minh direct-training (surrogate gradient) của ta tốt hơn.
5. **(Nên có) Transformer SOTA — SegFormer / Swin-UNet:** mốc accuracy trần để biết ta cách SOTA bao xa.

**So trên 3 trục:** (a) Accuracy — IoU/F1; (b) Chi phí tính toán — FLOPs vs SynOps; (c) Kích thước — số tham số, dung lượng model.

**Năng lượng quy đổi:** FLOPs×E_MAC (ANN) vs SynOps×E_AC (SNN), dùng hệ số chuẩn (vd 4.6 pJ/MAC, 0.9 pJ/AC ở 45nm) để ra bảng "× lần tiết kiệm".

**Biểu đồ điểm nhấn:** scatter Accuracy (trục Y) vs Energy (trục X, log) — mỗi model 1 điểm; SNN-Flood nằm ở góc "accuracy cao – energy thấp" (Pareto-optimal) → hình ảnh thuyết phục reviewer. *(Xem sơ đồ minh họa kèm theo.)*

### 6. Discussion
- Vì sao SNN giảm năng lượng (sparse spike); hạn chế (nhãn Otsu weak, accuracy gap); triển vọng neuromorphic (Loihi).

### 7. Conclusion
- Tóm tắt đóng góp + 1–2 hướng tương lai (multi-temporal SAR, train trên neuromorphic chip).

### References
- Tối thiểu 20–30 trích dẫn. Bắt đầu từ 7 paper đã tìm.

---

## 4. Bảng Related Work (điền dần)

**Nhóm A — Flood mapping từ SAR (baseline & bối cảnh ứng dụng)**

| # | Paper | Năm | Vai trò với ta | Link |
|---|-------|-----|----------------|------|
| A1 | Bonafilia et al. — *Sen1Floods11: A Georeferenced Dataset to Train and Test DL Flood Algorithms for Sentinel-1* | 2020 | Nguồn dữ liệu + định nghĩa benchmark/split | [github](https://github.com/cloudtostreet/Sen1Floods11) |
| A2 | *Flood Segmentation on Sentinel-1 SAR Imagery with Semi-Supervised Learning* | 2021 | Baseline IoU trên đúng Sen1Floods11; pipeline weak/semi-supervised | [arXiv:2107.08369](https://arxiv.org/abs/2107.08369) |
| A3 | *Residual Wave Vision U-Net for Flood Mapping using Dual-Polarization Sentinel-1 SAR* | 2024 | Baseline accuracy SOTA (U-Net cải tiến) để đối chiếu | [ScienceDirect](https://www.sciencedirect.com/science/article/pii/S1569843224000165) |
| A4 | NASA–IBM — *Prithvi Geospatial Foundation Model* (đánh giá trên Sen1Floods11) | 2023 | Mốc accuracy trần của foundation model (IoU ~0.877) — và là điểm nối tới NASA | [HuggingFace/NASA-IMPACT](https://huggingface.co/ibm-nasa-geospatial) |

**Nhóm B — SNN cho semantic segmentation (kiến trúc & cách đo energy)**

| # | Paper | Năm | Vai trò với ta | Link |
|---|-------|-----|----------------|------|
| B1 | Kim et al. — *Beyond Classification: Directly Training SNNs for Semantic Segmentation* | 2022 | **Kiến trúc lõi** — Spiking U-Net + train surrogate gradient (BNTT), ít timestep | [arXiv:2110.07742](https://arxiv.org/abs/2110.07742) |
| B2 | *Energy-Efficient Spiking Segmenter for Frame and Event-Based Images* | 2023 | **Cách đo SynOps/energy chuẩn**; số tham chiếu (Spiking-DeepLab ~2.75×) | [PMC10452323](https://pmc.ncbi.nlm.nih.gov/articles/PMC10452323/) |
| B3 | *Boundary-Aware Multi-scale SNN for Image Semantic Segmentation* | 2025 | Cải tiến kiến trúc: đa tỷ lệ + nhận biết biên (hợp mask lũ phức tạp) | [Springer](https://link.springer.com/chapter/10.1007/978-981-95-6426-2_35) |

**Nhóm C — SNN trên ảnh SAR (chứng minh khả thi + lý luận energy)**

| # | Paper | Năm | Vai trò với ta | Link |
|---|-------|-----|----------------|------|
| C1 | *High-efficiency and Low-energy Ship Recognition based on SNN in SAR Images* | 2022 | Bằng chứng SNN chạy trực tiếp trên SAR; cách encode SAR→spike | [PMC9478937](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9478937/) |
| C2 | *SNNs for SAR Interferometric Phase Unwrapping: A Framework for Energy-Efficient Processing* | 2025 | Khung lý luận energy-efficient cho SAR — sát tiêu đề bài | [arXiv:2506.20782](https://arxiv.org/abs/2506.20782) |

> **Ý nối về NASA:** Sen1Floods11 vốn là **benchmark do NASA bảo trợ** (qua NASA Goddard / Cloud to Street), và gần đây NASA cùng IBM dùng chính bộ này để đánh giá foundation model Prithvi. Điều này cho thấy flood mapping từ SAR là bài toán NASA quan tâm và đầu tư mạnh — *nhưng toàn bộ hướng tiếp cận của NASA đều nặng tính toán (foundation model tỷ tham số), trái ngược hoàn toàn với mục tiêu năng lượng-thấp của SNN-Flood.* Đây là điểm nối giúp định vị đóng góp: bổ sung một nhánh **energy-efficient** cho một bài toán mà cộng đồng (kể cả NASA) đang giải bằng mô hình ngày càng "nặng".
>
> **Khoảng trống (research gap):** Nhóm A dùng CNN/Transformer/foundation model nhưng chưa ai xét năng lượng; Nhóm B+C cho thấy SNN làm được segmentation và chạy trên SAR, nhưng **chưa ai ghép SNN vào flood mapping**. → Đây chính là chỗ đứng của SNN-Flood.
>
> *(Có thể bổ sung thêm: Spike2Former (2024, arXiv:2412.14587) và "A Spiking Neural Network for Image Segmentation" (2021, arXiv:2106.08921) nếu cần làm dày phần SNN segmentation.)*

---

## 5. Kế hoạch thí nghiệm tối thiểu để paper được nhận

**Bắt buộc có:**
- [ ] SNN-Flood train xong, báo IoU/F1 trên test 446 chip.
- [ ] U-Net baseline cùng điều kiện.
- [ ] **So sánh đa mô hình** (Otsu + CNN mạnh + CNN tiết kiệm/INT8 + ANN2SNN) trên accuracy/FLOPs/params/energy.
- [ ] Bảng so sánh **accuracy vs energy (SynOps)** + biểu đồ scatter accuracy–energy.
- [ ] ≥ 1 ablation (số timestep T).
- [ ] ≥ 3 hình qualitative.

**Nên có (tăng cơ hội nhận):**
- [ ] Thêm baseline Transformer SOTA (SegFormer/Swin-UNet).
- [ ] Ablation encoding & loss.
- [ ] Release code công khai.

**Bảng head-to-head đa mô hình (điền sau khi chạy):**

| Model | Nhóm | IoU | F1 | Params (M) | FLOPs/SynOps | Energy (mJ) | × tiết kiệm |
|-------|------|-----|----|-----------|--------------|-------------|-------------|
| Otsu threshold | Cổ điển | — | — | 0 | ~0 | ~0 | — |
| U-Net | CNN mạnh | — | — | — | FLOPs | — | 1× (ref) |
| DeepLabv3+ | CNN mạnh | — | — | — | FLOPs | — | — |
| MobileNet-UNet | CNN nhẹ | — | — | — | FLOPs | — | — |
| U-Net INT8 (quantized) | CNN nén | — | — | — | FLOPs | — | — |
| ANN2SNN (conversion) | SNN | — | — | — | SynOps | — | — |
| SegFormer (SOTA, nên có) | Transformer | — | — | — | FLOPs | — | — |
| **SNN-Flood (ours)** | SNN | — | — | — | SynOps | — | **X×** |

---

## 6. Lộ trình thời gian (~2–3 tháng)

| Tuần | Việc |
|------|------|
| 1 | Chốt hội nghị + deadline; viết claim & contributions |
| 2 | Pipeline data + official split; dựng U-Net baseline |
| 3–5 | Xây & train Spiking U-Net; debug surrogate gradient |
| 6 | Module đo energy (SynOps); chạy baseline đối chiếu |
| 7 | Ablation + qualitative + hoàn thiện bảng kết quả |
| 8–9 | Viết bản nháp đầy đủ |
| 10 | Sửa tiếng Anh, format template, chuẩn bị code release, nộp |

---

## 7. Rủi ro & cách giảm

| Rủi ro | Giảm thiểu |
|--------|-----------|
| SNN accuracy thua xa U-Net | Tăng T, dùng hybrid ANN-SNN, hoặc ANN2SNN conversion |
| Nhãn Otsu weak làm trần thấp | Báo cáo rõ; thử fine-tune trên hand-label (k-fold) |
| Energy claim bị reviewer nghi ngờ | Dùng công thức SynOps chuẩn, trích paper neuromorphic, nêu giả định rõ |
| Mất cân bằng lớp (ít pixel nước) | Dice/weighted loss, báo cáo cả Recall lớp nước |

---

*Tài liệu làm việc — cập nhật khi có kết quả thực nghiệm.*
