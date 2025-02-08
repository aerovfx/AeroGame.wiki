# **WEEK 8: Machine Learning Frameworks & Cloud Services**

## **1. Introduction to Machine Learning Frameworks**
- **Tại sao cần ML frameworks?**  
  - Giúp xây dựng, huấn luyện và triển khai mô hình dễ dàng hơn.
  - Cung cấp API để làm việc với Tensor, Gradient Descent, Backpropagation, v.v.

- **Các framework phổ biến:**
  - **TensorFlow**: Hỗ trợ deep learning trên quy mô lớn, mạnh mẽ trong production.
  - **PyTorch**: Linh hoạt, dễ code, phổ biến trong nghiên cứu AI.

---

## **2. TensorFlow: Overview & Usage**
- **Tổng quan về TensorFlow**:
  - Được Google phát triển, hỗ trợ CPU, GPU, TPU.
  - Dùng trong nhiều ứng dụng từ NLP, Computer Vision đến Reinforcement Learning.

- **Các thành phần chính của TensorFlow**:
  - **Tensors**: Cấu trúc dữ liệu chính, tương tự NumPy arrays.
  - **Graph & Sessions**: Xây dựng mô hình dưới dạng computational graph.
  - **Keras API**: Giao diện cấp cao giúp tạo NN dễ dàng hơn.

- **Cách tạo một NN cơ bản với TensorFlow:**
  ```python
  import tensorflow as tf
  from tensorflow import keras
  
  model = keras.Sequential([
      keras.layers.Dense(128, activation='relu'),
      keras.layers.Dense(10, activation='softmax')
  ])

  model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])

3. PyTorch: Overview & Usage
Tổng quan về PyTorch:

Được Facebook AI phát triển, thân thiện với Python, hỗ trợ dynamic computation graph.
Dễ debug và tích hợp tốt với NumPy.
Các thành phần chính của PyTorch:

Tensors: Hoạt động tương tự NumPy nhưng hỗ trợ GPU.
Autograd: Tự động tính đạo hàm giúp training dễ dàng.
Modules & nn.Module: Tạo Neural Networks dễ dàng.
Cách tạo một NN cơ bản với PyTorch:

import torch
import torch.nn as nn
import torch.optim as optim

class NeuralNet(nn.Module):
    def __init__(self):
        super(NeuralNet, self).__init__()
        self.fc1 = nn.Linear(784, 128)
        self.relu = nn.ReLU()
        self.fc2 = nn.Linear(128, 10)
    
    def forward(self, x):
        x = self.fc1(x)
        x = self.relu(x)
        x = self.fc2(x)
        return x

model = NeuralNet()
optimizer = optim.Adam(model.parameters(), lr=0.001)
<html>
<body>
<!--StartFragment--><h2><strong>4. NN Models with TensorFlow &amp; PyTorch</strong></h2><ul><li><p><strong>So sánh TensorFlow &amp; PyTorch</strong>:</p>
Feature | TensorFlow | PyTorch
-- | -- | --
Computation Graph | Static (Graph mode) | Dynamic
Debugging | Khó hơn (Graph-based) | Dễ hơn (Pythonic)
Performance | Tốt hơn trong production | Tốt hơn trong nghiên cứu
GPU Support | Có hỗ trợ | Có hỗ trợ

</li><li><p><strong>Triển khai MLP với cả hai framework</strong>:</p><ul><li>TensorFlow dùng <strong>tf.keras</strong></li><li>PyTorch dùng <strong>nn.Module</strong></li></ul></li></ul><hr><h2><strong>5. Cloud Hubs for Machine Learning</strong></h2><ul><li><p><strong>Tại sao cần Cloud Services cho ML?</strong></p><ul><li>Xử lý dữ liệu lớn mà không cần phần cứng mạnh tại chỗ.</li><li>Tối ưu hóa chi phí và tài nguyên.</li><li>Dễ dàng triển khai mô hình trên quy mô lớn.</li></ul></li><li><p><strong>Các nền tảng phổ biến:</strong></p><ul><li><strong>Google Cloud AI</strong>: Hỗ trợ TensorFlow, AutoML, TPUs.</li><li><strong>AWS SageMaker</strong>: Dịch vụ ML mạnh mẽ của Amazon.</li><li><strong>Microsoft Azure ML</strong>: Tích hợp với môi trường doanh nghiệp.</li></ul></li></ul><hr><h2><strong>6. Introduction to Production Modeling</strong></h2><ul><li><p><strong>Quy trình đưa mô hình ML vào production</strong>:</p><ol><li>Huấn luyện mô hình trên dữ liệu lớn.</li><li>Tối ưu hóa để chạy nhanh hơn (Quantization, Pruning).</li><li>Chuyển mô hình lên Cloud hoặc Edge Devices.</li><li>Theo dõi và cập nhật mô hình.</li></ol></li><li><p><strong>Công cụ hỗ trợ production ML</strong>:</p><ul><li>TensorFlow Serving.</li><li>TorchScript cho PyTorch.</li><li>ONNX để chuyển đổi giữa các framework.</li></ul></li></ul><hr><h2><strong>7. Cloud Services for Machine Learning</strong></h2><ul><li><p><strong>Các dịch vụ phổ biến</strong>:</p><ul><li><strong>Google AI Platform</strong>: Tích hợp TensorFlow với TPUs.</li><li><strong>AWS SageMaker</strong>: Dễ dàng triển khai ML pipelines.</li><li><strong>Azure ML</strong>: Tích hợp với doanh nghiệp lớn.</li></ul></li><li><p><strong>Lợi ích khi chạy ML trên Cloud</strong>:</p><ul><li>Giảm thời gian huấn luyện.</li><li>Dễ dàng scale lên nhiều máy chủ.</li><li>Giảm chi phí phần cứng.</li></ul></li></ul><hr><h2><strong>8. Experiments with PyTorch &amp; TensorFlow</strong></h2><ul><li><p><strong>Thực hành với các bài toán ML phổ biến</strong>:</p><ul><li><strong>MNIST Classification</strong>: Nhận diện chữ số viết tay.</li><li><strong>Image Classification with CNNs</strong>.</li><li><strong>Reinforcement Learning với TensorFlow Agents</strong>.</li></ul></li><li><p><strong>Mẹo tối ưu training</strong>:</p><ul><li>Sử dụng GPU/TPU để tăng tốc.</li><li>Batch Normalization giúp mạng ổn định hơn.</li><li>Sử dụng Learning Rate Scheduling.</li></ul></li></ul><hr><h2><strong>9. Applied CUDA Architectures for ML</strong></h2><ul><li><p><strong>Tăng tốc ML với GPU (CUDA)</strong>:</p><ul><li>GPU giúp xử lý ma trận nhanh hơn CPU.</li><li>PyTorch và TensorFlow hỗ trợ CUDA để tăng tốc training.</li></ul></li><li><p><strong>Cách sử dụng GPU với PyTorch</strong>:</p></li></ul><!--EndFragment-->
</body>
</html>
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model.to(device)
Các kỹ thuật tối ưu CUDA cho ML:

Mixed Precision Training để giảm bộ nhớ.
XLA Compiler giúp tối ưu hóa biểu đồ tính toán.
💡 Tổng kết
Tuần này tập trung vào:

Giới thiệu các framework ML hàng đầu: TensorFlow & PyTorch.
Ứng dụng ML trên Cloud (AWS, GCP, Azure ML).
Cách tối ưu hóa mô hình bằng CUDA để tăng tốc huấn luyện.
Thực hành nhiều bài toán thực tế với TensorFlow và PyTorch.