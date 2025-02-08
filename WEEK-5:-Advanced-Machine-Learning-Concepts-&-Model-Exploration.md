# **WEEK 5: Advanced Machine Learning Concepts & Model Exploration**

## **1. Bias and Variance (Độ lệch và phương sai)**
- **Bias (Độ lệch):** Mô hình có độ bias cao thường quá đơn giản và không thể học được quy luật từ dữ liệu (Underfitting).
- **Variance (Phương sai):** Mô hình có variance cao có thể học quá chi tiết từ dữ liệu huấn luyện và không tổng quát hóa tốt trên dữ liệu mới (Overfitting).
- **Trade-off giữa Bias và Variance:**
  - Làm sao để cân bằng giữa underfitting và overfitting?
  - Phương pháp giảm overfitting: Regularization (L1, L2), Dropout, Data Augmentation.

## **2. Partial Derivatives (Đạo hàm riêng)**
- Định nghĩa và vai trò của đạo hàm riêng trong Machine Learning.
- Ứng dụng trong tối ưu hóa hàm mất mát (Loss function).
- Ví dụ về tính đạo hàm riêng của hàm mất mát MSE:
  - \( \frac{\partial}{\partial w} J(w) = -\frac{2}{n} \sum (y_i - \hat{y}_i) x_i \)

## **3. Gradient Descent (Thuật toán tối ưu hóa)**
- Gradient Descent là gì? Cách hoạt động của thuật toán.
- Công thức cập nhật trọng số trong Gradient Descent:
  - \( w = w - \alpha \frac{\partial}{\partial w} J(w) \)
- Các biến thể của Gradient Descent:
  - **Batch Gradient Descent:** Cập nhật trọng số sau khi tính toán toàn bộ tập dữ liệu.
  - **Stochastic Gradient Descent (SGD):** Cập nhật trọng số sau từng mẫu dữ liệu.
  - **Mini-Batch Gradient Descent:** Cập nhật theo từng nhóm nhỏ dữ liệu.

## **4. Learning Rate (Tốc độ học)**
- Vai trò của Learning Rate (\(\alpha\)) trong Gradient Descent.
- Hậu quả của Learning Rate không phù hợp:
  - **Quá lớn:** Mô hình không hội tụ hoặc dao động.
  - **Quá nhỏ:** Quá trình huấn luyện chậm và có thể mắc kẹt ở local minima.
- Kỹ thuật Adaptive Learning Rate:
  - **Adam, RMSprop, Adagrad.**

## **5. Supervised and Unsupervised Learning (Học có giám sát và không giám sát)**
- **Supervised Learning (Học có giám sát)**:
  - Dữ liệu được gán nhãn trước.
  - Các mô hình phổ biến: Linear Regression, Logistic Regression, Decision Trees, SVM.
- **Unsupervised Learning (Học không giám sát)**:
  - Dữ liệu không có nhãn, mô hình tự tìm kiếm cấu trúc.
  - Các thuật toán phổ biến: K-Means Clustering, PCA, DBSCAN.

## **6. Feature Engineering (Kỹ thuật tiền xử lý đặc trưng)**
- **Scaling (Tỷ lệ hóa dữ liệu)**:
  - Phương pháp Min-Max Scaling: \( X' = \frac{X - X_{\min}}{X_{\max} - X_{\min}} \).
- **Normalization (Chuẩn hóa dữ liệu)**:
  - Đưa dữ liệu về khoảng [0,1] hoặc [-1,1].
- **Standardization (Tiêu chuẩn hóa dữ liệu)**:
  - Chuyển đổi dữ liệu về phân phối chuẩn:
    - \( X' = \frac{X - \mu}{\sigma} \)

## **7. ML Models Exploration (Khám phá các mô hình Machine Learning)**
- Tổng quan các mô hình Machine Learning phổ biến.
- Khi nào sử dụng mô hình nào?
  - **Naive Bayes:** Tốt cho bài toán phân loại văn bản.
  - **Decision Trees:** Dễ hiểu, mạnh trong phân loại.
  - **Random Forest:** Tốt hơn Decision Trees, kháng nhiễu.
  - **KNN:** Dùng cho bài toán có ít biến và dữ liệu nhỏ.
  - **SVM:** Hiệu quả với dữ liệu có biên rõ ràng.

## **8. Naive Bayes**
- **Nguyên lý Bayes**:  
  - \( P(A|B) = \frac{P(B|A) P(A)}{P(B)} \)
- **Các loại Naive Bayes**:
  - Gaussian Naive Bayes (Dữ liệu liên tục).
  - Multinomial Naive Bayes (Dữ liệu văn bản).
  - Bernoulli Naive Bayes (Dữ liệu nhị phân).
- **Ứng dụng**:
  - Phân loại email spam.
  - Phân tích cảm xúc (Sentiment Analysis).

## **9. Decision Trees (Cây quyết định)**
- Cách hoạt động của Decision Tree:
  - Chia dữ liệu theo các đặc trưng quan trọng.
- **Chỉ số quan trọng**:
  - Entropy và Information Gain.
  - Gini Index.
- **Ưu điểm**:
  - Dễ hiểu, có thể giải thích được.
- **Nhược điểm**:
  - Dễ bị overfitting nếu không cắt tỉa (pruning).

## **10. Random Forest**
- **Là gì?**: Một tập hợp nhiều cây quyết định (ensemble learning).
- **Cách hoạt động**:
  - Sử dụng Bootstrap Aggregation (bagging) để giảm overfitting.
- **Ưu điểm**:
  - Mạnh hơn Decision Tree, ít overfitting hơn.
- **Nhược điểm**:
  - Cần nhiều tài nguyên tính toán.

## **11. K-Nearest Neighbours (KNN)**
- **Cách hoạt động**:
  - Tính khoảng cách (Euclidean, Manhattan).
  - Chọn K điểm gần nhất và bỏ phiếu đa số.
- **Ưu điểm**:
  - Không cần huấn luyện mô hình.
- **Nhược điểm**:
  - Hiệu suất giảm khi dữ liệu lớn.

## **12. Support Vector Machines (SVM)**
- **Nguyên lý hoạt động**:
  - Tìm đường phân chia tối ưu giữa các nhóm dữ liệu.
- **Kernel Trick**:
  - **Linear Kernel** – Dữ liệu có thể phân tách tuyến tính.
  - **RBF Kernel** – Dữ liệu không tuyến tính.
- **Ưu điểm**:
  - Hiệu quả với dữ liệu có biên rõ ràng.
- **Nhược điểm**:
  - Khó điều chỉnh tham số khi dữ liệu lớn.

---

## **💡 Tổng kết**
Tuần này tập trung vào:
- **Lý thuyết quan trọng về tối ưu hóa và học máy**: Gradient Descent, Bias-Variance, Learning Rate.
- **Kỹ thuật tiền xử lý dữ liệu**: Scaling, Normalization, Standardization.
- **Khám phá nhiều mô hình Machine Learning phổ biến**: Naive Bayes, Decision Trees, Random Forest, KNN, SVM.

