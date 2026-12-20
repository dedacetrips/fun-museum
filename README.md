# 趣博物馆 · FUN MUSEUM

中国博物馆导航静态网站：收录全国 13,500+ 家博物馆，支持地区/省份筛选、搜索、分页浏览与详情展示。

品牌：中文「趣博物馆」，英文「FUN MUSEUM」；Logo 为单环三段粗弧 + 横线圆点 + FUN/MUSEUM 英文的金色徽标，参考 FIFA Museum 的圆弧环形式（`logo.svg` 完整版，`favicon.svg` 简化版）。

## 结构

- `index.html` — 单页应用主文件
- `data/first.json` — 国家一级博物馆精选表（首屏默认加载，约 365KB）
- `data/index.json` — 省份数据索引（含大区归属与数量）
- `data/{省份}.json` — 按省份拆分的博物馆数据（按需加载）

## 本地运行

```bash
python3 -m http.server 8080
# 访问 http://localhost:8080
```

## 部署（GitHub Pages）

仓库 Settings → Pages → Source 选择 `main` 分支根目录即可，无需构建。
