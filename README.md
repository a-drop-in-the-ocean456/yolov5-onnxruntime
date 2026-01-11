# yolov5-onnxruntime

用于目标检测的 C++ YOLO v5 ONNX Runtime 推理代码。

## 依赖项：
- OpenCV 4.x
- ONNXRuntime 1.7+
- 操作系统：已在 Windows 10 和 Ubuntu 20.04 上测试
- CUDA 11+ [可选]

## 构建
要构建项目，请运行以下命令，不要忘记更改 `ONNXRUNTIME_DIR` cmake 选项：

```bash
mkdir build
cd build
cmake .. -DONNXRUNTIME_DIR=path_to_onnxruntime -DCMAKE_BUILD_TYPE=Release
cmake --build .
```

## 运行
在运行可执行文件之前，如果尚未完成，应将 PyTorch 模型转换为 ONNX。查看[官方教程](https://github.com/ultralytics/yolov5/issues/251)。

`在 Windows 上`：要运行可执行文件，应将 OpenCV 和 ONNX Runtime 库添加到环境路径中 `或` 将所有需要的库放在可执行文件附近 (onnxruntime.dll 和 opencv_world.dll)。

从 CLI 运行：
```bash
./yolo_ort --model_path yolov5.onnx --image bus.jpg --class_names coco.names --gpu
# 在 Windows 上 ./yolo_ort.exe 参数同上
```

## 演示

YOLOv5m onnx：

<p align="center">
  <a href="images/bus_result.jpg"><img src="images/bus_result.jpg" style="width:60%; height:60%;"/></a>
</p>
<p align="center">
  <a href="images/zidane_result.jpg"><img src="images/zidane_result.jpg" style="width:60%; height:60%;"/></a>
</p>

## 参考

- YOLO v5 仓库: https://github.com/ultralytics/yolov5
- YOLOv5 Runtime Stack 仓库: https://github.com/zhiqwang/yolov5-rt-stack
- ONNXRuntime 推理示例: https://github.com/microsoft/onnxruntime-inference-examples
- YOLOv5 ONNX Runtime: https://github.com/itsnine/yolov5-onnxruntime/
# yolov5-onnxruntime
# yolov5-onnxruntime
# yolov5-onnxruntime
