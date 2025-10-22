# PSD / AI 源文件结构规范

## 基本信息
- **画布尺寸**：3000 × 3000 px，分辨率 300 dpi。
- **色彩模式**：
  - 主制作文件：RGB (sRGB IEC61966-2.1)；
  - 印刷输出：复制文档转为 CMYK (FOGRA39)，保留 3 mm 出血。
- **网格参考**：
  - 主要参考线：每 500 px；
  - 圆裁切参考：半径 1350 px 圆形栅格。

## 图层分组
```
01_REFERENCE
  ├─ 01_ColorPalette (取色样本)
  ├─ 02_CompositionSketch (构图草图)
02_BACKGROUND
  ├─ 01_GradientBase
  ├─ 02_StructureTextures
  ├─ 03_AtmosphericFog
03_ENVIRONMENT_ELEMENTS
  ├─ 01_Ruins
  ├─ 02_Clouds
  ├─ 03_WaterReflection
04_CHARACTER
  ├─ 01_BasePaint
  ├─ 02_LightingHighlights
  ├─ 03_DetailPass
05_SYMBOLIC_ELEMENTS
  ├─ 01_FlameOrSprout
  ├─ 02_CrackPatterns
06_FX_OVERLAYS
  ├─ 01_VolumeLight
  ├─ 02_DustParticles
  ├─ 03_GrainAndPaperTexture
07_TYPOGRAPHY
  ├─ 01_Title_H (横排)
  ├─ 02_Title_V (竖排)
  ├─ 03_ArtistName
  ├─ 04_Metadata (如版权、Logo)
08_ADJUSTMENTS
  ├─ 01_ColorBalance
  ├─ 02_Curves
  ├─ 03_LUT (引用 warm_cool_grade)
09_EXPORT_HELPERS
  ├─ 01_CircleSafeZone (仅预览，不导出)
  ├─ 02_120pxThumbnail (缩略图检查)
```

## 命名约定
- 图层命名采用 `序号_描述` 格式，如 `03_WaterReflection_Base`。
- 智能对象命名以 `SO_` 开头，例如 `SO_Title_Treatment`。
- 所有导入纹理与参考图层需放置于 `01_REFERENCE` 并标注来源。

## 智能对象与格式
- 人物主体建议封装为智能对象，方便在 A/B 方案间共享基础绘制。
- 暖金火光可使用矢量形状 + 高斯模糊，以便后续调整。
- 体积光与颗粒层保持独立，方便针对不同输出做强度微调。

## 样式与注解
- 在图层备注（或图层名末尾用 `@` 标记）注明质感叠加方式，如 `03_GrainOverlay @ Overlay 25%`。
- 将 LUT 应用于调整图层，命名为 `08_ADJUSTMENTS/03_LUT_warm_cool_grade`。

## 导出准备
- `09_EXPORT_HELPERS` 组在最终导出前关闭可见性。
- CMYK 版需复制文档后再转换色彩模式，避免破坏原始 RGB 文件。
- 导出命名规范详见 [`../export/deliverables_manifest.md`](../export/deliverables_manifest.md)。

## 素材版权记录
- 维护 `assets_license_log.txt`（可放于交付压缩包中），记录：来源链接、授权类型、下载日期、用途。
- 自行绘制或扫描的纹理需备注“原创”。
