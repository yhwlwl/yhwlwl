# Hi, I'm yhwlwl 👋

High school student at Chengdu No.7 High School  
Always learning, always exploring.

I build tools for learning, campus services, full-stack systems, data-driven products, and visual / algorithmic experiments.

---

你好，我是 yhwlwl @ cdqz。我习惯把学习与生活中遇到的具体问题拆解成需求，再把它做成能真正运行的东西：从学习计划、考试成绩分析、校园文件服务，到数字水印研究和校园文化粒子作品，每一个项目都尽量经历“发现问题 → 设计 → 实现 → 部署 → 真实使用 → 复盘改进”的完整过程。

我还在持续学习，目前的关注方向包括：

- 学习效率工具、计划系统与成绩分析；
- 校园服务与全栈 Web 系统；
- 数据产品、行为分析与反馈闭环；
- 文件平台、访问控制与多线路传输；
- 数字图像水印、统计分析与交互式可视化；
- 粒子系统与校园文化数字化表达。

## GitHub 概览

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=yhwlwl&show_icons=true&include_all_commits=true&show=contributions&hide=stars&hide_rank=true&border_radius=12&card_width=470&custom_title=Contributions%20%26%20Commits&theme=tokyonight" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=yhwlwl&show_icons=true&include_all_commits=true&show=contributions&hide=stars&hide_rank=true&border_radius=12&card_width=470&custom_title=Contributions%20%26%20Commits&theme=default" />
    <img width="470" alt="yhwlwl 的累计 Contributions 与 Total Commits" src="https://github-stats-extended.vercel.app/api?username=yhwlwl&show_icons=true&include_all_commits=true&show=contributions&hide=stars&hide_rank=true&border_radius=12&card_width=470&custom_title=Contributions%20%26%20Commits&theme=default" />
  </picture>
</p>

<p align="center">
  <img width="680" alt="yhwlwl 的代码新增行、删除行与历史趋势" src="./metrics.plugin.lines.gif" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs?username=yhwlwl&layout=compact&langs_count=6&size_weight=0.5&count_weight=0.5&card_width=420&border_radius=12&custom_title=Languages%20Across%20Projects&theme=tokyonight" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs?username=yhwlwl&layout=compact&langs_count=6&size_weight=0.5&count_weight=0.5&card_width=420&border_radius=12&custom_title=Languages%20Across%20Projects&theme=default" />
    <img width="420" alt="yhwlwl 的主要编程语言分布" src="https://github-readme-stats.vercel.app/api/top-langs?username=yhwlwl&layout=compact&langs_count=6&size_weight=0.5&count_weight=0.5&card_width=420&border_radius=12&custom_title=Languages%20Across%20Projects&theme=default" />
  </picture>
</p>

### 最近的 GitHub 活跃趋势

<p align="center">
  <img width="850" alt="yhwlwl 最近 31 天每日 GitHub Contributions 活跃曲线，横轴日期，纵轴贡献次数" src="https://readme-stats-theta-sepia.vercel.app/api/activity-graph?username=yhwlwl&theme=light&days=31&line_color=%2360A5FA&area_color=%23DBEAFE" />
</p>

## 精选项目

### Score Tracker

面向高中生的长期成绩轨迹与学情分析系统。从考前目标、考后成绩记录，到趋势与排名分析、AI 学情问答、题型复盘、目标校准和报告导出，形成完整的学习数据闭环。

项目已进入真实使用与持续迭代阶段。**截至 2026-12-26 22:54（北京时间），阿里云生产环境已有 10,554 个普通用户账号、22,753 场考试、154,949 条单科成绩记录；6,395 位用户录入过实考成绩。** 行为分析累计记录 26,226 个去重访客标识、71,076 次会话与 1,332,274 条产品事件（访客标识不等于自然人）。此外，累计授予徽章 25,812 次，成功学情问答 257 次、图片识别 669 次。

[![Score Tracker](images/IMG_4295.jpeg)](https://github.com/yhwlwl/score-tracker)

- 仓库：[github.com/yhwlwl/score-tracker](https://github.com/yhwlwl/score-tracker)（[最新界面展示与完整数据](https://github.com/yhwlwl/score-tracker#产品实景)）
- 在线使用：[score.yhwlwl.xyz](https://score.yhwlwl.xyz)
- 核心能力：文字／图片快速录入、题型和逐题得分、目标／实际成绩、排名与位比、科目组合、长期目标、考试反思
- 智能分析：深度统计、成绩含金量换算、相似轨迹、预测区间、AI 学情问答与个性化建议
- 产品生态：成长分与徽章、通知与反馈、模板共创、新版 PDF 下载、成绩分享海报
- 技术栈：HTML、CSS、Vanilla JavaScript、PWA、PostgreSQL、业务 API、阿里云

### Study Planner

目标驱动、可解释、可恢复的动态学习计划系统。围绕计划生成、实际执行、复盘、冲突处理与调整预览形成闭环：任何改动先解释、先预览，确认后才应用，并且可以恢复到之前的版本。

![Study Planner](images/study-planner.png)

- 仓库：[github.com/yhwlwl/study-planner](https://github.com/yhwlwl/study-planner)
- 在线使用：[study-planner.yhwlwl.xyz](https://study-planner.yhwlwl.xyz)
- 技术栈：React、TypeScript、Vite、PWA、Supabase、IndexedDB

### 成都七中科学技术协会官网

成都七中科学技术协会（STA）官方网站。用于展示协会介绍、发展历程、组织架构、六大部门、近期活动与招新信息。前台以原生 Web 技术实现科技感视觉与交互，后台和数据能力由 Supabase 提供。

![成都七中科学技术协会官网](images/IMG_4292.jpeg)

- 仓库：[github.com/yhwlwl/cdqzsta-website](https://github.com/yhwlwl/cdqzsta-website)
- 官网：[www.stacdqz.tech](https://www.stacdqz.tech)
- 核心能力：协会展示、公告发布、可视化内容编辑、版本回滚
- 技术栈：HTML、CSS、Vanilla JavaScript、GSAP、Lenis、Supabase Postgres / Edge Functions / Storage、Vercel

### STA-PAN（bd-pan）

面向校园文件访问场景的权限化文件平台。整合 AList 存储桥接、Web 前端、服务端网关、数据库、预览、日志与多线路下载，解决网盘分享中的权限、下载限制与预览问题。

![STA-PAN](images/bd-pan.png)

- 技术栈：Next.js、React、AList、PostgreSQL、PDF.js

### DCT-Pro Watermark

数字图像水印研究项目：交互式算法可视化、研究说明与 Windows 可执行演示程序（研究实现源码不公开）。提供 LSB / DCT / Visible / DCT-Pro 四种模式的嵌入、提取、质量评估与批量攻击测试。

![DCT-Pro Watermark](images/watermark.png)

- 仓库：[github.com/yhwlwl/watermark](https://github.com/yhwlwl/watermark)
- Release：[DCT-Pro Research Workbench v13 for Windows](https://github.com/yhwlwl/watermark/releases/tag/v13.0)（`v13_ex.exe`）
- 技术栈：Python、PyQt6、OpenCV、交互式 Web 可视化

## 其他项目

- **Campus Particle Wonderland / cdqz-particle-wonderland** — 以成都七中校园文化为灵感的 3D 粒子作品：同一套粒子在校园照片拼图、金色银杏树和校徽之间平滑重组，包含透视投影、旋转矩阵、柏林噪声、图像像素采样与智能吸附：[仓库](https://github.com/yhwlwl/cdqz-particle-wonderland)
- **pan-wlm** — 未来梦杂志在线阅读平台，与 STA-PAN 同源，特色是防下载权限拦截。
- **sleep** — 面向教室大屏午休场景的简洁倒计时工具（Web + Electron）：[仓库](https://github.com/yhwlwl/sleep)
- **magic** — 伪装成普通计算器的互动魔术网页：[仓库](https://github.com/yhwlwl/magic)

## 技术与工具

在项目中使用过：React、TypeScript、Next.js、Vite、Tailwind CSS、HTML / CSS / JavaScript、Python、Electron、PostgreSQL、Supabase、AList、GitHub Actions、GitHub Pages、Vercel 等。这些是我“用过且继续在学”的，未来我也会尝试更多的工具。

## 正在推进的方向

- Score Tracker 的深度分析、科目 / 组合口径与真实产品数据闭环；
- Study Planner 的排期算法优化；
- 成都七中科学技术协会官网的内容系统、公告与交互体验；
- STA-PAN 系列平台的访问控制与阅读体验；
- DCT-Ultra 的设计与开发。

## 说明

这里展示的项目都来自真实需求或明确的研究 / 创作目标，处于“持续迭代”状态：有的已经有真实用户和运营数据，有的已稳定服务内部使用，有的仍是研究原型或创意作品。欢迎浏览各仓库的 README 与文档索引，了解每个项目的具体信息。

## 支持开发

如果你愿意支持我的话，欢迎赞助哦

[爱发电 · afdian.com/a/yhwlwl](https://afdian.com/a/yhwlwl)

## 联系

可以通过 GitHub 与我交流（Issues / Discussions），也可以在对应仓库中提交问题反馈。
