# 期会 · 导航页

`houllun.github.io` 根域的入口页：一屏照片、一枚 Logo、一句箴言、三个入口，点进去是博客 `/qihui/`。

纯静态单文件，无框架、无构建、无后端；18 KB HTML + 一张背景图。

## 目录

| 路径 | 说明 |
|---|---|
| `index.html` | 结构、样式、脚本全部在这一个文件里 |
| `assets/logo.svg` | 品牌图形（顶栏 26px / 中间 94px，同一个文件） |
| `assets/img/bg.jpg` | 背景照片，`<link rel="preload">` 预加载 |
| `.nojekyll` | 关闭 Jekyll，Pages 按静态文件直接发布 |

```bash
cd home-nav && python -m http.server 8081   # http://127.0.0.1:8081/
```

`file://` 打开会丢掉两件事：天气请求（跨域）和 `localStorage` 主题持久化，所以预览请起服务器。

## 布局与断点

| 宽度 | 变化 |
|---|---|
| > 980px | 完整顶栏：品牌 + 天气条 + `关于` + 图标 |
| ≤ 980px | `.nav-inner` 间距 32 → 20px |
| ≤ 860px | 天气条隐藏，菜单按钮出现；`关于` 仍留在顶栏（抽屉不重复） |
| ≤ 560px | 边距 24 → 20px，`QIHUI` 隐去，Logo 94 → 80px，入口改 3 列网格（`max-width: 280px`） |

导航高度固定 `--nav-h: 56px`，顶部用 `padding-top: env(safe-area-inset-top)` 兼容刘海屏，页脚底部同理用 `safe-area-inset-bottom`。

## 顶栏为什么是无缝的

背景由两层构成：

1. `.bg > img` —— `position: fixed` + `object-fit: cover`；
2. `.bg::after` —— 纸色遮罩 `--veil` + `backdrop-filter: blur(5px)`，也就是「照片的那层雾」。

顶栏刻意**不给背景色**，只用 `backdrop-filter: blur(7px)` 比背景多 2px：

```css
.nav{ background: transparent; backdrop-filter: saturate(103%) blur(7px); }
```

原因在合成顺序：`backdrop-filter` 的着色叠加在**已经合成过的画面**上。若顶栏写成 `rgba(246,244,239,.78)`，实际是「遮罩 + 顶栏底色」两层白叠在一起，顶栏比下方亮一档，边缘必然出现硬线——这就是玻璃割裂的成因。去掉底色后，顶栏与照片的差别只剩 2px 模糊，视觉上连成一片。

照片浓度只由 `--veil` 一个变量控制（浅色 `.55`、深色 `.58`），改它顶栏与主体同步变化。

## 排版与对比度

- 标题、箴言、入口用衬线（`--serif`），导航与图标用无衬线（`--sans`），时间与英文小注用等宽（`--mono`）。三套字体栈全部落到系统字体，不加载任何 Web Font，首屏无字体闪动。
- 浅色下文字为实色墨（`#1b1a17`），**不加白色 text-shadow**：照片本身很亮，白色光晕会把字洗成灰雾；只有深色模式才用一层淡黑光晕压住高光。
- 时间用 `font-variant-numeric: tabular-nums`，每秒刷新时数字不跳宽度。
- 居中标题用 `text-indent` 补足 `letter-spacing` 在末字后留下的空隙。

## 交互与无障碍

- **主题**：`<head>` 内联脚本先读 `localStorage.yx-theme` 写入 `data-theme`，避免首屏闪白；键名与博客共用，跨站一致。按钮内同时放太阳与月亮两个 SVG，由 CSS 依 `data-theme` 切换 `display`，不做 DOM 替换，切换无重排。
- **抽屉**：菜单按钮维护 `aria-expanded` / `aria-controls`，抽屉维护 `aria-hidden`；打开时焦点进第一条链接并锁 `body` 滚动，关闭时焦点还给按钮；`Esc`、点遮罩、点链接都关闭；`matchMedia('(min-width: 861px)')` 命中时自动收起，避免拉宽窗口后抽屉卡在打开态。
- **动效**：过渡只作用于 `background / color / transform / opacity`（可合成属性），`prefers-reduced-motion` 下统一关闭。
- **焦点**：统一 `:focus-visible` 描边（陶土红），不写 `outline: none`。

## 数据

- **天气**：`api.open-meteo.com/v1/forecast?current=temperature_2m,weather_code`，固定温州 `27.9938, 120.6994`。结果按 30 分钟窗口缓存进 `localStorage.yx-now-weather`，命中缓存不发请求；请求失败静默降级；`weather_code` 不在映射表时该 `<span>` 为空并被 `:empty` 收起，不占位。
- **时间**：每秒更新 `HH:MM:SS`，抽屉底部顺带刷新日期与周几。

## 缓存与发布

这是 `<user>.github.io` 仓库，push 到 `main` 即触发 Pages 构建，几十秒后生效。GitHub 的 CDN 会短暂继续给旧版本，验证新内容要带查询串探测：

```bash
curl -s "https://houllun.github.io/?cb=$(date +%s)" | grep '朝闻道'
```

页面自身不发缓存头，浏览器沿用 CDN 策略；改完 HTML 强刷（Ctrl+Shift+R）最稳。

## 常见改动

| 想改什么 | 改哪里 |
|---|---|
| 换背景照片 | 替换 `assets/img/bg.jpg`，同时更新 `<link rel="preload">` 与 `img` 的宽高属性 |
| 照片更淡 / 更浓 | `:root` 的 `--veil`（顶栏自动跟随） |
| 换箴言 | `<p class="motto">` |
| 增减入口 | `.links` 内的 `<a>`；3 列网格在 ≤560px 生效，条数不必凑 3 的倍数 |
| 换配色 | `:root` 与 `:root[data-theme="dark"]` 两组令牌，与博客保持同一套 HEX |
