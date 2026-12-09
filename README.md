# 400gs · 400电话销售服务网站

基于 Astro 构建的 400 电话销售服务企业官网（静态站点），部署于 GitHub Pages。

## 页面结构

| 路径 | 页面 | 说明 |
| ---- | ---- | ---- |
| `/` | 首页 | 400电话服务介绍、核心数据、服务特性 |
| `/pricing/` | 套餐价格 | 三档套餐（体验/成长/旗舰）与计费说明 |
| `/advantages/` | 电话销售优势 | 四大优势、自建 vs 外包对比 |
| `/cases/` | 客户案例 | 分行业案例与评价 |
| `/faq/` | 常见问题 | 开通条件、计费、合规等 FAQ |
| `/contact/` | 联系我们 | 联系方式 + 需求表单（前端交互演示） |

## 本地开发

```bash
npm install
npm run dev      # 开发预览 http://localhost:4321
npm run build    # 构建静态产物到 dist/
npm run preview  # 本地预览构建产物
```

## 部署

GitHub Pages 从 `main` 分支根目录直接发布 `dist/` 构建产物：

```bash
npm run build
cd dist
git init && git add -A && git commit -m "deploy"
git push --force https://github.com/mfujun2025/400gs.git main
```

## 技术要点

- Astro `output: 'static'`，无客户端框架依赖，构建产物为纯静态 HTML/CSS
- 响应式布局：960px / 640px 两档断点，移动端折叠导航
- SEO：每页独立 title/description/canonical/OG 标签，robots.txt + sitemap.xml
- 表单为前端交互演示，无后端提交
