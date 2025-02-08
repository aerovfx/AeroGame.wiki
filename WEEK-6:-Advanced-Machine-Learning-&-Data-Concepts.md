# **WEEK 6: Advanced Machine Learning & Data Concepts**

## **1. Vector Stores & Vector Databases**
- **Vector Stores:** Kho lưu trữ dữ liệu dưới dạng vector, phục vụ cho tìm kiếm, truy vấn và phân tích dữ liệu hiệu quả.
- **Vector Databases:** Cơ sở dữ liệu tối ưu hóa cho tìm kiếm vector:
  - **Ứng dụng:** Hệ thống gợi ý, tìm kiếm hình ảnh, NLP.
  - **Công cụ phổ biến:** FAISS, Milvus, Pinecone.
- **Cách hoạt động của tìm kiếm vector:** 
  - Approximate Nearest Neighbors (ANN)
  - Cosine Similarity & Euclidean Distance.

## **2. Unsupervised Learning (Học không giám sát)**
- **Định nghĩa:** Không có nhãn, mô hình tự tìm cấu trúc dữ liệu.
- **Ứng dụng:** Phân nhóm khách hàng, phát hiện gian lận, giảm chiều dữ liệu.

## **3. K-Means Clustering**
- **Nguyên lý hoạt động:**
  - Chọn K tâm cụm ngẫu nhiên.
  - Gán mỗi điểm vào cụm gần nhất.
  - Cập nhật tâm cụm cho đến khi hội tụ.
- **Chọn số cụm K:** Sử dụng phương pháp **Elbow Method**.
- **Ứng dụng thực tế:**
  - Phân loại khách hàng theo hành vi.
  - Phân tích phân đoạn thị trường.

## **4. Principal Component Analysis (PCA)**
- **Mục tiêu:** Giảm chiều dữ liệu mà vẫn giữ thông tin quan trọng.
- **Cách hoạt động:** Tìm các thành phần chính (principal components) có phương sai lớn nhất.
- **Ứng dụng:**
  - Giảm chiều dữ liệu ảnh trước khi dùng mô hình ML.
  - Xử lý dữ liệu nhiều chiều trong phân tích tài chính.

## **5. Recommender Systems (Hệ thống gợi ý)**
- **Loại hệ thống gợi ý:**
  - **Collaborative Filtering:** Dựa vào hành vi người dùng.
  - **Content-Based Filtering:** Dựa vào nội dung sản phẩm.
  - **Hybrid Models:** Kết hợp cả hai phương pháp.
- **Ứng dụng:** 
  - Netflix, Spotify, Amazon, Shopee.

## **6. DBSCAN (Density-Based Spatial Clustering)**
- **Nguyên lý hoạt động:**
  - Phát hiện các cụm dữ liệu dày đặc.
  - Không cần số cụm K như K-Means.
- **Ưu điểm:** Phát hiện outliers và hoạt động tốt trên dữ liệu có hình dạng phức tạp.
- **Nhược điểm:** Nhạy cảm với tham số ε.

## **7. Reducing Loss (Giảm thiểu hàm mất mát)**
- **Các phương pháp:** 
  - Gradient Descent
  - Regularization
  - Tuning Learning Rate
- **Hàm mất mát phổ biến:**
  - Mean Squared Error (MSE) - hồi quy.
  - Cross-Entropy Loss - phân loại.

## **8. Generalization (Tổng quát hóa mô hình)**
- **Tại sao quan trọng?**: Giúp mô hình dự đoán tốt trên dữ liệu chưa thấy.
- **Cách cải thiện:** 
  - Thêm dữ liệu huấn luyện.
  - Dùng Regularization.
  - Sử dụng Dropout (Deep Learning).

## **9. Representation (Biểu diễn dữ liệu)**
- **Vector Embeddings:** Dữ liệu được ánh xạ thành không gian vector.
- **One-Hot Encoding vs. Word2Vec:** Cách biểu diễn văn bản trong NLP.
- **Ứng dụng:** NLP, tìm kiếm văn bản, gợi ý sản phẩm.

## **10. Regularization (Chuẩn hóa)**
- **Mục tiêu:** Ngăn overfitting bằng cách phạt trọng số lớn.
- **Phương pháp phổ biến:** 
  - **L1 Regularization (Lasso)** – chọn ra các đặc trưng quan trọng.
  - **L2 Regularization (Ridge)** – giảm trọng số lớn.

## **11. Ranking (Xếp hạng dữ liệu)**
- **Ứng dụng:** 
  - Google Search Engine
  - Gợi ý video YouTube
- **Thuật toán phổ biến:** PageRank, Learning-to-Rank.

## **12. Efficiency (Tối ưu hiệu suất mô hình)**
- **Chiến lược:** 
  - Giảm kích thước dữ liệu đầu vào.
  - Tăng tốc huấn luyện bằng GPU/TPU.
  - Dùng các mô hình nhỏ hơn như DistilBERT.

## **13. Training a Model (Huấn luyện mô hình)**
- **Pipeline cơ bản:** 
  - Chuẩn bị dữ liệu.
  - Xây dựng mô hình.
  - Huấn luyện & đánh giá mô hình.
- **Công cụ hỗ trợ:** TensorFlow, PyTorch, Scikit-learn.

## **14. Improving a Model (Cải thiện mô hình)**
- **Chiến lược chính:** 
  - Tuning hyperparameters.
  - Thử nghiệm nhiều mô hình khác nhau.
  - Thêm dữ liệu hoặc áp dụng Data Augmentation.

## **15. Advanced Data Concepts (Các khái niệm dữ liệu nâng cao)**
- **Time Series Analysis:** Dự báo dữ liệu theo thời gian.
- **Anomaly Detection:** Phát hiện bất thường trong dữ liệu.
- **Graph Data Science:** Xử lý dữ liệu mạng (Social Networks).

## **16. Houdini Data Visualization Tools**
- **Ứng dụng Machine Learning trong Houdini**:
  - Phân tích dữ liệu VFX.
  - Sử dụng ML để tự động hóa hiệu ứng.
- **Công cụ Visualization trong Houdini**:
  - SOPs để hiển thị dữ liệu.
  - Kết hợp Houdini với Python & Matplotlib.

---

## **💡 Tổng kết**
Tuần này tập trung vào:
- **Học không giám sát (Unsupervised Learning)** với K-Means, PCA, DBSCAN.
- **Các phương pháp tối ưu hóa Machine Learning**, bao gồm Regularization, Ranking, Efficiency.
- **Ứng dụng của Machine Learning trong thực tế**, như Recommender Systems & Houdini Data Visualization.

