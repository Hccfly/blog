# 技术选型：为什么选 MediaPipe Pose 而不是 MoveNet

> 发布日期：2026-08-03
>
> 原文链接：https://github.com/Hccfly/mediapipe-vs-movenet
>
> 面向桌面坐姿检测场景的轻量级姿态估计框架对比

## 背景

最近在做一个智能台灯项目——通过摄像头检测用户的坐姿（驼背、头前伸、高低肩），然后自动调节灯光来提醒。第一步就是选一个姿态估计（Pose Estimation）框架。

市面上两个主流的轻量级方案都来自 Google：**MediaPipe Pose** 和 **MoveNet**。经过一周的调研和实测，最终选了 MediaPipe。这篇文章记录选型过程。

---

## 快速概览

### MediaPipe Pose Landmarker

Google MediaPipe 团队出品，属于 MediaPipe Solutions 套件的一部分。底层模型是 BlazePose（CVPR 2020），支持 **33 个 3D 关键点**（含面部 11 点、手部 4 点、足部 6 点），提供 Python / JavaScript / iOS / Android 四端统一的 Tasks API。

```text
模型规格（Lite 版）：
- 输入：224×224 RGB
- 输出：33 个关键点（x, y, z, visibility）
- 大小：5.2 MB
- 延迟：~15ms（MacBook M1 CPU）
- 论文：arXiv:2006.10204
```

### MoveNet

Google Research 团队 2021 年通过 TensorFlow Blog 发布，定位是"超快、超轻的姿态估计"。只检测 **17 个 COCO 关键点**，分 Lightning（速度优先）和 Thunder（精度优先）两个版本。通过 TensorFlow Hub 或 TF.js 部署。

```text
模型规格（Lightning / Thunder）：
- 输入：192×192 RGB
- 输出：17 个关键点（y, x, confidence）
- 大小：2.9 MB（INT8）/ 7.1 MB
- 延迟：52ms / 100ms（Pixel 5 CPU）
- 论文：无，仅 TF Blog
```

---

## 对比

| 维度 | MediaPipe Pose | MoveNet |
|---|---|---|
| 关键点数 | **33**（含面部、手部） | 17（仅 COCO 躯干） |
| 3D 坐标 | ✅ 世界坐标系 (x, y, z) | ❌ 仅 2D (y, x) |
| 部署方式 | MediaPipe Tasks (Python/JS/iOS/Android) | TF Hub / TF.js / TFLite |
| 模型大小 | Lite: 5.2MB | Lightning: 2.9MB (INT8) |
| 学术论文 | ✅ CVPR 2020 (BlazePose) | ❌ 仅 TF Blog (2021) |
| 维护状态 | Google 持续更新 | 2021 年后基本停更 |
| 生态 | 姿态 + 手势 + 面部网格统一框架 | 仅姿态估计 |
| CPU 推理速度 | ~15ms (M1), ~60ms (树莓派 4) | 52ms (Pixel 5), 251ms (树莓派 4) |
| 精度 | 官方未公布单一人体 mAP | Lightning 57.4 / Thunder 68.9 (COCO) |

---

## 为什么选了 MediaPipe

### 1. 33 > 17：关键点数量直接决定特征质量

我们的场景判定依赖这些特征：

| 我们需要 | 所需关键点 | MoveNet 能做吗 |
|---|---|---|
| 颈部前倾角度 | 耳朵 + 肩膀 | ⚠️ 可以但不精确 |
| 驼背评分（肩髋 Z 差） | 肩 + 髋的 3D Z 轴 | ❌ 无 Z 轴 |
| 高低肩（Y 轴偏差） | 左右肩的 3D 坐标 | ⚠️ 2D Y 差在侧视角不准确 |
| 视线高度 | 鼻尖 + 眼睛 | ❌ MoveNet 无面部点 |
| 躯干后仰（休息检测） | 肩髋连线角度 | ⚠️ 2D 角度在斜视角歧义大 |

不是 MoveNet 做得不好——它本来就不是为"精细坐姿分析"设计的。17 个关键点对健身、舞蹈、瑜伽场景够用，但对桌面坐姿检测（需要面部细节和 3D 空间关系）是直接降级。

### 2. 3D Z 轴是杀手功能

驼背评分的核心公式是 `shoulder_z - hip_z`——肩部和髋部的 3D 世界坐标 Z 轴差值。这个值直接反映了"身体前倾了多少"。

MoveNet 没有 Z 轴。用 2D 坐标做同样的事需要额外的几何估算（比如用肩宽做归一化参考），误差大得多，尤其在摄像头侧装时。

MediaPipe 的 BlazePose 在训练时就引入了 3D 标注数据，输出的世界坐标虽然不是毫米级精确，但相对关系（谁在前谁在后）是可靠的——对于坐姿分级来说足够用了。

### 3. 论文引用是硬需求

这是一个需要写结题报告、可能投稿论文的项目。技术选型需要有可引用的学术来源。

- MediaPipe：CVPR 2020 Workshop paper (Bazarevsky et al.) + arXiv preprint，Google Scholar 上 2000+ 引用
- MoveNet：两篇 TensorFlow Blog（2021.05 发布篇 + 2021.08 Lightning 篇），无法作为学术引用

写论文时写"我们使用 MediaPipe Pose Landmarker[1]"和"我们使用 MoveNet(Google Blog, 2021)"，分量完全不同。

### 4. 持续维护 vs 停更

MediaPipe 在 2023 年发布了 MediaPipe Solutions 重构，统一了 Tasks API，Python 包 `mediapipe` 在 PyPI 上月均下载 200 万+。

MoveNet 自 2021 年 8 月发布 Lightning 版本后就没有实质更新。TF Hub 上的模型页面甚至提示"建议考虑使用 MediaPipe 或 BlazePose 作为替代"。

对于一个要维护至少半年的项目，选择一个还在持续更新的框架是基本安全考量。

### 5. 生态统一

MediaPipe 的姿态 (33点)、手势 (21点×2)、面部网格 (468点) 共享同一套推理管线。如果后续要给台灯加上"手势控制调光"或"面部朝向判断"，不需要引入新框架。

MoveNet 只有姿态，扩展意味着引入第二个框架，增加依赖复杂度和 OTA 固件体积。

---

## 诚实说：MoveNet 也有优势

选型不能只说好话。MoveNet 有几个方面确实优于 MediaPipe：

**更小更快**。Lightning INT8 量化后仅 2.9MB，在手机 CPU 上 52ms。如果只需要"判断有没有人 + 大概什么姿势"，MoveNet Lightning 是更好的选择——更省电、更省带宽。

**更适合边缘部署**。TFLite 对 ESP32-S3（Xtensa LX7）有官方算子支持，MoveNet 理论上可以在 ESP32-S3 上跑（虽然实际帧率不会超过 2-3 FPS）。MediaPipe 的模型格式在微控制器上部署则复杂得多。

**TensorFlow.js 体验极好**。如果做纯浏览器 Demo（不用服务器、不用 APP），只需 `<script>` 标签引入 TF.js + MoveNet 模型 URL，几行 JS 就能跑。MediaPipe 的 JS API 虽然也有，但体积大得多。

**但回到我们的场景**：我们需要精确的 3D 坐姿分析、需要论文引用、需要长期维护——MoveNet 的优势不在我们的约束条件内。

---

## 结论

> **选型不是选"哪个更好"，而是选"哪个更适合你的约束"。**

MediaPipe 的 33 个 3D 关键点 + 学术论文 + 持续维护，是桌面坐姿分析场景的合理选择。

MoveNet 如果只需要基础的人体检测、需要极致轻量、或者做纯浏览器 Demo，仍然是优秀方案。

附带收益：这个选型调研本身在面试时可以直接用来回答"你做过技术选型吗？怎么做的？"——把上面的对比表亮出来，比口头解释有说服力得多。

---

## 参考

- [BlazePose: On-device Real-time Body Pose Tracking](https://arxiv.org/abs/2006.10204) (CVPR 2020 Workshop)
- [Next-Generation Pose Detection with MoveNet and TensorFlow.js](https://blog.tensorflow.org/2021/05/next-generation-pose-detection-with-movenet-and-tensorflowjs.html) (TF Blog, 2021.05)
- [MoveNet: Ultra Fast and Accurate Pose Detection](https://blog.tensorflow.org/2021/08/movenet-ultra-fast-and-accurate-pose-detection.html) (TF Blog, 2021.08)
- [MediaPipe Pose Landmarker Guide](https://developers.google.com/mediapipe/solutions/vision/pose_landmarker)

---

*2026.08 · 胡楚晨 · 百步梯智能台灯项目技术选型记录*
