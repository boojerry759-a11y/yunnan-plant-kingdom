# 植物王国 · 云南 / Yunnan Plant Kingdom

16 州市珍稀植物与生态交互地图：Q 版黏土沙盘 3D 地图、三层植物生长动画（总览随机轮播 / 单击波浪长满 / 专属视图由低到高）、24 小时日光月光、代表植物·花卉·自然风光真实对应，详情含真实照片图廊。

An interactive 3D map of Yunnan's 16 prefectures, celebrating its rare plants and ecology.

## 在线体验 / Live

https://yunnan-zhiwu.vercel.app

## 本地运行 / Run locally

纯静态站点，无构建步骤：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

注：照片资产（assets/）为二进制图片，未包含在本仓库文本快照中；在线版可完整查看。照片来自 Wikimedia Commons 等开放授权图库，作者与授权标注见站内图注。

## 技术 / Tech

Three.js 程序化 3D、真实州市边界挤出、PWA（可添加到手机主屏幕）、桌面/移动端自适应。

## 数据与图片 / Data & Photos

- 州市边界：阿里云 DataV GeoAtlas（示意地图，非标准地图）
- 人口：2020 年第七次全国人口普查；面积：第二次全国土地调查
- 照片：Wikimedia Commons / iNaturalist 开放授权，逐张标注作者与授权

## 许可证 / License

代码 MIT License（见 LICENSE）。照片遵循各自的 CC 授权。
