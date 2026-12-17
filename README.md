# 渭南 3D 地形沙盘 · Weinan 3D Terrain Sandbox

**把一个地级市做成能转、能点、能看起伏的三维沙盘；换任何城市只要五分钟。**

Single-file WebGL 3D terrain sandbox for Chinese administrative divisions — real elevation, satellite basemap, clickable counties, star-field sky. No server, no build step, runs offline.

[**▶ 在线直接玩 Live Demo**](https://eturns123-crypto.github.io/weinan-3d-terrain-sandbox/WEINAN-3D-TERRAIN.html) · [换城市工具 Map Asset Tool](https://eturns123-crypto.github.io/weinan-3d-terrain-sandbox/MAP-ASSET-TOOL.html)

![渭南市三维地形沙盘](docs/preview-1.jpg)

![操作演示](docs/preview.gif)

## 是什么

- **成品沙盘**：渭南市 11 个县区，562 点真实市界轮廓，高程按灰度图真实起伏，不是贴平面的假 3D
- **换城市工具**：上传高程图 + 卫星底图 + 行政区 GeoJSON，五分钟生成一份属于你所在城市的沙盘

两个都是**单个 HTML 文件**，双击就跑，可以拷进 U 盘、塞进汇报材料、离线演示。

## 功能

| 控制项 | 说明 |
| --- | --- |
| 垂直起伏 | 地形高度倍率，0.5×–1.5× 实时可调 |
| 土壤厚度 | 地图侧壁挤出厚度，即"切面"高度 |
| 地图描边 | 轮廓描边宽度与颜色，5 种预设 |
| 轮廓扫光 | 沿边界流动的光带，宽度／速度可调 |
| 光照 | 强度与方位角 |
| 云层 | 贴地雾气浓度与流速 |
| 背景 | 透明／深色，暗色可调透明度 |

![控制面板](docs/preview-2.jpg)

其余交互：点击县区橙色高亮，悬停显示市／县名称标签，旋转、正北俯视、复位三档视角，星空／经纬网格天幕可整体关闭。

## 换城市怎么用

![换城市工具](docs/preview-3.jpg)

1. 上传高程图（灰度 PNG，白高黑低）与卫星底图
2. 「导入边界」选一份行政区 GeoJSON（阿里 DataV：`https://geo.datav.aliyun.com/areas_v3/bound/{adcode}_full.json`）
3. 逐个区县上传高亮选中图（可选，不上传则沿用底图）
4. 「确认替换」→ 生成新的沙盘 HTML，可在新标签打开或直接下载

工具只产出**新文件**，永远不会改动原始沙盘。

## 技术要点

- 纯前端单文件：Three.js + Canvas，无构建、无后端、可离线
- 行政区蒙版由 GeoJSON 栅格化生成；整体轮廓由像素追踪后重采样为 562 点
- 蒙版坐标系自动贴合上传底图的实际取景，避免 GeoJSON 满铺与底图留白不一致造成的错位
- 标签锚点跟随蒙版重心，换省市后名称不飘

## License

[PolyForm Noncommercial License 1.0.0](LICENSE) — **free for personal study, hobby projects, schools, charities and public institutions. Commercial use is not granted by this license.**

> 免费：个人学习、研究、爱好项目；学校、公益组织、公立科研／卫健／环保机构、政府单位使用；保留 `LICENSE` 与版权声明即可分发副本。
>
> **商业使用需授权：4.99 元 / 份 / 项目**（公司业务、给客户做方案投标、接单交付、打包进产品或课程出售等）。一份授权对应一个项目，同一项目改多少次都算一份，不按人头收费。购买：在本仓库开一个标题含「商业授权」的 Issue，或私信 [@eturns123-crypto](https://github.com/eturns123-crypto)。

## 素材说明

成品内置渲染所需的高程与卫星影像纹理，影像权利归原始权利人（公开地理数据平台／影像提供方）。本仓库授权范围只覆盖代码与渲染实现，不含第三方影像的转授权。

## 版权

Copyright (c) 2026 章军锋 (eturns123-crypto) · Required Notice: Copyright 2026 章军锋 (https://github.com/eturns123-crypto)
