# YOLOv5 ONNX Runtime 运行指南

## 环境要求
- Linux 系统
- CMake 3.0+
- OpenCV 4.x (已安装)
- C++ 编译器 (g++)

## 步骤

### 1. 下载 ONNX Runtime
```bash
wget https://github.com/microsoft/onnxruntime/releases/download/v1.16.3/onnxruntime-linux-x64-1.16.3.tgz
tar -xzf onnxruntime-linux-x64-1.16.3.tgz
```

### 2. 构建项目
```bash
mkdir build
cd build
cmake .. -DONNXRUNTIME_DIR=../onnxruntime-linux-x64-1.16.3
make
```

### 3. 运行程序

#### 图像检测
```bash
LD_LIBRARY_PATH=../onnxruntime-linux-x64-1.16.3/lib:$LD_LIBRARY_PATH ./yolo_ort -m ../models/yolov5s.onnx -i ../images/bus.jpg -c ../models/coco.names
```

#### 摄像头实时检测
```bash
LD_LIBRARY_PATH=../onnxruntime-linux-x64-1.16.3/lib:$LD_LIBRARY_PATH ./camera_detector -m ../models/yolov5s.onnx -c ../models/coco.names
```

## 参数说明
- `-m`: ONNX 模型路径
- `-i`: 输入图像路径 (仅图像检测)
- `-c`: 类别名称文件路径
- `--gpu`: 使用 GPU 推理 (如果支持)

## 注意事项
- 确保 OpenCV 已安装 (`pkg-config --modversion opencv4`)
- 如果使用 GPU，确保 ONNX Runtime 支持 CUDA
- 程序会显示检测结果窗口，按任意键关闭