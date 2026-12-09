# phanthuyduyen-sptk46-4651130044

## Hỏi – Đáp Trực Quan Y Khoa (VQA) trên bộ dữ liệu VQA-RAD

Dự án thực nghiệm bài toán **Visual Question Answering (VQA)** trên tập câu hỏi nhị phân (`yes` / `no`) của bộ dữ liệu **VQA-RAD**, đối chiếu giữa mô hình chỉ dùng văn bản và mô hình đa phương thức kết hợp ảnh y khoa và câu hỏi.

### 1. Dữ liệu
- Nguồn dữ liệu: **VQA-RAD** (`archive (1).zip`), gồm các tệp chú thích (`VQA_RAD Dataset Public.json`, `.xlsx`, `.xml`), `Readme.docx` và thư mục ảnh `VQA_RAD Image Folder/` (315 ảnh `.jpg`).
- Tập mẫu `yes` / `no` hợp lệ: **1.193 mẫu**, chia **80/20** (`random_state=42`, phân tầng theo nhãn):
  - **Train:** 954 mẫu
  - **Test:** 239 mẫu
- *Lưu ý:* Không tải trực tiếp bộ dữ liệu gốc lên repository; vui lòng tải từ nguồn chính thức và cập nhật đường dẫn khi chạy trên Google Colab hoặc máy cá nhân.

### 2. Các mô hình thực nghiệm
- **Mô hình 1 (Text-only):** Tiền xử lý câu hỏi $\rightarrow$ `TfidfVectorizer` (`max_features=500`, `ngram_range=(1, 2)`) $\rightarrow$ `LogisticRegression` (`max_iter=1000`).
- **Mô hình 2 (Image + Question):** Ảnh (`224×224`, chuẩn hóa ImageNet) qua **ResNet18** tiền huấn luyện (vector 512 chiều) nối với đặc trưng `TF-IDF` (500 chiều) thành vector **1.012 chiều** (`np.hstack`) $\rightarrow$ `LogisticRegression` (`max_iter=1000`).

### 3. Kết quả trên tập Test (239 mẫu)
| Mô hình | Accuracy | Macro F1-score |
| :--- | :---: | :---: |
| Text-only (`TF-IDF` + `LogisticRegression`) | `0.6360` | `0.6358` |
| Image + Question (`ResNet18` + `TF-IDF` + `LogisticRegression`) | `0.6904` | `0.6902` |

### 4. Cách chạy
1. Cài đặt thư viện:
   ```bash
   pip install -r requirements.txt
   ```
2. Mở `Untitled10.ipynb` trên Google Colab (hoặc Jupyter Notebook), cấu hình đường dẫn tới dữ liệu VQA-RAD và chạy các ô mã nguồn theo thứ tự.