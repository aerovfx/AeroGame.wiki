```markdown
# VEX Snippets  

## What are VEX Snippets?  
**VEX Snippets** là các đoạn mã nhỏ, ngắn gọn nhưng cực kỳ hữu ích trong Houdini, giúp nghệ sĩ nhanh chóng thực hiện các tác vụ **procedural modeling, animation, shading**, và **simulation**.  
Dưới đây là một số VEX Snippets phổ biến giúp bạn tăng tốc workflow trong Houdini.  

---

## 🎨 Attribute Manipulation  

### Tạo một thuộc tính tùy chỉnh  
```cpp
@my_attribute = 5.0; // Float attribute
```
```cpp
v@color = {1, 0, 0}; // Vector attribute (Red)
```

### Gán giá trị ngẫu nhiên cho một thuộc tính  
```cpp
@Cd = rand(@ptnum); // Màu ngẫu nhiên cho từng điểm
```

### Lấy giá trị thuộc tính từ một node khác  
```cpp
@my_value = point(1, "attribute_name", @ptnum);
```
📌 **Tham số `1` là input thứ hai của node hiện tại.**  

---

## 🔄 Loops & Iterations  

### Lặp qua tất cả các điểm trong một geometry  
```cpp
int points[] = expandpointgroup(0, "group_name"); 
foreach(int pt; points) {
    setpointattrib(0, "Cd", pt, {1, 0, 0}, "set");
}
```

### Lặp qua tất cả các cạnh và tính chiều dài  
```cpp
int edges[] = primedges(0, @primnum);
foreach(int edge; edges) {
    float len = primintrinsic(0, "measuredlength", edge);
}
```

---

## 🌀 Noise & Randomization  

### Tạo chuyển động sóng sin  
```cpp
@P.y += sin(@Time + @P.x * 2.0) * 0.2;
```

### Tạo noise procedural  
```cpp
@Cd = noise(@P * 2.0);
```

### Di chuyển điểm theo hướng ngẫu nhiên  
```cpp
vector dir = normalize(rand(@ptnum) - 0.5);
@P += dir * 0.1;
```

---

## ⚡ Vector Math & Transformations  

### Xoay điểm quanh trục Y  
```cpp
float angle = radians(45);
vector axis = {0,1,0};
matrix3 rot = ident();
rotate(rot, angle, axis);
@P *= rot;
```

### Lấy vector pháp tuyến từ mặt phẳng  
```cpp
@N = normalize(cross(@P, {0,1,0}));
```

### Lấy hướng từ một điểm đến một vị trí khác  
```cpp
vector target = {0,5,0};
vector direction = normalize(target - @P);
```

---

## 🔥 Physics & Simulation  

### Gravity đơn giản  
```cpp
@v.y -= 9.81 * @Time;
```

### Kiểm tra điểm có bên trong bounding box không  
```cpp
vector min = {0,0,0};
vector max = {1,1,1};
if (@P.x > min.x && @P.x < max.x &&
    @P.y > min.y && @P.y < max.y &&
    @P.z > min.z && @P.z < max.z) {
    @inside = 1;
}
```

### Bật tắt một nhóm điểm theo điều kiện  
```cpp
if (@P.y > 0.5) {
    setpointgroup(0, "selected", @ptnum, 1, "set");
}
```

---

## 🚀 More VEX Resources  
📌 **Tham khảo thêm:**  
- [[VEX for Artists](https://github.com/aerovfx/AeroGame/wiki/vex-for-artists](vex-for-artists) – Hướng dẫn cơ bản về VEX.  
- [[Python for Artists](https://github.com/aerovfx/AeroGame/wiki/python-for-artists](python-for-artists) – Khi nào nên dùng Python thay vì VEX?  
- [[HIP Examples](https://github.com/aerovfx/AeroGame/wiki/examples)](examples) – Các file Houdini thực tế với VEX.  

💡 **Tiếp tục khám phá VEX để tối ưu hóa workflow Houdini của bạn!**
```

