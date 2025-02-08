# **WEEK 7: Introduction to Deep Learning & Neural Networks**

## **1. Introduction to Deep Learning**
- **Deep Learning là gì?**
  - Một nhánh của Machine Learning, sử dụng các **Mạng Neural Sâu (Deep Neural Networks - DNN)** để mô phỏng cách hoạt động của não bộ.
  - Được sử dụng trong: Nhận dạng hình ảnh, NLP, xe tự lái, AI sáng tạo.
- **Sự khác biệt giữa Deep Learning và Machine Learning**:
  - ML truyền thống cần feature engineering thủ công, trong khi DL có thể tự trích xuất đặc trưng.
  - DL yêu cầu nhiều dữ liệu và tài nguyên tính toán hơn.

---

## **2. Neural Networks: Math, Theory & Implementations**
- **Neuron trong mạng Neural Network**:
  - Mỗi neuron nhận đầu vào, nhân trọng số, cộng bias và áp dụng hàm kích hoạt:
    \[
    y = f(WX + b)
    \]
- **Cấu trúc chung của một Neural Network**:
  - **Input Layer**: Nhận dữ liệu đầu vào.
  - **Hidden Layers**: Xử lý và trích xuất đặc trưng.
  - **Output Layer**: Dự đoán kết quả.

---

## **3. Neural Network Architectures**
- **Feedforward Neural Network (FNN)**: Mạng truyền thẳng không có vòng lặp.
- **Convolutional Neural Network (CNN)**: Tốt cho xử lý ảnh.
- **Recurrent Neural Network (RNN)**: Tốt cho xử lý chuỗi, như NLP.
- **Transformer Networks**: Dùng trong NLP hiện đại (GPT, BERT).

---

## **4. Basic Neural Network Perceptrons**
- **Perceptron đơn giản**:
  - Mô hình Neural Network đầu tiên, chỉ có 1 lớp đầu vào và 1 lớp đầu ra.
  - Sử dụng hàm kích hoạt như **Step Function**.
  - Hạn chế: Không thể học các bài toán phi tuyến tính như XOR.

---

## **5. Multi-Layer Perceptrons (MLP)**
- **MLP mở rộng từ Perceptron với nhiều Hidden Layers**.
- **Hàm kích hoạt phi tuyến tính** giúp học được các mối quan hệ phức tạp.
- **Training sử dụng Backpropagation**.

---

## **6. Custom Neural Network Model**
- **Xây dựng một mạng Neural tùy chỉnh bằng TensorFlow/PyTorch.**
- **Các bước chính**:
  1. Định nghĩa kiến trúc mạng.
  2. Chọn hàm mất mát (Loss function).
  3. Chọn thuật toán tối ưu hóa.
  4. Huấn luyện và đánh giá mô hình.

---

## **7. Activation Functions (Hàm kích hoạt)**
- **ReLU (Rectified Linear Unit)**:
  - Phổ biến nhất trong Deep Learning.
  - Giữ lại giá trị dương, loại bỏ giá trị âm.
  - \[
    f(x) = \max(0, x)
    \]
- **Sigmoid**:
  - Chuyển giá trị về khoảng (0,1), tốt cho phân loại nhị phân.
- **Tanh**:
  - Chuyển giá trị về khoảng (-1,1), giúp trung bình dữ liệu về 0.
- **Softmax**:
  - Dùng cho bài toán phân loại nhiều lớp.

---

## **8. Backpropagation (Lan truyền ngược)**
- **Là thuật toán tối ưu hóa trọng số trong mạng Neural Network**.
- **Nguyên lý hoạt động**:
  - Tính toán lỗi tại đầu ra.
  - Dùng **Gradient Descent** để cập nhật trọng số.
  - Quá trình lặp lại đến khi mạng hội tụ.

---

## **9. Neural Networks in Houdini**
- **Houdini có thể sử dụng Neural Networks để**:
  - Tự động hóa VFX.
  - Xử lý hình ảnh và video.
  - Tạo dữ liệu procedural dựa trên AI.

---

## **10. Convolutional Neural Networks (CNN)**
- **CNN hoạt động tốt trong xử lý ảnh**:
  - **Convolution Layers:** Trích xuất đặc trưng từ ảnh.
  - **Pooling Layers:** Giảm kích thước ảnh để tăng hiệu suất.
  - **Fully Connected Layers:** Tổng hợp thông tin và dự đoán kết quả.
- **Ứng dụng CNN trong thực tế**:
  - Nhận dạng khuôn mặt.
  - Xe tự lái.
  - Phát hiện vật thể.

---

## **11. Building Neural Networks**
- **Các bước xây dựng một mạng Neural Network**:
  1. Chuẩn bị dữ liệu.
  2. Xây dựng mô hình (sử dụng TensorFlow/PyTorch).
  3. Chọn hàm kích hoạt phù hợp.
  4. Huấn luyện với **Backpropagation & Gradient Descent**.
  5. Kiểm tra mô hình và tối ưu hóa.

---

## **💡 Tổng kết**
Tuần này tập trung vào:
- **Tổng quan về Deep Learning và Neural Networks**.
- **Các kiến trúc mạng như Perceptron, MLP, CNN**.
- **Học về Backpropagation, Activation Functions và cách xây dựng mô hình**.
- **Ứng dụng Neural Networks trong Houdini**.

