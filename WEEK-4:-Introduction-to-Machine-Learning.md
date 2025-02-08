# **WEEK 4: Introduction to Machine Learning**

## **1. Introduction to Machine Learning**
- Định nghĩa Machine Learning (ML) và ứng dụng thực tế.
- Các loại Machine Learning:
  - **Supervised Learning** (Học có giám sát)
  - **Unsupervised Learning** (Học không giám sát)
  - **Reinforcement Learning** (Học tăng cường)
- Các công cụ phổ biến trong ML: Scikit-learn, TensorFlow, PyTorch.

## **2. Supervised Learning (Học có giám sát)**
- Supervised Learning là gì?
- Các bài toán chính:
  - **Regression** (Hồi quy) – Dự đoán giá trị số.
  - **Classification** (Phân loại) – Dự đoán nhóm hoặc danh mục.
- Các ứng dụng thực tế:
  - Dự báo giá cổ phiếu, dự đoán điểm số, chẩn đoán y khoa.

## **3. Linear Regression (Hồi quy tuyến tính)**
- Mô hình Linear Regression và phương trình cơ bản:
  - \( y = mx + b \)
- Ứng dụng Linear Regression trong dự đoán dữ liệu liên tục.
- Cách triển khai bằng Python với thư viện Scikit-learn.

## **4. Training Sets (Tập dữ liệu huấn luyện)**
- Phân chia dữ liệu: **Training set**, **Validation set**, **Test set**.
- Tỷ lệ phổ biến: 
  - 80% train - 20% test
  - 70% train - 15% validation - 15% test
- Các kỹ thuật như **Cross-validation**, **Stratified sampling**.

## **5. Introduction to Scikit-learn**
- Giới thiệu về Scikit-learn – thư viện ML phổ biến.
- Các bước cơ bản khi sử dụng Scikit-learn:
  - Chuẩn bị dữ liệu
  - Chia tập dữ liệu
  - Khởi tạo mô hình
  - Huấn luyện mô hình
  - Dự đoán và đánh giá mô hình
- Các mô hình hỗ trợ: Linear Regression, Logistic Regression, Decision Trees, SVM.

## **6. Multiple Linear Regression (Hồi quy tuyến tính đa biến)**
- Công thức hồi quy tuyến tính mở rộng:
  - \( y = b_0 + b_1x_1 + b_2x_2 + ... + b_nx_n \)
- Khi nào nên sử dụng Multiple Linear Regression?
- Triển khai trong Scikit-learn với dữ liệu nhiều biến độc lập.

## **7. Evaluation Metrics (Đánh giá mô hình)**
- Các tiêu chí đánh giá mô hình hồi quy:
  - **Mean Absolute Error (MAE)**
  - **Mean Squared Error (MSE)**
  - **Root Mean Squared Error (RMSE)**
  - **R² Score**
- Tầm quan trọng của mỗi chỉ số và cách cải thiện mô hình.

## **8. Logistic Regression (Hồi quy logistic)**
- Hồi quy logistic khác gì hồi quy tuyến tính?
- Phương trình sigmoid:
  - \( P(y=1|X) = \frac{1}{1 + e^{-(b_0 + b_1x_1 + ... + b_nx_n)}} \)
- Ứng dụng Logistic Regression trong phân loại nhị phân:
  - Dự đoán email spam.
  - Chẩn đoán bệnh tật (ví dụ: có bị tiểu đường không?).

## **9. Confusion Matrices (Ma trận nhầm lẫn)**
- Giới thiệu về ma trận nhầm lẫn và các thành phần chính:
  - **True Positive (TP)** – Dự đoán đúng trường hợp dương tính.
  - **True Negative (TN)** – Dự đoán đúng trường hợp âm tính.
  - **False Positive (FP)** – Dự đoán sai (dự đoán dương nhưng thực tế âm).
  - **False Negative (FN)** – Dự đoán sai (dự đoán âm nhưng thực tế dương).
- Công thức tính **Precision, Recall, F1-score**.

## **10. ROC and AUC Graphs**
- **ROC Curve (Receiver Operating Characteristic)**:
  - Đường cong biểu diễn mối quan hệ giữa **True Positive Rate (TPR)** và **False Positive Rate (FPR)**.
- **AUC (Area Under the Curve)**:
  - Điểm số từ 0 đến 1, càng cao thì mô hình càng tốt.
- Cách vẽ ROC Curve bằng Scikit-learn.

## **11. Entropy in Machine Learning**
- Định nghĩa Entropy trong lý thuyết thông tin.
- Entropy trong việc đánh giá mức độ hỗn loạn của dữ liệu.
- Ứng dụng của Entropy trong thuật toán phân loại.

## **12. Logistic Regression in Houdini**
- Ứng dụng hồi quy logistic trong Houdini để xử lý dữ liệu và tạo hiệu ứng dựa trên phân loại dữ liệu.
- Sử dụng Python trong Houdini để triển khai mô hình Machine Learning.
- Ví dụ về phân tích dữ liệu từ VEX và sử dụng Logistic Regression để dự đoán hành vi của điểm hoặc đối tượng trong Houdini.

---

## **💡 Tổng kết**
Tuần này tập trung vào **Supervised Learning**, với trọng tâm là **Linear Regression** và **Logistic Regression**. Các nội dung quan trọng gồm:
- **Cách sử dụng Scikit-learn để huấn luyện mô hình.**
- **Phương pháp đánh giá mô hình với các chỉ số phổ biến.**
- **Ứng dụng Logistic Regression trong phân loại dữ liệu thực tế.**
- **Phân tích và triển khai Machine Learning trong Houdini.**

