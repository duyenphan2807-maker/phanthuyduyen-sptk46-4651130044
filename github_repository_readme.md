# phanthuyduyen-sptk46-4651130044

## Visual Question Answering (VQA) trên bộ dữ liệu VQA-RAD

Dự án thực nghiệm bài toán **Hỏi – Đáp trực quan y khoa (Medical Visual Question Answering - VQA)** trên tập dữ liệu **VQA-RAD** (nhóm câu hỏi đóng `yes` / `no`), so sánh hiệu năng giữa mô hình chỉ dùng văn bản và mô hình đa phương thức kết hợp ảnh y khoa và câu hỏi.

### 1. Dữ liệu đầu vào
- Bộ dữ liệu gốc: **VQA-RAD** (`archive (1).zip`), bao gồm tệp chú thích (`VQA_RAD Dataset Public.json`, `.xlsx`, `.xml`), tài liệu mô tả (`Readme.docx`) và thư mục ảnh y khoa `VQA_RAD Image Folder/` (315 ảnh `.jpg`).
- Lọc tập câu hỏi nhị phân `yes` / `no` hợp lệ: **1.193 mẫu**, chia theo tỷ lệ **80/20** (`random_state=42`, phân tầng theo nhãn):
  - Tập huấn luyện (`Train`): **954 mẫu**
  - Tập kiểm tra (`Test`): **239 mẫu**
- *Lưu ý:* Bộ dữ liệu gốc không được tải trực tiếp lên kho lưu trữ này; vui lòng tải từ nguồn dữ liệu chính thức và đặt đúng đường dẫn khi chạy trên Google Colab hoặc máy cá nhân.

### 2. Phương pháp thực nghiệm
- **Mô hình 1 (Text-only Baseline):**
  - Tiền xử lý câu hỏi văn bản (chuyển chữ thường, chuẩn hóa khoảng trắng).
  - Trích xuất đặc trưng bằng `TfidfVectorizer` (`max_features=500`, `ngram_range=(1, 2)`).
  - Huấn luyện bộ phân loại `LogisticRegression` (`max_iter=1000`).
- **Mô hình 2 (Multimodal – Image + Question):**
  - **Nhánh ảnh:** Thay đổi kích thước `224×224`, chuyển tensor, chuẩn hóa theo ImageNet và trích xuất vector đặc trưng **512 chiều** bằng mạng **ResNet18** tiền huấn luyện (bỏ lớp phân loại cuối).
  - **Nhánh văn bản:** Vector đặc trưng **500 chiều** từ `TfidfVectorizer` (`max_features=500`, `ngram_range=(1, 2)`).
  - **Hợp nhất & phân loại:** Nối vector đặc trưng (`np.hstack`, tổng **1.012 chiều**) và huấn luyện `LogisticRegression` (`max_iter=1000`).

### 3. Kết quả trên tập kiểm tra (239 mẫu)
| Mô hình | Accuracy | Macro F1-score |
| :--- | :---: | :---: |
| Mô hình 1: Text-only (`TF-IDF` + `LogisticRegression`) | `0.6360` | `0.6358` |
| Mô hình 2: Image + Question (`ResNet18` + `TF-IDF` + `LogisticRegression`) | `0.6904` | `0.6902` |

### 4. Cấu trúc kho lưu trữ đề xuất
- `README.md`: Tài liệu tổng quan dự án và hướng dẫn sử dụng.
- `Untitled10.ipynb`: Notebook thực nghiệm đầy đủ (tiền xử lý, trích xuất đặc trưng, huấn luyện, đánh giá và trực quan hóa).
- `requirements.txt`: Danh sách các thư viện Python cần thiết.
- `results/`: Thư mục chứa bảng số liệu (`comparison_metrics.csv`) và các biểu đồ đánh giá/ma trận nhầm lẫn.

### 5. Hướng dẫn chạy
1. Cài đặt các thư viện cần thiết:
   ```bash
   pip install -r requirements.txt
   ```
2. Mở tệp `Untitled10.ipynb` trên **Google Colab** hoặc môi trường Jupyter Notebook.
3. Cấu hình đường dẫn tới bộ dữ liệu VQA-RAD và chạy lần lượt các ô mã nguồn để tái lập kết quả.