# Định hướng nghiên cứu — SNN-Flood

| | |
|--|--|
| **Tác giả** | TranNhatPhi |
| **Cập nhật** | 25/06/2026 |
| **Trạng thái** | Giai đoạn 1 — Data & Baseline |

---

## 1. Mục tiêu lõi (một câu)

> Chứng minh rằng SNN có thể phân đoạn lũ lụt từ ảnh Sentinel-1 SAR với **accuracy cạnh tranh** so với U-Net trong khi **tiết kiệm năng lượng tính toán đáng kể** — mở đường cho triển khai trên thiết bị biên/neuromorphic.

---

## 2. Bản đồ file trong project

```
c:\dataset\
├── sen1floods11_dataset.py      ← Pipeline data (đã xong, đã fix NaN + class imbalance)
├── README.md                    ← Mô tả dataset (đã xong)
├── related_work.md              ← Bảng paper + paragraph mẫu (file này)
├── SNN-Flood_De-cuong-Paper.md  ← Đề cương đầy đủ gửi thầy
├── dinh_huong.md                ← Tổng quan định hướng, quyết định, việc cần làm (file này)
│
├── S1Hand/                      ← Test set: 445 chip (1 chip all-NaN đã lọc)
├── LabelHand/                   ← Test labels (hand-labeled)
├── S1Weak/                      ← Train/val: 4374 chip (10 chip all-NaN đã lọc)
└── S1OtsuLabelWeak/             ← Train/val labels (Otsu tự động)
```

---

## 3. Kiến trúc đề xuất — Spiking U-Net

```
Input SAR (B, 2, 512, 512)  →  Repeat T lần  →  (B, T, 2, 512, 512)
         ↓
┌─────────────────────────────────────────────────────┐
│               Spiking U-Net                          │
│  Encoder:  Conv-BN-LIF  ×4  (downsampling)          │
│  Bottleneck: Conv-BN-LIF                             │
│  Decoder:  ConvTranspose-BN-LIF ×4 + skip conn.     │
│  Output head: membrane potential → logit (2 class)  │
└─────────────────────────────────────────────────────┘
         ↓
  Logit (B, 2, 512, 512)  →  CrossEntropy + Dice Loss
  ignore_index = -1  (NaN pixels + official no-data)
```

**LIF neuron:**
```
V[t] = τ × V[t-1] + I[t]        # integrate
S[t] = 1  if V[t] ≥ V_th        # fire
V[t] = V_reset  if fired         # reset
surrogate gradient: arctan  hoặc  sigmoid derivative
```

**Encoding input:**
- Thử **direct coding** trước (giá trị thực → input lớp đầu, nhân với T)
- Nếu không tốt: chuyển sang **rate coding** (Bernoulli sampling mỗi timestep)

---

## 4. Quyết định đã chốt ✅

| Quyết định | Giá trị | Lý do |
|-----------|---------|-------|
| Dataset | Sen1Floods11 | Benchmark chuẩn, có paper baseline để so |
| SAR normalize | clip [-50,0] dB → [0,1] | Phù hợp backscatter flood signal |
| NaN handling | nan → -50dB, label[nan]=-1 | Không đưa giá trị giả vào loss |
| Class imbalance | Dice + CrossEntropy(ignore_index=-1) | Flood pixel ~10-17%, cần Dice |
| Đo energy | SynOps × 0.9pJ (SNN), FLOPs × 4.6pJ (ANN), 45nm | Chuẩn Horowitz 2014, trích [B2] |
| Claim language | "to the best of our knowledge, một trong những..." | Tránh bị phản bác bởi paper sót |

---

## 5. Quyết định còn mở ⚠️ — cần hỏi thầy

| # | Quyết định | Option A | Option B | Ảnh hưởng |
|---|-----------|----------|----------|-----------|
| 1 | **Hội nghị nhắm tới** | IGARSS 2027 (~Jan 2027) | AAAI 2027 (~Aug 2026, còn ~2 tháng) | Ảnh hưởng deadline và format paper |
| 2 | **Train/test split** | Setup A: weak train → 446 hand test | Setup B: official CSV split Sen1Floods11 | Ảnh hưởng khả năng so sánh với prior work |
| 3 | **SNN framework** | snnTorch (PyTorch native, dễ debug) | SpikingJelly (nhanh hơn, nhiều model sẵn) | Ảnh hưởng tốc độ train và baseline SNN |
| 4 | **Số timestep T** | T=4 (nhanh, ít tốn bộ nhớ) | T=8–16 (accuracy tốt hơn, chậm hơn) | Ablation — cần chạy thử |
| 5 | **ANN2SNN baseline** | Có (cần thêm ~1 tuần implement) | Không (tiết kiệm thời gian) | Làm dày paper nhưng tốn công |

---

## 6. Việc cần làm theo thứ tự ưu tiên

### Tuần 1 (Ngay bây giờ)
- [ ] **Hỏi thầy:** hội nghị nhắm tới + setup train/test split (2 quyết định quan trọng nhất)
- [ ] Cài snnTorch hoặc SpikingJelly, chạy thử forward pass 1 batch
- [ ] Dựng U-Net baseline (ANN) — đây là reference energy và accuracy

### Tuần 2
- [ ] Xây Spiking U-Net từ kiến trúc [B1] — encoder LIF + decoder LIF + skip
- [ ] Implement module đo SynOps (hook vào mỗi lớp SNN, đếm spike × fanout)
- [ ] Verify pipeline: data → SNN → loss có gradient không?

### Tuần 3–4
- [ ] Train SNN-Flood, theo dõi IoU + spike rate qua epoch
- [ ] So sánh đầu tiên: SNN-Flood vs U-Net (accuracy + energy)
- [ ] Ablation T: chạy T={4,8,16}, báo cáo IoU vs energy

### Tuần 5–6
- [ ] Thêm baselines: MobileNet-UNet, U-Net INT8
- [ ] Qualitative: chọn 3 vùng đại diện (Bolivia lũ nhiều, USA ít lũ, Mekong)
- [ ] Biểu đồ scatter accuracy–energy

### Tuần 7–8
- [ ] Viết bản nháp paper (tiếng Anh)
- [ ] Format theo template hội nghị đã chọn

---

## 7. Câu hỏi cụ thể để hỏi thầy (copy-paste được)

```
Thầy ơi,

Em đang chuẩn bị đề cương cho paper SNN + flood mapping trên Sen1Floods11.
Có 2 điểm em cần xin ý kiến thầy trước khi bắt đầu implement:

1. HƯỚNG HỘI NGHỊ:
   - IGARSS 2026 đã đóng deadline (hội nghị tháng 7/2026).
   - Em đang cân nhắc giữa:
     (a) IGARSS 2027 — phù hợp chủ đề nhất, deadline ~Jan 2027
     (b) AAAI 2027 — deadline ~Aug 2026 (còn ~2 tháng), nếu muốn nộp sớm
   - Thầy nhắm hội nghị nào ạ?

2. CÁCH CHIA TRAIN/TEST:
   - Setup A (weak-supervised): train trên ~3.937 chip nhãn Otsu yếu,
     test trên toàn bộ 446 chip nhãn thủ công.
     → Nhiều data train hơn, nhưng khó so sánh với prior work.
   - Setup B (official split): dùng file CSV split gốc Sen1Floods11,
     chia 446 chip nhãn thủ công thành train/val/test (~252/89/89).
     → So sánh được với các paper khác trên cùng test split.
   - Em nghiêng về Setup B cho kết quả chính + Setup A làm ablation.
     Thầy xem có hợp lý không ạ?

Em gửi kèm đề cương đầy đủ để thầy review.
```

---

## 8. Rủi ro và phương án dự phòng

| Rủi ro | Xác suất | Phương án |
|--------|----------|-----------|
| SNN accuracy thua U-Net >10% IoU | Trung bình | Tăng T; thử ANN2SNN conversion; hoặc hybrid ANN-SNN (encoder ANN, decoder SNN) |
| Train quá chậm với T=8 trên 512×512 | Cao | Giảm xuống T=4; train trên patch 256×256; dùng SpikingJelly (nhanh hơn) |
| Nhãn Otsu weak nhiễu làm model học kém | Thấp–trung bình | Setup B (chỉ dùng hand-label train); hoặc lọc chip Otsu có confidence cao |
| Reviewer không tin energy claim | Trung bình | Trích công thức Horowitz [B2] + giả định rõ "simulated on 45nm CMOS" |
| Deadline IGARSS 2027 sớm hơn dự kiến | Thấp | Theo dõi trang IEEE IGARSS từ tháng 9/2026 |

---

## 9. Tài nguyên kỹ thuật

| Tài nguyên | Link | Dùng cho |
|-----------|------|---------|
| snnTorch docs | https://snntorch.readthedocs.io | Framework SNN (PyTorch native) |
| SpikingJelly docs | https://spikingjelly.readthedocs.io | Framework SNN (nhanh hơn) |
| Paper B1 code | https://github.com/khencode/SNN_seg | Tham khảo implement Spiking U-Net |
| Sen1Floods11 split CSV | Trong repo gốc Cloud to Street | Setup B official split |
| Horowitz energy constants | "Computing's Energy Problem" (ISSCC 2014) | 4.6 pJ/MAC, 0.9 pJ/AC tại 45nm |

---

*Cập nhật file này sau mỗi quyết định quan trọng hoặc sau khi gặp thầy.*
