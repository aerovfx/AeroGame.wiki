# **WEEK 9: Advanced Model Architectures & ML in Production**

## **1. Advanced Model Architectures**
- **Các kiến trúc ML nâng cao phổ biến**:
  - **Transformer Networks**: GPT, BERT, ViT.
  - **Graph Neural Networks (GNNs)**: Áp dụng cho dữ liệu phi cấu trúc.
  - **Autoencoders**: Dùng trong giảm chiều dữ liệu & phát hiện bất thường.
  - **GANs (Generative Adversarial Networks)**: Ứng dụng trong tạo ảnh và deepfake.

- **Cách chọn kiến trúc phù hợp**:
  - Dữ liệu dạng chuỗi (NLP) → Transformer (BERT, GPT).
  - Dữ liệu dạng hình ảnh → CNNs hoặc ViT.
  - Dữ liệu có quan hệ → GNNs.

---

## **2. ML Ops in Practice**
- **MLOps là gì?**  
  - Machine Learning Operations (MLOps) là quy trình triển khai và quản lý mô hình ML trong môi trường production.
  - Giúp tự động hóa training, deployment, monitoring.

- **Các thành phần chính của MLOps**:
  - **Version Control**: Lưu trữ phiên bản mô hình (DVC, MLflow).
  - **Automation Pipelines**: Tự động hóa huấn luyện, kiểm thử, triển khai.
  - **Monitoring & Logging**: Giám sát hiệu suất mô hình.

- **MLOps Tooling phổ biến**:
  - **MLflow**: Quản lý thí nghiệm ML.
  - **Kubeflow**: Chạy ML trên Kubernetes.
  - **DVC (Data Version Control)**: Quản lý dữ liệu và mô hình.

---

## **3. System Design for ML in Production**
- **Thiết kế hệ thống để triển khai ML**:
  - **Batch Processing**: Xử lý dữ liệu theo lô, phù hợp với Big Data.
  - **Stream Processing**: Xử lý dữ liệu theo thời gian thực, phù hợp với hệ thống khuyến nghị.
  - **Edge Deployment**: Chạy mô hình trên thiết bị nhúng.

- **Các yếu tố cần xem xét**:
  - **Latency**: Ứng dụng thời gian thực yêu cầu độ trễ thấp.
  - **Scalability**: Hệ thống phải mở rộng theo nhu cầu.
  - **Security**: Bảo mật dữ liệu và mô hình.

---

## **4. ML in Production**
- **Các thách thức khi đưa mô hình vào production**:
  - **Drift in Data & Model**: Dữ liệu thay đổi theo thời gian làm mô hình giảm độ chính xác.
  - **Scalability**: Đảm bảo hệ thống chạy tốt với lượng người dùng lớn.
  - **Monitoring**: Theo dõi hiệu suất mô hình sau khi triển khai.

- **Công cụ hỗ trợ production ML**:
  - **TensorFlow Serving**: Triển khai mô hình TensorFlow.
  - **TorchServe**: Triển khai mô hình PyTorch.
  - **ONNX Runtime**: Chạy mô hình trên nhiều nền tảng khác nhau.

---

## **5. Introduction to Docker**
- **Docker là gì?**
  - Docker giúp đóng gói ứng dụng ML vào container để triển khai dễ dàng.
  - Đảm bảo tính nhất quán giữa môi trường phát triển và production.

- **Cách đóng gói mô hình với Docker**:
  ```dockerfile
  FROM python:3.9
  WORKDIR /app
  COPY requirements.txt .
  RUN pip install -r requirements.txt
  COPY . .
  CMD ["python", "serve_model.py"]

Build container:
docker build -t ml-model .

Chạy container
docker run -p 5000:5000 ml-model
6. Packaging a Model for Deployment
Cách đóng gói mô hình trước khi triển khai:

Lưu mô hình dưới dạng file (.pt, .h5, .onnx).
Tạo API phục vụ mô hình (FastAPI, Flask).
Đóng gói bằng Docker hoặc Kubernetes.
Ví dụ sử dụng FastAPI để triển khai mô hình:
from fastapi import FastAPI
import torch
from model import MyModel

app = FastAPI()
model = MyModel()
model.load_state_dict(torch.load("model.pth"))
model.eval()

@app.post("/predict")
def predict(data: dict):
    input_tensor = torch.tensor(data["input"])
    output = model(input_tensor)
    return {"prediction": output.tolist()}
7. Introduction to Transfer Learning
Transfer Learning là gì?

Sử dụng mô hình đã được huấn luyện trên một tập dữ liệu lớn và tinh chỉnh lại trên một bài toán cụ thể.
Tiết kiệm tài nguyên tính toán và dữ liệu.
Các mô hình pre-trained phổ biến:

ResNet, EfficientNet (Image Classification).
BERT, GPT (NLP).
YOLO, Faster R-CNN (Object Detection).
Cách dùng Transfer Learning trong PyTorch:
import torchvision.models as models
model = models.resnet50(pretrained=True)
for param in model.parameters():
    param.requires_grad = False  # Freeze layers
model.fc = torch.nn.Linear(2048, 10)  # Thay đổi output layer

8. Model Fine-Tuning
Fine-Tuning là gì?

Điều chỉnh các lớp cuối của mô hình pre-trained để phù hợp với bài toán cụ thể.
Hữu ích khi có ít dữ liệu huấn luyện.
Các bước Fine-Tuning:

Chọn một mô hình pre-trained.
Thay đổi output layer phù hợp với bài toán.
Chỉ huấn luyện một phần của mô hình.
9. Mixed Precision Training
Lợi ích của Mixed Precision:

Giảm thời gian huấn luyện.
Tiết kiệm bộ nhớ GPU.
Cách triển khai trong PyTorch:

scaler = torch.cuda.amp.GradScaler()
for data, target in dataloader:
    with torch.cuda.amp.autocast():
        output = model(data)
        loss = loss_fn(output, target)
    scaler.scale(loss).backward()
    scaler.step(optimizer)
    scaler.update()
10. Quantization for Model Optimization
Quantization là gì?

Chuyển đổi mô hình từ số thực (FP32) sang số nguyên (INT8) để giảm kích thước và tăng tốc inference.
Các kỹ thuật Quantization:

Post-training Quantization: Áp dụng sau khi huấn luyện.
Quantization-aware Training: Huấn luyện mô hình với quantization.
Cách sử dụng trong TensorFlow:
import tensorflow as tf
converter = tf.lite.TFLiteConverter.from_saved_model("model")
converter.optimizations = [tf.lite.Optimize.DEFAULT]
tflite_model = converter.convert()

11. Hardware Accelerations for ML
Các công nghệ tăng tốc phần cứng:

CUDA & cuDNN: Giúp tăng tốc tính toán trên GPU.
Tensor Processing Units (TPUs): Tối ưu hóa mô hình TensorFlow.
FPGA: Tăng tốc inferencing trên edge devices.
Cách chọn phần cứng phù hợp:

GPU: Training mô hình lớn.
TPU: Tăng tốc với TensorFlow.
Edge AI (Jetson Nano, Coral TPU): Chạy mô hình trên thiết bị nhúng.
💡 Tổng kết
Tuần này tập trung vào:

Các kiến trúc mô hình nâng cao và MLOps.
Đưa mô hình vào production với Docker & FastAPI.
Sử dụng Transfer Learning & Fine-Tuning.
Tối ưu mô hình với Mixed Precision & Quantization.
Tăng tốc mô hình với GPU, TPU & phần cứng chuyên dụng.