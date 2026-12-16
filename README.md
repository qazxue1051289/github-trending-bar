# GitHub Trending · GitHub 热门

[Metrix.Bar](https://metrix.bar/) 菜单栏 GitHub 热门仓库看板：菜单栏看
今日 Trending 第一名，点击看 Top 10 仓库的语言、总星数、简介和
本周期新增星数。可切换今日/本周、按语言过滤，点击仓库直达 GitHub。
刷新间隔可选（手动 / 1 / 6 / 12 / 24 小时，默认 6 小时），无需 token 和账号。

| 浅色 | 深色 |
| --- | --- |
| ![浅色预览](previews/preview-light.png) | ![深色预览](previews/preview-dark.png) |

- 菜单栏显示 `★ Decepticon`，即当前榜单第一名；悬停看仓库全名和
  新增 star 数，名字过长时截断显示。
- 面板列 Top 10：排名（前三橙色）、语言（带 GitHub 语言色点）、
  仓库全名、总 star、简介、本周期新增 star（`+1,689 ★`）。
- 点击仓库在浏览器打开 GitHub 页面。

**v1.0.4**：新图标（橙红底白上升箭头+星圆角方形）；刷新按钮加大；刷新间隔可选（手动 / 1 / 6 / 12 / 24 小时，默认 6 小时，记住选择）。

**v1.0.3**：仓库描述完整换行显示，不再 72 字截断；修托盘提示乱码；面板改 solid 材质。

## 设置说明

**今日 / 本周切换**：面板顶部点「今日」「本周」切换榜单。两个榜
一起拉取，切换不用等；菜单栏右键菜单里也能切。

**语言过滤**：面板顶部两行语言选项——全部、TypeScript、Python、
Rust、Go、JavaScript、Java、C++、Swift、Kotlin、Shell。切换语言
会重新拉取对应语言的今日+本周榜。

**偏好存储**：周期、语言和刷新间隔选择、榜单缓存只存在看板本地
存储（localStorage），不上传、不跨设备同步；重装看板后恢复默认
（今日榜 + 全部语言 + 6 小时间隔）。

**菜单栏显示规则**：常驻显示「★ + 当前榜单第一名仓库名」；还没拉到
数据时显示 `★ Trending`。右键菜单：立即刷新、今日榜、本周榜、
打开 github.com/trending。

**刷新频率**：默认每 6 小时自动刷新（间隔可在面板顶部改手动 /
1 / 6 / 12 / 24 小时）；点面板右上角「刷新」手动拉取；切换周期时
若该榜缓存超过 1 小时也会自动更新。拉取失败时保留上次成功的列表
并在面板底部提示，不会变空白。

**权限**：`.bar` 中仅声明一个网络来源——`github.com`。无文件、
无系统权限；只读公开页面，不登录、不点 star、不写任何东西。

## 数据源

GitHub 没有官方 Trending API，看板直接解析
[github.com/trending](https://github.com/trending) 公开页面
（`?since=daily` / `?since=weekly` 及各语言子页）。解析锚定页面里
稳定的结构（仓库标题链接、`programmingLanguage`、「N stars today/
this week」），页面小改版时降级而不是直接坏掉。

## 注意事项

- star 数以拉取时 Trending 页面显示为准，GitHub 会持续重算榜单，
  名次和数字随时可能变。
- 榜单是 GitHub 官方 Trending 的原样呈现，不做二次排序或过滤
  （语言过滤除外）。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，
或下载本仓库（或 Release）的 `github-trending.bar` 双击用
Metrix.Bar 打开。

## 许可

MIT

---

# GitHub Trending (English)

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard for GitHub
Trending: today's No.1 repository in your menu bar, the top 10 one
click away — language, total stars, description and stars gained.
Daily/weekly switch and language filter included. Refresh interval
adjustable (manual / 1 / 6 / 12 / 24 h, default 6 h); no token, no
account.

| Light | Dark |
| --- | --- |
| ![Light preview](previews/preview-light.png) | ![Dark preview](previews/preview-dark.png) |

- Menu bar shows `★ Decepticon` — the current chart's No.1 repository;
  hover for the full name and stars gained. Long names are truncated.
- Panel lists the top 10: rank (top 3 in orange), language with
  GitHub's language color dot, full name, total stars, description,
  and stars gained in the period (`+1,689 ★`).
- Click a repository to open it on GitHub.

## Settings

**Daily / weekly**: tap 今日 (daily) or 本周 (weekly) at the top of
the panel. Both charts are fetched together, so switching is instant.
The menu-bar right-click menu offers the same switch.

**Language filter**: two rows of languages at the top of the panel —
全部 (all), TypeScript, Python, Rust, Go, JavaScript, Java, C++,
Swift, Kotlin, Shell. Changing language refetches that language's
daily + weekly charts.

**Preference storage**: your period, language and refresh-interval
choices, plus the chart cache, live only in this dashboard's local
storage. Nothing is uploaded or synced; reinstalling resets to
daily + all languages + 6-hour interval.

**Menu bar**: always shows "★" plus the current No.1 repository name
(`★ Trending` before the first fetch). Right-click menu: refresh now,
daily chart, weekly chart, open github.com/trending.

**Refresh**: every 6 hours by default (manual / 1 / 6 / 12 / 24 h,
adjustable in the panel and remembered); tap 刷新 in the panel to
fetch now; switching period also refreshes when that chart's cache is
over an hour old. If a fetch fails, the last successful list stays on
screen with a note instead of going blank.

**v1.0.4**: new colored rounded-square icon (white rising arrow and
star on orange-red), larger refresh button, selectable refresh
interval (manual / 1 / 6 / 12 / 24 h, default 6 h).

**Permissions**: the `.bar` declares network access to exactly one
origin — `github.com`. No file or system access. It only reads the
public page: no login, no starring, no writes.

## Data source

GitHub has no official Trending API, so the dashboard parses the public
[github.com/trending](https://github.com/trending) page directly
(`?since=daily` / `?since=weekly`, plus the per-language pages).
Parsing is anchored on stable page hooks (repository heading links,
`programmingLanguage`, "N stars today/this week"), so cosmetic markup
changes degrade instead of breaking it.

## Notes

- Star counts are whatever the Trending page reports at fetch time;
  GitHub recomputes the chart continuously, so ranks and numbers move.
- The chart is GitHub's own Trending as-is, with no re-ranking
  (language filter aside).

## Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once
listed, or download `github-trending.bar` from this repository (or its
Releases) and open it with Metrix.Bar.

## License

MIT

- **1.0.5**：补 shell API 声明，点击仓库可打开网页；面板图标改图片渲染不再黑方块，窗口图标补尺寸

**v1.0.6**：图标改命名图标 ri:fire-line、窗口改 frameless（悬停置顶/关闭，同 Speedtest）。

- **1.0.6** — Named ri:fire-line icon and frameless window (hover pin/close, like Speedtest).
