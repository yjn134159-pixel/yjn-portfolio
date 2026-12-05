# 一个爱好科技的人

一个零依赖的单页个人主页，纯 HTML + CSS + 原生 JS，部署在 GitHub Pages。

## 在线预览

https://yjn134159-pixel.github.io/yjn-portfolio/

## 特性

- 单文件实现，无框架、无外部依赖、无 CDN，断网也能跑
- 深色玻璃拟态 + 极光光晕背景
- 滚动渐显动画（IntersectionObserver）
- 完整响应式，手机 / 平板 / 桌面自适应
- 页面不含任何真实姓名、住址、单位、电话等个人信息

## 本地运行

直接双击 `index.html`，或者：

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

## 自定义

所有内容都在 `index.html` 里，改文字直接搜关键字：

- 首屏标语：`<h1>` 下方的 `.sub`
- 技能标签：`.tags` 里的 `<span class="tag">`
- 经历：`.tl` 里的 `.item`
- 联系方式：`.contact` 里的 `.cl`
- 主题色：文件顶部 `:root` 里的 `--cyan` / `--violet`

## 部署

仓库 `main` 分支根目录即为站点根目录，GitHub Pages 已开启（Source: main / root），
每次 push 后约 1 分钟自动更新。