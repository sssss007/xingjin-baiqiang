# 星烬白蔷 · 星尘花语

一束由星屑凝成的 3D 粒子花束，一个可以直接打开、也可以直接分享的互动网页。

全部 HTML、CSS 与 JavaScript 都内嵌在单个 `index.html` 中，不依赖外部图片、模型或接口；配乐由 Web Audio API 实时生成。

## 在线体验

**https://sssss007.github.io/xingjin-baiqiang/**

打开后轻触屏幕唤醒星尘，建议佩戴耳机。每次打开会随机呈现一束花：

- **星烬白蔷** —— 冰蓝与香槟金的三维粒子白蔷薇
- **星野碎蓝** —— 被萤火点亮的蓝野花
- **月下白玫** —— 月光与花瓣凝成的白玫瑰
- **霜蓝百合** —— 星霜里盛放的蓝百合

## 交互与快捷键

| 操作 | 效果 |
| --- | --- |
| `空格` | 暂停 / 继续动画 |
| `R` | 星尘重新汇聚 |
| `G` | 换一束花 |
| `M` | 音乐开 / 关 |
| `F` | 全屏 |
| `H` | 打开 / 关闭操作指南 |
| 轻触画面 | 触碰星尘，留下一声清音 |
| 开屏时轻点金菱纹三下 | 唤出操作指南 |

右上角还可以切换画质、重新汇聚、暂停动画和进入全屏。

### 指定花束

在网址后加上参数即可固定花束，不必等待随机抽选：

- `?study=wild`（别名 `spray`）：星野碎蓝
- `?study=rosegarden`（别名 `rose`）：月下白玫
- `?study=lilygarden`（别名 `lily`）：霜蓝百合

例如：`https://sssss007.github.io/xingjin-baiqiang/?study=lilygarden`

## 本地预览

无需构建。直接双击 `index.html` 即可预览，或在该目录启动一个静态文件服务：

```bash
python -m http.server 8000
```

然后打开 `http://localhost:8000/`。

## 部署

仓库使用 GitHub Pages 从 `main` 分支根目录发布，`.nojekyll` 用于跳过 Jekyll 处理。更新 `index.html` 并推送到 `main` 后，页面会自动重新发布。

## 技术说明

- WebGL / Three.js 粒子渲染（Three.js 已内嵌，遵循其文件头部附带的 MIT 许可证声明）
- 2D Canvas 浮尘、光影与氛围叠加
- Web Audio API 程序化配乐与音频可视化
- 响应式布局，适配桌面与移动端

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 完整单文件网页，与原始作品内容一致 |
| `.nojekyll` | 跳过 GitHub Pages 的 Jekyll 构建 |
| `README.md` | 项目说明与使用方式 |
