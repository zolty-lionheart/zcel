# zcel — 零碳智慧物流具身智能平台

吴中经开区零碳智慧物流园区的数字孪生演示，纯前端静态页面（Three.js r128 本地化，无外链、无构建步骤）。

**在线预览**：https://zolty-lionheart.github.io/zcel/

## 页面结构

| 页签 | 内容 |
| --- | --- |
| 园区总览 | 吴淞江科技园 3D 实景，约 55 栋建筑（含东南角 C 栋旋转 180° 的 ▯ 形总部组团、圆环内院） |
| 吴中保税区 | 独立 3D 场景，1.44 × 1.39 km，1.5 m/px，含万港仓库群、伟创力、天运广场、立讯、卡口、堆场与外围农田 |
| 分布式光伏 | 7 座屋顶电站热力图、24h 出力曲线、逆变器清单、分档图例 |
| 储能管理 | 24 舱 SOC 三维色标、充放电策略时段条、24h 功率与 SOC 双轴曲线、电池簇温度色标 |
| 其余页签 | 具身智能体、能耗、碳排、认证标准、数据集等 |

## 本地运行

直接双击打开 `zcel-demo.html` 即可（`vendor/` 必须与页面同目录）。

若浏览器对 `file://` 有限制，起个静态服务：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080/zcel-demo.html
```

URL 参数可直达指定页签，例如 `?view=bond` 进保税区、`?view=storage` 进储能。

## 技术要点

- Three.js r128 + OrbitControls，全部本地 `vendor/`，离线可用
- 多园区共用建模函数：`setFrame(s, ox, oy)` 切换米/像素比例与原点，`SINK` 实例池切换后统一烘焙 `InstancedMesh`
- 屋顶光伏用 `CanvasTexture` 平铺 + `PlaneGeometry` UV 缩放，避免逐排几何体在远景产生摩尔纹
- 总部组团位置/角度抽成 `HQ_CFG` 配置项，可直接改 `x / y / rot / scale`

## 目录

```
index.html               GitHub Pages 入口（转发到 zcel-demo.html）
zcel-demo.html           主页面，单文件（HTML + CSS + JS 约 5.7k 行）
zcel-demo-v1-cyber.html  早期赛博工业风版本，留档
vendor/                  three.min.js、OrbitControls.js
```
