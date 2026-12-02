# fun-museum · 博物之境

中国博物馆导航静态网站：收录全国 13,500+ 家博物馆，支持地区/省份筛选、搜索、分页浏览与详情展示。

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
