# GitHub Trending · GitHub 热门

## 中文

菜单栏 GitHub 热门：菜单栏显示今日 Trending 第一名，面板列 Top 10 仓库的语言、总星数、简介和今日新增星数。可切换今日/本周，按语言过滤，点击仓库直达 GitHub。每 6 小时更新，无需 token 和账号。

**用法**：下载 `github-trending.bar` 双击安装，或在 Awesome.Metrix.Bar 里安装。面板顶部切换今日/本周和语言，偏好只存本机。

## English

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard for GitHub
Trending: today's No.1 repository in your menu bar, the top 10 one
click away.

![Preview](previews/preview-1.png)

- Menu bar shows `★ context-mode` — today's No.1 trending repository;
  hover for the full name and stars gained.
- Panel lists the top 10 with rank, language (with GitHub's language
  color), total stars, description, and stars gained in the period
  (`+1,067 ★`).
- Switch between 今日 (daily) and 本周 (weekly); both charts are fetched
  together so switching is instant.
- Filter by language: TypeScript, Python, Rust, Go, JavaScript, Java,
  C++, Swift, Kotlin, Shell — or 全部 (all). Your period and language
  choices are stored only on this machine.
- Click a repository to open it on GitHub.
- Refreshes every 6 hours. No token, no account.

## Data source

GitHub has no official Trending API, so the dashboard parses the public
[github.com/trending](https://github.com/trending) page directly
(`?since=daily` / `?since=weekly`, plus the per-language pages).
Parsing is anchored on stable page hooks (repository heading links,
`programmingLanguage`, "N stars today/this week"), and if a fetch fails
the last successful list stays on screen with a note instead of going
blank.

## Notes

- Star counts are whatever the Trending page reports at fetch time;
  GitHub recomputes the chart continuously.
- The dashboard only reads the public page — it never logs in, stars,
  or writes anything.

## Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once
listed, or download `github-trending.bar` from this repository and open
it with Metrix.Bar.

## License

MIT

---

# GitHub Trending · 热门仓库（中文）

[Metrix.Bar](https://metrix.bar/) 菜单栏 GitHub 热门仓库看板：菜单栏看
今日第一名，点击看 Top 10。

- 菜单栏显示 `★ context-mode`，即今日 Trending 第一名；悬停看全名和
  新增 star 数。
- 面板列 Top 10：排名、语言（带 GitHub 语言色点）、总 star、简介、
  本周期新增 star（`+1,067 ★`）。
- 今日 / 本周切换，两个榜一起拉取，切换不用等。
- 按语言过滤：TypeScript、Python、Rust、Go、JavaScript、Java、C++、
  Swift、Kotlin、Shell，或看全部。周期和语言选择只存在本机。
- 点击仓库直达 GitHub。
- 每 6 小时刷新，不用 token 不用账号。

## 数据源

GitHub 没有官方 Trending API，看板直接解析
[github.com/trending](https://github.com/trending) 公开页面
（`?since=daily` / `?since=weekly` 及各语言子页）。解析锚定页面里
稳定的结构（仓库标题链接、`programmingLanguage`、「N stars today/
this week」），拉取失败时保留上次成功的列表并提示，不会变空白。

## 说明

- star 数以拉取时 Trending 页面显示为准，GitHub 会持续重算榜单。
- 看板只读公开页面，不登录、不点 star、不写任何东西。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，
或下载本仓库的 `github-trending.bar` 用 Metrix.Bar 打开。

## 许可

MIT
