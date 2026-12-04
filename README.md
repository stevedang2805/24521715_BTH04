# DS201 · Bài thực hành 4 — Encoder-Decoder LSTM dịch Anh → Việt (PhoMT)

Sinh viên: Đặng Nguyên Thọ · MSSV: 24521715

| Bài | Mô hình (encoder 3 lớp LSTM + decoder 3 lớp LSTM, hidden 256) | Dev ROUGE-L | Test ROUGE-L |
|---|---|---|---|
| 1 | Không attention | 0.2337 | 0.2396 |
| 2 | Bahdanau attention (additive) | 0.2891 | 0.2971 |
| 3 | Luong attention (global, general, input-feeding) | 0.3220 | **0.3338** |

ROUGE-L (F1) tính trên âm tiết tiếng Việt; Adam lr=1e-3, tối đa 15 epoch, chọn checkpoint theo ROUGE-L dev. Toàn bộ code, kết quả và nhận xét nằm trong `Lab4_24521715.ipynb` (đã chạy trên Google Colab, GPU).

## Cách chạy

Mở notebook trên Colab (GPU) rồi chọn Run all. Notebook tự tải 3 tệp `small-{train,dev,test}.json` của PhoMT từ Google Drive của đề vào `data/` và kiểm tra SHA-256. Dữ liệu và checkpoint không được đưa lên repo.
