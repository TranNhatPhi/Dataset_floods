# Related Work — SNN Flood Mapping trên Sen1Floods11

## Bảng tổng hợp

| # | Paper | Venue/Năm | Phương pháp chính | Liên quan đến đề tài | Dùng để |
|---|-------|-----------|-------------------|----------------------|---------|
| 1 | *Beyond Classification: Directly Training Spiking Neural Networks for Semantic Segmentation* | arXiv 2022 | Surrogate gradient + SNN encoder-decoder cho segmentation | **Nền tảng kiến trúc SNN segmentation** | Bám sát để xây model, trích dẫn cách train SNN |
| 2 | *Energy-Efficient Spiking Segmenter for Frame and Event-Based Images* (Spiking CGNet) | IEEE 2023 | SNN segmenter nhẹ, đo synaptic operations (SOP) để tính energy | Cách đo energy tiêu chuẩn trong SNN | Copy framework đo energy (SOP × E_syn) |
| 3 | *Boundary-Aware Multi-scale Spiking Neural Network for Image Semantic Segmentation* | Springer 2025 | Multi-scale SNN + boundary-aware loss | Biên lũ phức tạp, multi-scale phù hợp SAR | Tham khảo kiến trúc multi-scale + loss |
| 4 | *High-efficiency and low-energy ship recognition based on spiking neural network in SAR images* | Remote Sensing 2023 | SNN trực tiếp trên ảnh SAR, encode cường độ → spike | **SNN trên SAR** — chứng minh feasibility | Chứng minh SNN hoạt động tốt trên SAR |
| 5 | *Spiking Neural Networks for SAR Interferometric Phase Unwrapping: Energy-Efficient Processing* | 2025 | SNN cho SAR InSAR, phân tích energy-efficient | Khung lý luận energy-efficient trên SAR | Trích dẫn ở phần motivation + energy claim |
| 6 | *Flood Segmentation on Sentinel-1 SAR Imagery with Semi-Supervised Learning* | NeurIPS workshop 2021 | Semi-supervised CNN trên **Sen1Floods11** | **Baseline trực tiếp cùng dataset** | Lấy số IoU/F1 để so sánh |
| 7 | *Residual Wave Vision U-Net for flood mapping using dual-pol Sentinel-1 SAR* | IEEE TGRS 2024 | U-Net biến thể SOTA trên Sen1Floods11 | **Baseline SOTA cùng dataset** | Đối chiếu accuracy, đây là bar cần vượt |

---

## Research Gap (đóng góp mới của bạn)

```
Chưa có công trình nào:
  (1) áp dụng SNN cho bài toán flood mapping trên ảnh SAR
  (2) benchmark SNN vs CNN trên Sen1Floods11 về cả accuracy lẫn energy
  
→ Đề tài lấp đúng gap: SNN + SAR + flood + energy efficiency
```

---

## Công thức citation cho phần Introduction / Related Work

### Paragraph 1 — Flood mapping bằng deep learning (CNN)
> Các phương pháp deep learning hiện tại cho flood mapping trên Sen1Floods11 
> chủ yếu dựa trên CNN [6] và các biến thể U-Net [7], đạt IoU ~XX% nhưng 
> đòi hỏi tài nguyên tính toán cao, không phù hợp triển khai trên thiết bị 
> edge năng lượng thấp.

### Paragraph 2 — SNN cho computer vision
> SNN gần đây đã được áp dụng thành công cho bài toán semantic segmentation 
> ảnh tự nhiên [1][3] và nhận dạng đối tượng trong ảnh SAR [4][5], 
> cho thấy khả năng tiết kiệm năng lượng đáng kể (3–10× so với ANN) 
> trong khi duy trì độ chính xác cạnh tranh [2].

### Paragraph 3 — Research gap
> Tuy nhiên, chưa có nghiên cứu nào kết hợp SNN với flood mapping 
> trên ảnh SAR, đặc biệt trên bộ dữ liệu chuẩn Sen1Floods11. 
> Bài báo này là công trình đầu tiên đề xuất kiến trúc SNN cho 
> phân đoạn lũ lụt từ ảnh Sentinel-1, đồng thời so sánh trực tiếp 
> với các baseline CNN [6][7] về cả độ chính xác lẫn hiệu quả năng lượng.

---

## Metrics cần lấy từ paper baseline để điền vào bảng so sánh

| Model | Paper | IoU (Water) | F1 | Energy |
|-------|-------|-------------|-----|--------|
| Semi-supervised CNN | [6] | ~??% | ~??% | không đo |
| Wave U-Net | [7] | ~??% | ~??% | không đo |
| **SNN của bạn** | **This work** | **?%** | **?%** | **XX GJ/image** |

> Điền số từ paper [6][7] vào cột IoU/F1 sau khi đọc paper gốc.

---

## Ghi chú encode SAR → Spike (từ paper [4])

Paper [4] encode ảnh SAR bằng **rate coding**: pixel intensity → firing rate.
- Giá trị sau normalize [0,1] → neuron bắn với xác suất = giá trị đó
- Timestep T = 4–8 thường đủ cho SAR (ít noise hơn event camera)
- Phù hợp với pipeline normalize đã có trong `sen1floods11_dataset.py`
