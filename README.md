# 🎙️ SER_TER_PROJECT — Speech & Text Emotion Recognition

## 🧠 Giới thiệu
**SER_TER_PROJECT** là dự án nhận dạng cảm xúc từ **giọng nói (Speech)** và **văn bản (Text)** bằng cách áp dụng các kỹ thuật **học sâu (Deep Learning)**.  
Dự án hướng đến mục tiêu xây dựng hệ thống có khả năng **phân loại cảm xúc con người** dựa trên:
- 🎵 Âm thanh: sử dụng dataset **RAVDESS**
- 💬 Văn bản tiếng Việt: sử dụng dataset **UIT-VSFC**

Dự án bao gồm toàn bộ quy trình: **thu thập dữ liệu → tiền xử lý → huấn luyện mô hình → triển khai ứng dụng real-time**.

---
## 📁 Cấu trúc thư mục
```bash
SER_TER_PROJECT/
├── data/
│   ├── raw/
│   │   ├── ravdess/              # Chứa dataset âm thanh RAVDESS giải nén
│   │   └── uit_vsfc/             # Chứa dataset văn bản tiếng Việt
│   └── processed/
│       ├── ser_features.pkl      # File lưu các đặc trưng âm thanh đã xử lý
│       └── ter_data.csv          # File lưu dữ liệu văn bản đã xử lý
│
├── models/
│   ├── ser_model/                # Thư mục lưu mô hình nhận dạng cảm xúc âm thanh
│   │   └── cnn_lstm_model.h5
│   └── ter_model/                # Thư mục lưu mô hình nhận dạng cảm xúc văn bản
│       └── phobert_finetuned/
│
├── notebooks/
│   ├── 1_Data_Exploration.ipynb
│   ├── 2_SER_Model_Training.ipynb
│   └── 3_TER_Model_Training.ipynb
│
├── src/
│   ├── __init__.py
│   ├── data_preprocessing.py     # Các hàm tiền xử lý dữ liệu
│   ├── model_builder.py          # Các hàm xây dựng kiến trúc mô hình
│   ├── training.py               # Script để chạy quá trình training
│   └── real_time_app.py          # File chính để chạy ứng dụng real-time
│
├── venv/                         # Thư mục môi trường ảo (tự động tạo)
│
├── .gitignore                    # Chứa các file và thư mục không muốn đưa lên Git
├── README.md                     # File giới thiệu tổng quan về dự án
└── requirements.txt              # Danh sách các thư viện Python cần thiết
