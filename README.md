# webview-image-longpress

> Mini Program web-view image long-press menu guard demo.

在线预览：https://aric-material.github.io/webview-image-longpress/

在**微信**中打开本页，分别长按两张图片做 A/B 对比：

| 分组 | 处理方式 | 预期表现 |
| --- | --- | --- |
| 对照组（蓝色） | 原生 `<img>`，无任何处理 | 弹出微信原生菜单：转发给朋友 / 收藏 / 保存图片 / 搜一搜 |
| 处理组（绿色） | CSS `pointer-events:none` + `-webkit-touch-callout:none`，JS 捕获阶段拦截 `contextmenu` | 不弹图片菜单；点击容器交互正常 |

微信内置浏览器与小程序 `web-view` 同为 WKWebView（iOS）/ X5（Android）内核，长按图片菜单行为一致，因此本页可直接在微信聊天链接或扫一扫中完成验证。

## 测试内容

1. **环境识别**：微信客户端 / 小程序 `web-view`（`__wxjs_environment`、UA `miniProgram`）、iOS / Android 版本、视口与 DPR、`wx.miniProgram` 桥。
2. **对照组图片**：原生 `<img>`，用于复现微信长按菜单。
3. **守卫组图片**：应用与 `@jswork/react-questkit` 全局修复一致的双保险方案，附点击计数证明交互未被阻断。
4. **事件日志**：记录 `touchstart` / `contextmenu` / `click` 的目标元素与 `defaultPrevented`，支持一键复制，便于真机排查。
5. **接入代码**：页面内可直接展开复制 CSS 与 JS 片段。

## 完整答题场景 A/B 对照页

基于 `@jswork/react-questkit` commit `a4028dd`（`fix(media): suppress WeChat long-press menu on quest media`）制作的两个**独立单文件**页面，除守卫逻辑外内容完全一致，适合直接放进小程序 `web-view` 做真机 A/B 对比：

| 页面 | 地址 | 说明 |
| --- | --- | --- |
| A · 未处理基线 | `https://aric-material.github.io/webview-image-longpress/questkit-before.html` | 原生 `<img>` / `<video>`，长按弹出微信原生菜单 |
| B · 已处理版 | `https://aric-material.github.io/webview-image-longpress/questkit-after.html` | 作用域内 `img/video` 关闭 `-webkit-touch-callout` 与 `user-select`，`img` 另加 `pointer-events:none`，根容器捕获阶段仅对 `IMG`/`VIDEO` 执行 `preventDefault()` |

两页均内嵌 PNG 图片与 MP4 视频（无外链资源），包含题干配图、带图选项（点击绑在父容器上，用于验证 `pointer-events:none` 不阻断点选）、视频、可选中文本与填空输入框，并附带生效样式自检、`contextmenu` 事件探针（显示 `target` 与 `defaultPrevented`）、模拟派发按钮和视频换源入口。文本与输入框的长按菜单在两版中均保留。

## 方案说明

微信小程序 `web-view` 组件**没有**关闭长按图片菜单的属性，微信 JSSDK 也没有对应接口，只能在 H5 / 库侧绕行：

- **CSS 主防线**：题目区 `img { pointer-events: none; -webkit-touch-callout: none; user-select: none; }`。`pointer-events:none` 让长按命中父容器，iOS WKWebView 与多数安卓 X5 不再把目标识别为图片；`-webkit-touch-callout` 关闭 iOS 系统长按菜单。题目图片的点击处理原本就绑在父级容器（选项卡、连线节点、视频舞台等）上，因此点选不受影响。
- **JS 兜底**：安卓 X5 个别版本无视 `pointer-events`，在捕获阶段对图片 / 视频的 `contextmenu` 执行 `preventDefault()`——X5 官方文档给出的前端禁用长按菜单方式正是取消该事件。只拦媒体元素，文本与 `input/textarea` 的长按选择、粘贴菜单保留。
- **局限与终极方案**：极少数旧版 X5 若仍弹菜单，可把图片改为 `background-image` 或在图片上覆盖透明遮罩（本 demo 未使用，以保留图片语义与可访问性）。视频本体不建议加 `pointer-events:none`，只关闭 callout，由 JS 兜底。

## 小程序 web-view 测试说明

GitHub Pages 项目站地址为 `https://aric-material.github.io/webview-image-longpress/`，可直接在**微信内置浏览器**中打开验证。若要放进小程序 `web-view`，需要在小程序后台配置业务域名，而 GitHub Pages 项目站无法在 `github.io` 域名根目录放置域名校验文件；此时可把 `dist/` 部署到自有 HTTPS 静态域名 / OSS，再配置为业务域名。

## 本地运行

```bash
npm run build   # src -> dist（纯静态拷贝，无依赖安装）
npx serve dist  # 或任意静态服务器；微信内测试需 HTTPS 地址
```

## 相关项目

- [webview-video-fullscreen](https://github.com/aric-material/webview-video-fullscreen)：小程序 web-view 视频全屏 API 兼容测试
- [img-preview](https://github.com/aric-material/img-preview)：`object-fit` 图片适配预览
