# Pixar USD Python API

## Giới Thiệu
Pixar Universal Scene Description (USD) là một định dạng mô tả cảnh mạnh mẽ dành cho sản xuất đồ họa 3D. USD cung cấp một API bằng Python giúp thao tác và quản lý các cảnh phức tạp một cách hiệu quả.

## Cài Đặt
Trước khi sử dụng USD Python API, bạn cần cài đặt USD SDK. Có thể cài đặt bằng cách:
```sh
pip install usd-core
```
hoặc sử dụng bộ cài từ Pixar:
```sh
git clone https://github.com/PixarAnimationStudios/USD.git
cd USD
python build_scripts/build_usd.py /path/to/install
```

## Khởi Tạo và Mở Tệp USD
Dưới đây là cách tạo một tệp USD và thêm một đối tượng cơ bản:
```python
from pxr import Usd, UsdGeom

# Tạo một stage mới
stage = Usd.Stage.CreateNew("example.usda")

# Thêm một hình hộp
xform = UsdGeom.Xform.Define(stage, "/Root")
box = UsdGeom.Cube.Define(stage, "/Root/Box")

# Lưu stage vào tệp
stage.GetRootLayer().Save()
```

## Đọc và Chỉnh Sửa USD
Để mở và chỉnh sửa một tệp USD:
```python
stage = Usd.Stage.Open("example.usda")
box = UsdGeom.Cube(stage.GetPrimAtPath("/Root/Box"))

# Thay đổi kích thước của hình hộp
box.GetSizeAttr().Set(2.0)

stage.GetRootLayer().Save()
```

## Tích Hợp vào Houdini
USD có thể được sử dụng trong Houdini thông qua Solaris. Bạn có thể sử dụng Python SOP để tương tác với USD API:
```python
import hou
from pxr import Usd, UsdGeom

# Lấy đường dẫn tới USD Stage trong Houdini
stage_path = hou.pwd().parm("stage").eval()
stage = Usd.Stage.Open(stage_path)

# Thêm một hình cầu vào USD Stage
sphere = UsdGeom.Sphere.Define(stage, "/Root/Sphere")
sphere.GetRadiusAttr().Set(1.5)

# Lưu thay đổi
stage.GetRootLayer().Save()
```

## Kết Luận
Pixar USD Python API là một công cụ mạnh mẽ giúp thao tác và quản lý cảnh 3D một cách linh hoạt. Việc tích hợp với Houdini giúp tối ưu hóa quy trình làm việc trong sản xuất VFX và game.

