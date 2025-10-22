# 调色 LUT 使用说明

## 文件信息
- **文件名**：`warm_cool_grade.cube`
- **大小**：3D LUT，尺寸 17³
- **目标效果**：
  - 提升暖金区域的亮度与饱和度；
  - 冷色背景轻微偏向青蓝，增加空气感；
  - 中间调略微压暗，突出体积光。

## 适用场景
- 封面主文件（PSD/AI）中的 `08_ADJUSTMENTS` 组。
- 视频/动态延伸内容中亦可使用，确保素材在 sRGB 空间下。

## 使用步骤（Photoshop）
1. 打开 `调整图层` → `颜色查找`（Color Lookup）。
2. 选择 `加载 3D LUT...`。
3. 导入 `/luts/warm_cool_grade.cube`。
4. 调整图层不透明度至 65–75%，视画面冷暖平衡微调。
5. 如暖金区域过曝，可为 LUT 图层添加蒙版，使用软笔刷 10–20% 不透明度擦除局部。

## 使用步骤（Premiere Pro / DaVinci Resolve）
1. 将 LUT 文件放入项目的 LUT 目录。
2. 在 Lumetri Color / Color Management 中加载该 LUT。
3. 建议置于基础色彩校正之后，锐化/颗粒之前。

## 调整建议
- 若画面整体偏暗，可在 LUT 之上添加曲线调整，稍微提升中间调。
- 若冷色区域偏灰，可在 LUT 下方增设 `Color Balance` 调整，增加蓝色阴影。
- LUT 仅作为风格基调，仍需根据插画实际色彩细化。

## 兼容性
- 文件符合 `.cube` 标准，可用于 Photoshop、Affinity Photo、Final Cut Pro、Resolve 等支持 3D LUT 的软件。
- 建议与 16-bit 深度文件配合使用，避免 banding。

## 版本与更新
- **版本号**：v1.0
- 若后续根据客户反馈需要调整色相或强度，可复制本 LUT 文件并在文件头部更新 `TITLE` 与版本号。
