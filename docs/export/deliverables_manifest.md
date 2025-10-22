# 导出清单与命名规范

| 类别 | 文件名示例 | 尺寸 / 规格 | 色彩模式 | 说明 |
| --- | --- | --- | --- | --- |
| 源文件 | `mimang_A_master.psd` | 3000 × 3000 px, 300 dpi | RGB (sRGB) | 情绪特写版，包含完整图层结构；
| 源文件 | `mimang_B_master.psd` | 3000 × 3000 px, 300 dpi | RGB (sRGB) | 苍茫远景版；
| 源文件 | `mimang_A_master.ai` | 3000 × 3000 px, 300 dpi | RGB (sRGB) | 可选，含矢量排版与标注；
| 源文件 | `mimang_B_master.ai` | 3000 × 3000 px, 300 dpi | RGB (sRGB) | 可选矢量版；
| CMYK 印刷版 | `mimang_A_print_cmyk.tif` | 3035 × 3035 px (含 3 mm 出血) | CMYK (FOGRA39) | 16-bit TIFF，保留裁切线；
| CMYK 印刷版 | `mimang_B_print_cmyk.tif` | 3035 × 3035 px | CMYK (FOGRA39) | 同上；
| 数字版（带字） | `mimang_A_title_3000.png` | 3000 × 3000 px | RGB (sRGB) | 透明背景/纯色背景均可，PNG 24；
| 数字版（带字） | `mimang_B_title_3000.png` | 3000 × 3000 px | RGB (sRGB) | PNG 24；
| 数字版（无字） | `mimang_A_visual_3000.png` | 3000 × 3000 px | RGB (sRGB) | 纯视觉版；
| 数字版（无字） | `mimang_B_visual_3000.png` | 3000 × 3000 px | RGB (sRGB) | 纯视觉版；
| 缩小版 | `mimang_A_title_1500.jpg` | 1500 × 1500 px | RGB (sRGB) | 品质 10 JPG；
| 缩小版 | `mimang_A_title_600.jpg` | 600 × 600 px | RGB (sRGB) | 品质 10 JPG；
| 缩小版 | `mimang_B_title_1500.jpg` | 1500 × 1500 px | RGB (sRGB) | JPG；
| 缩小版 | `mimang_B_title_600.jpg` | 600 × 600 px | RGB (sRGB) | JPG；
| 社媒横幅 | `mimang_banner_3000x1200.png` | 3000 × 1200 px | RGB (sRGB) | 将暖金焦点置于左 1/3，右侧用于文案；
| 圆裁切预览 | `mimang_circle_preview.png` | 3000 × 3000 px | RGB (sRGB) | 叠加安全区参考；
| LUT | `warm_cool_grade.cube` | 3D LUT (17³) | — | 放于 `/luts` 文件夹；
| 色板 | `color_palette.hex.json` | HEX 列表 | — | 详见色板文档；
| 字体与授权 | `fonts_license/` | 文本文档 | — | 包含字体授权与下载链接；
| 使用手册 | `usage_manual.pdf` | A4 或 Letter | — | 导出说明、最小尺寸、适配建议；

## 额外说明
- 所有 PNG/JPG 导出需开启 `08_ADJUSTMENTS` 组，但关闭 `09_EXPORT_HELPERS`。
- CMYK 文件转换后需校对暖金焦点的灰平衡，必要时手动调节通道保持亮度。
- 横幅构图需确保暖金小火仍位于安全区，并保留 15% 右侧空间用于平台文案。
- 若提供可编辑的 Illustrator 模板，需包含文字样式、栅格线与安全区标注。
