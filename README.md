深度学习YOLOV8模型训练无人机军事目标检测数据集 通过训练的军事坦克车辆雷达炮弹导弹权重推理检测无人机状态下的 火炮导弹雷达士兵坦克等
@[toc]
以下文字及代码仅供参考学习使用
---
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3195cb374052403a99e52115fc01f2bb.png)

### 🛰️ 军事目标检测无人机图像数据集 信息表

| **项目** | **详细信息** |
|---------|-------------|
| **数据集名称** | 军事目标检测无人机图像数据集（Military Object Detection UAV Dataset） |
| **图像总数** | **1,700 张** |
| **图像来源** | 无人机航拍（UAV Aerial Imagery） |
| **图像分辨率** | 高分辨率（典型尺寸如 1920×1080 或更高，具体依无人机型号而定） |
| **场景类型** | 野外、训练场、模拟战场、掩体周边等军事相关环境 |
| **任务类型** | 目标检测（Object Detection） |
| **标注格式** | ✅ **TXT 格式（YOLO 水平边界框）** |
| **标签数量** | 每图包含多个目标（数量不等） |
| **目标类别数** | **7 类** |
| **适用框架** | YOLO 系列（v5/v7/v8/v9/v10/v11/v12）、DETR、Faster R-CNN 等通用检测模型 |
| **是否可直接训练** | ✅ 是（标准 YOLO 格式，无需转换） |

---![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f3de19068a094da09cbbc2dcf583102a.png)


### 🎯 7类军事目标类别表

| **编号** | **英文类别名** | **中文名称** | **说明** |
|--------|----------------|--------------|--------|
| 0 | Artillery | 火炮 | 指地面牵引式或自行火炮系统，用于远程火力打击 |
| 1 | Missile | 导弹 | 包括地对地、地对空导弹发射装置或待发状态导弹 |
| 2 | Radar | 雷达 | 军用雷达天线及配套设备，用于探测与监视 |
| 3 | M. Rocket Launcher<br>（Multiple Rocket Launcher） | 多管火箭发射器 | 如火箭炮系统（例如：PHL-03、BM-21） |
| 4 | Soldier | 士兵 | 单兵目标，通常为俯视或侧视角度下的人员轮廓 |
| 5 | Tank | 坦克 | 主战坦克或轻型坦克，具有明显炮塔和履带特征 |
| 6 | Vehicle | 车辆 | 军用轮式车辆，如指挥车、运输车、装甲运兵车等 |

> ✅ 所有标注均为水平边界框（Bounding Box），归一化坐标，符合 YOLO 格式标准。

![---](https://i-blog.csdnimg.cn/direct/5653bf8a1ad34088b7f03e4c4081ee93.png)


### 📊 数据集统计摘要

| 统计项 | 数量/说明 |
|--------|----------|
| 总图像数 | 1,700 张 |
| 目标类别 | 7 类关键军事装备与人员 |
| 标注格式 | YOLO `.txt` 文件（每图对应一个文本文件） |
| 图像分辨率 | 高清（适合小目标检测） |
| 是否水平框 | ✅ 是（非旋转框） |
| 是否含遮挡 | ✅ 是（部分图像存在目标遮挡、重叠） |
| 是否适合小目标检测 | ✅ 是（无人机视角下目标较小，具备挑战性） |

![---](https://i-blog.csdnimg.cn/direct/7e4602bb3bb64155954aea07fdd4a8e9.png)


### 📁 作者博主推荐数据组织结构（YOLO 友好）

```bash
military_uav_dataset/
├── images/
│   ├── train/        # 建议划分训练集（如 1360 张）
│   └── val/          # 建议划分验证集（如 340 张）
├── labels/
│   ├── train/        # 对应的 YOLO TXT 标注文件
│   └── val/
├── dataset.yaml       # YOLO 配置文件
└── README.md
```

---

### 🧾 `dataset.yaml` 配置文件示例

```yaml
# dataset.yaml
path: ./military_uav_dataset
train: ./images/train
val: ./images/val

# 类别数量
nc: 7

# 类别名称（按编号顺序）
names:
  - Artillery
  - Missile
  - Radar
  - M_Rocket_Launcher
  - Soldier
  - Tank
  - Vehicle
```

> ⚠️ 注意：文件路径中避免空格，建议将 `M. Rocket Launcher` 替换为 `M_Rocket_Launcher` 或 `Multiple_Rocket_Launcher`

---

### ✅ 数据集核心优势

| 优势 | 说明 |
|------|------|
| ✅ **真实无人机视角** | 来自高空俯视或倾斜拍摄，符合实战侦察场景 |
| ✅ **高分辨率图像** | 支持对小目标（如士兵、雷达）的精细检测 |
| ✅ **关键军事目标** | 覆盖火力、机动、侦察、人员等核心作战单元 |
| ✅ **标准YOLO格式** | 开箱即用，兼容主流目标检测框架 |
| ✅ **适合AI战情感知** | 可用于智能战场态势分析、自动化侦察系统开发 |

---

### 🎯 典型应用场景

| 应用场景 | 功能实现 |
|--------|----------|
| **战场态势感知** | 实时识别敌方装备部署情况 |
| **无人机智能巡检** | 自动发现火炮、导弹发射架等高价值目标 |
| **军事仿真与推演** | 提供真实数据支持兵棋推演系统 |
| **边境监控** | 检测非法军事活动或越境装备 |
| **AI辅助决策** | 为指挥系统提供目标识别与分类支持 |

---

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8e78035347bd47abb8a99357dacdcb0b.png)
，适用于国防、安防、智能监控等场景。该数据集包含 **1700 张无人机图像 + YOLO 格式标注 + 7 类军事目标**，使用 **YOLOv8** 进行训练和部署。

---

## ✅ 一、数据集结构与 `data.yaml` 配置

### 1. 博主推荐目录结构

```
military_dataset/
├── images/
│   ├── train/      # 1360 张 (80%)
│   └── val/        # 340 张 (20%)
├── labels/
│   ├── train/      # 对应 .txt 标注文件
│   └── val/
└── data.yaml       # 数据集配置文件
```

> 📌 数据划分建议：8:2（训练:验证），不设测试集可后续用 `val` 评估。

---

### 2. 创建 `data.yaml`

```yaml
# data.yaml
train: ./military_dataset/images/train
val: ./military_dataset/images/val

# 类别数量
nc: 7

# 类别名称（按索引顺序）
names:
  - Artillery         # 火炮
  - Missile           # 导弹
  - Radar             # 雷达
  - M_Rocket_Launcher # 多管火箭发射器
  - Soldier           # 士兵
  - Tank              # 坦克
  - Vehicle           # 车辆
```

> ⚠️ 注意：
> - 所有 `.txt` 文件必须与图像同名，格式为 YOLO：`class_id x_center y_center w h`（归一化到 0~1）
> - 类名中空格替换为下划线（如 `M_Rocket_Launcher`），避免路径/打印问题

---

## ✅ 二、环境准备（推荐使用 Anaconda）

```bash
# 创建虚拟环境
conda create -n military_det python=3.9
conda activate military_det

# 安装依赖
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install ultralytics opencv-python matplotlib tqdm

# 验证CUDA
python -c "import torch; print(torch.cuda.is_available())"  # 应输出 True
```

---

## ✅ 三、完整训练代码（YOLOv8）

```python
from ultralytics import YOLO
import torch

# 设置设备
device = 'cuda' if torch.cuda.is_available() else 'cpu'
print(f"Using device: {device}")

# 加载预训练模型（推荐 yolov8m 或 yolov8l 提升小目标检测）
model = YOLO('yolov8m.pt')  # 可选: yolov8s.pt, yolov8l.pt

# 开始训练
results = model.train(
    data='military_dataset/data.yaml',   # 数据配置文件
    imgsz=640,                           # 输入尺寸（无人机图可尝试 800 或 1024）
    epochs=200,                          # 训练轮数（小数据集建议多训）
    batch=16,                            # 批次大小（根据显存调整）
    name='yolov8m_military',
    project='runs/military',
    device=device,
    workers=8,                           # 数据加载线程
    optimizer='AdamW',                   # 更稳定优化器
    lr0=0.001,                           # 初始学习率
    momentum=0.937,
    weight_decay=0.0005,
    patience=40,                         # 早停：40轮无提升则停止
    save_period=10,                      # 每10轮保存一次
    exist_ok=True,
    augment=True,                        # 启用Mosaic、HSV增强
    close_mosaic=30,                     # 最后30轮关闭Mosaic
    amp=True,                            # 混合精度训练
    val=True                             # 每轮验证
)

print("✅ 军事目标检测模型训练完成！")
```

---

## ✅ 四、关键训练参数说明（针对无人机小目标）

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `imgsz` | `640` 或 `800` | 小目标建议 `800` |
| `batch` | `8~16` | 显存允许下越大越好 |
| `epochs` | `150~250` | 小数据集需充分训练 |
| `optimizer` | `AdamW` | 比SGD更稳定 |
| `lr0` | `0.001` | 初始学习率 |
| `augment` | `True` | Mosaic增强对小目标有效 |
| `close_mosaic` | `30` | 后期关闭提升稳定性 |
| `patience` | `30~50` | 小数据集波动大，耐心值设高 |

---

## ✅ 五、模型验证（评估性能）

```python
from ultralytics import YOLO

# 加载最佳模型
model = YOLO('runs/military/yolov8m_military/weights/best.pt')

# 在验证集上评估
metrics = model.val(
    data='military_dataset/data.yaml',
    split='val',
    batch=16,
    imgsz=640,
    device='cuda',
    project='val_results',
    name='military_val',
    save_json=True  # 生成COCO格式结果
)

# 输出关键指标
print(f"mAP@0.5:       {metrics.box.map:.4f}")
print(f"mAP@0.5:0.95:  {metrics.box.map50_95:.4f}")
print(f"Precision:     {metrics.box.precision:.4f}")
print(f"Recall:        {metrics.box.recall:.4f}")
print(f"F1 Score:      {metrics.box.f1.mean():.4f}")
print(f"FPS:           {metrics.speed['inference']:.2f}")
```

---

## ✅ 六、推理代码（单图、视频、摄像头）

### 1. 单张图像推理

```python
# 单图推理
results = model.predict(
    source='test_military.jpg',
    conf=0.3,
    iou=0.5,
    show=False,
    save=True,
    project='inference_output',
    name='demo',
    retina_masks=True
)

# 可视化结果
for r in results:
    im_array = r.plot()
    im = im_array[:, :, ::-1]  # BGR to RGB
    cv2.imshow('Military Detection', im)
    cv2.waitKey(0)
cv2.destroyAllWindows()
```

### 2. 视频或实时摄像头推理

```python
# 视频文件
model.predict(source='drone_video.mp4', show=True, save=True, project='video_output')

# 无人机实时流（RTSP）
# model.predict(source='rtsp://admin:password@192.168.1.100:554/stream', show=True)

# 本地摄像头
model.predict(source=0, show=True, conf=0.4)
```

### 3. 批量图像推理

```python
model.predict(
    source='military_dataset/images/val',
    save=True,
    project='batch_infer',
    name='val_results'
)
```

---

## ✅ 七、模型导出（用于部署）

```python
# 导出为 ONNX（通用部署）
model.export(format='onnx', dynamic=True, opset=13)

# 导出为 TensorRT（NVIDIA GPU 高性能）
# model.export(format='engine', device=0)

# 导出为 TorchScript
model.export(format='torchscript')
```

---

## ✅ 八、可视化训练过程

训练过程中自动生成：

- `results.png`：loss、mAP、precision、recall 曲线
- `confusion_matrix.png`：各类别混淆情况
- `val_batch*.jpg`：验证集预测示例图
- `weights/best.pt`：最佳权重

使用 **TensorBoard** 查看：

```bash
tensorboard --logdir runs/military
```

---

## ✅ 九、训练建议（针对无人机军事目标）

| 问题 | 建议 |
|------|------|
| 目标小（士兵、火炮） | 使用 `imgsz=800` + `yolov8l` |
| 背景复杂（丛林、沙漠） | 启用 `hsv_h=0.015, hsv_s=0.7, hsv_v=0.4` |
| 类间相似（车辆 vs 坦克） | 增加 `epochs`，使用大模型 |
| 显存不足 | 使用 `yolov8s` + `batch=8` |
| 需要高召回 | 降低 `conf` 阈值（如 0.25） |

---

## ✅ 十、补充脚本（自动划分数据集）

如果你的数据还未划分，可用以下脚本自动划分 `train:val = 8:2`：

```python
# split_dataset.py
import os
import random
import shutil
from pathlib import Path

def split_dataset(image_dir, label_dir, output_dir, train_ratio=0.8):
    image_dir = Path(image_dir)
    label_dir = Path(label_dir)
    output_dir = Path(output_dir)

    images = list(image_dir.glob("*.jpg")) + list(image_dir.glob("*.png"))
    random.shuffle(images)

    train_size = int(len(images) * train_ratio)
    train_images = images[:train_size]
    val_images = images[train_size:]

    # 创建目录
    (output_dir / 'images' / 'train').mkdir(parents=True, exist_ok=True)
    (output_dir / 'images' / 'val').mkdir(parents=True, exist_ok=True)
    (output_dir / 'labels' / 'train').mkdir(parents=True, exist_ok=True)
    (output_dir / 'labels' / 'val').mkdir(parents=True, exist_ok=True)

    for img in train_images:
        shutil.copy(img, output_dir / 'images' / 'train' / img.name)
        label = label_dir / f"{img.stem}.txt"
        if label.exists():
            shutil.copy(label, output_dir / 'labels' / 'train' / label.name)

    for img in val_images:
        shutil.copy(img, output_dir / 'images' / 'val' / img.name)
        label = label_dir / f"{img.stem}.txt"
        if label.exists():
            shutil.copy(label, output_dir / 'labels' / 'val' / label.name)

    print(f"✅ 划分完成：训练集 {len(train_images)}，验证集 {len(val_images)}")

# 使用
split_dataset(
    image_dir='raw_images/',
    label_dir='raw_labels/',
    output_dir='military_dataset/'
)
```


