<p align="center">
  <img src="docs/assets/brand-mark.png" width="92" alt="零重力项目管理系统">
</p>

<h1 align="center">零重力项目管理系统</h1>
<h3 align="center">Zero Gravity Project Management</h3>

<p align="center">
  <strong>项目、排期、人员、负载、绩效与经营数据，在一个清晰的工作空间中协同。</strong><br>
  <strong>Projects, schedules, people, workload, performance and operations in one focused workspace.</strong>
</p>

<p align="center">
  <a href="https://github.com/wavmson316/zerogpm-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/wavmson316/zerogpm-releases?label=latest&style=flat-square"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-1d2a24?style=flat-square">
  <img alt="NAS Docker" src="https://img.shields.io/badge/NAS-Docker-1d2a24?style=flat-square">
  <img alt="Local SQLite" src="https://img.shields.io/badge/data-local%20SQLite-e76532?style=flat-square">
</p>

<p align="center">
  <a href="#简体中文">简体中文</a> · <a href="#english">English</a> ·
  <a href="https://github.com/wavmson316/zerogpm-releases/releases/latest">下载最新版 Download</a>
</p>

<p align="center">
  <img src="docs/screenshots/workbench-light.png" alt="零重力项目管理系统 · 我的工作台" width="100%">
</p>

> 这是零重力项目管理系统的官方安装与在线更新仓库。公开发布包只包含程序、签名清单与部署配置，不包含任何公司的项目、账号或数据库。
>
> This is the official installation and update repository for Zero Gravity Project Management. Public releases contain only application files, signed manifests and deployment configuration—never a customer's projects, accounts or database.

---

<a id="简体中文"></a>
## 简体中文

### 产品简介

零重力项目管理系统面向设计、研发、工程与交付团队，把“项目现在到哪一步、谁在忙、下一步缺什么人、本月经营是否健康”放在同一套界面中。它适合需要同时管理多个项目、人员投入和交付节奏的公司，也适合由一台 Windows 主机或公司 NAS 为局域网团队提供集中服务。

系统强调操作的直接性：待办可以直接点开，排期可以拖放，人员可以直接补位，弹层点击空白处即可返回；所有重要改动都有撤销与重做。界面提供橘白亮色和极夜暗色两套主题，文字与组件统一使用 Noto Sans SC。

### 核心能力

- **我的工作台**：集中查看逾期、阻塞、今日到期和待评审任务，未来 7 天排期、今日人员负载、最早可抽调日期与岗位缺口一目了然。
- **月历与排期看板**：按月查看项目覆盖与每日任务数量，在排期表中检查状态、负责人、工期、进度、依赖和时间轴；支持拖放、改期、顺延及撤销重做。
- **人员池与资源调度**：按项目查看成员投入比例，拖动人员即可排期或新增分工；岗位缺人可以一键补位，左右两栏可分别滚动。
- **项目与权限**：项目节点、交付日期、负责人、项目成员、阻塞风险和回收站统一管理；管理员、项目负责人和设计师拥有不同数据范围与操作权限。
- **绩效与经营分析**：按月计算交付、质量、工时、协作与提成，查看估算产值、毛利率、贡献排行和延期归因，并支持导出报表。
- **扩展工具**：搜索、模板、评审、版本资产、经营周报、区间测算、周期对比等模块按权限启用；“更多工具”保持连续列表，支持鼠标滚轮浏览。
- **安全与审计**：账号审核、密码重置、会话失效、操作审计、本地数据库备份及恢复；AI 测算默认展示本地结果，只有主动点击后才调用外部模型。

### 界面预览

每张截图均为系统内置演示空间的数据，不来自任何客户工作库。

| 橘白亮色 · Light | 极夜暗色 · Dark |
| --- | --- |
| ![工作台亮色](docs/screenshots/workbench-light.png) | ![工作台暗色](docs/screenshots/workbench-dark.png) |

<details>
<summary><strong>查看月历、排期、项目与人员池截图</strong></summary>

| 橘白亮色 | 极夜暗色 |
| --- | --- |
| ![月历总览亮色](docs/screenshots/calendar-light.png) | ![月历总览暗色](docs/screenshots/calendar-dark.png) |
| ![排期看板亮色](docs/screenshots/schedule-light.png) | ![排期看板暗色](docs/screenshots/schedule-dark.png) |
| ![项目概览亮色](docs/screenshots/projects-light.png) | ![项目概览暗色](docs/screenshots/projects-dark.png) |
| ![人员池亮色](docs/screenshots/people-light.png) | ![人员池暗色](docs/screenshots/people-dark.png) |

</details>

### 安装

#### Windows x64 安装版

1. 从 [Releases](https://github.com/wavmson316/zerogpm-releases/releases/latest) 下载 `ZeroGPM-Setup.exe`。
2. 关闭正在运行的旧版托盘程序，然后运行安装程序。安装程序不会携带或覆盖公司数据库。
3. 启动「零重力项目管理系统」，在主机启动器中使用管理员账号登录。
4. 设置服务端口、是否允许局域网访问、可选的固定内网别名和亮暗主题，再点「启动并进入工作台」。
5. 窗口点 × 后仍在系统托盘运行。需要在右下角托盘中右键该图标并选择「退出项目管理系统」，主机才会完全停止。

系统要求：Windows 10/11 x64、WebView2 Runtime、.NET Framework 4.8。全新空库会先要求为 `admin` 设置至少 8 位的非默认密码。

工作空间和备份保存在 `%LOCALAPPDATA%\ZeroGPM\工作空间\data`。卸载程序会删除程序文件并保留工作空间与备份。

#### 绿联 NAS 与其他 Linux NAS（Docker Compose）

公开版适合全新部署；Docker 镜像支持 Linux x86-64 与 ARM64。

1. 在 NAS 上新建专用目录，例如 `/volume1/docker/zerogpm`。
2. 从 [最新发布](https://github.com/wavmson316/zerogpm-releases/releases/latest) 下载 `docker-compose.yml`、`start.cjs`、`nas.json`、`nas-program.json` 到该目录。
3. 编辑 `docker-compose.yml`，把 `ZG_NAS_FIRST_IP` 改成首次登录所用管理员电脑的局域网 IPv4。内网别名可以通过 `ZG_NAS_ALIAS` 设置，并需要先在公司 DNS 或路由器中指向 NAS。
4. 在目录中执行 `docker compose up -d`。首次启动会拉取固定版本的 Node 镜像并校验程序签名。
5. 在管理员电脑浏览器打开 `http://NAS局域网IP:3801/`，先用 `admin / admin` 登录，再点右上角头像修改管理员密码。改密后，其他局域网员工即可使用各自账号访问。

NAS 数据保存在 `data/workspace/zg.db`，升级前备份位于 `data/workspace/backups`。升级或重建容器时保留 `data`，不要把同一个 `data` 同时挂载给多个容器。

> **已有数据迁移**：请不要用公开空库覆盖现有 NAS 或 Windows 数据。公开仓库不会包含客户数据库；迁移既有工作空间时，应由管理员使用私有迁移包或系统备份。旧于 1.16.2 的在线部署建议先升级到支持完整更新重试的版本。

### 在线升级

从 1.16.2 起，Windows 安装版和 NAS 版都支持由管理员确认的在线升级：

- **Windows**：管理员登录主机启动器后自动检查，也可点击「检查更新」。系统先下载并校验签名与 SHA256，在独立目录准备新版并备份数据，再切换目录并启动新版。
- **NAS**：管理员进入「设置 → 管理员配置 → 系统更新」查看版本。确认后先备份数据库，再下载、验签并在备用目录启动新版；健康检查通过后才切换。
- **网页端员工**：主机完成升级后，页面会提示刷新。编辑中的内容受到保护，系统不会强制重载或丢失未保存输入。
- **失败恢复**：下载或签名错误不会安装；Windows 启动检查超时或新版无法启动时会恢复上一版。NAS 只有新版健康检查通过才提交切换。

客户端按周期拉取发布信息，不是实时推送通道。Windows 在管理员登录启动器和手动检查时更新发布信息；NAS 在管理员登录时检查并每 30 分钟刷新一次。管理员决定何时安装。

如果客户端版本低于 1.16.2，需要先手动安装一次 1.16.2；此后即可使用内置在线升级。

### 数据与安全

- 业务数据保存在本机或公司 NAS 上，默认不上传到云端。
- 局域网入口要求专用或域网络、有效私有地址，并且管理员不能仍使用初始密码。
- 请只在可信局域网内使用，不要把 HTTP 端口直接映射到公网。远程使用应先配置公司 VPN。
- 更新清单使用 Ed25519 签名；安装文件还会校验大小和 SHA256。发布私钥只保存在制作人的 Windows 用户密钥保护区。
- 清理浏览器缓存不会删除工作数据库；重置工作库前请先在「后台 → 数据」导出或备份。

### 常见问题

**为什么同事打不开局域网地址？**  
确认主机的网络类型是专用网络或域网络，管理员已修改默认密码，Windows 防火墙允许所选端口，并让同事优先使用启动器中显示的局域网 IP。固定名称需要在公司 DNS 或路由器中解析到主机 IP。

**为什么升级提示网络错误？**  
更新源位于 GitHub Releases，需要访问 `github.com` 及 GitHub 下载域名。1.16.2 会对临时断网、超时、服务端错误和下载中断自动重试；升级前也可手动下载安装程序。

**关闭窗口后为什么程序仍在运行？**  
主机需要继续为局域网员工提供服务。关闭窗口只隐藏到托盘；彻底退出请在右下角托盘图标上右键并选择「退出项目管理系统」。

**手机能使用吗？**  
可以。手机浏览器连接与电脑相同的局域网地址即可，主要页面会适配窄屏。

**公开仓库为什么没有 `data` 或账号？**  
这是刻意的隐私设计。公开 Releases 只发布程序与部署配置，每个公司的数据库和账号只保存在自己的设备或 NAS 上。

### 下载与反馈

- [最新正式版](https://github.com/wavmson316/zerogpm-releases/releases/latest)
- [全部版本与更新说明](https://github.com/wavmson316/zerogpm-releases/releases)
- [问题反馈](https://github.com/wavmson316/zerogpm-releases/issues)

反馈时请勿上传业务数据库、真实账号密码、内部地址或其他敏感信息。

---

<a id="english"></a>
## English

### Overview

Zero Gravity Project Management is an integrated workspace for design, engineering, delivery and operations teams. It answers four questions in one place: where each project stands, who is busy, which role is missing next, and how the current month is performing commercially.

The product is designed for direct manipulation: open work items in place, drag schedules, fill staffing gaps directly from the people pool, and dismiss overlays by clicking the empty area. Important edits support undo and redo. Two carefully tuned themes are included—warm orange on paper white and a low-light spectrum dark theme—with Noto Sans SC used throughout the interface.

### Highlights

- **My Workspace** — See blocked, overdue, due today and review-pending tasks together with the next seven days of scheduling, today's workload, earliest availability and open role gaps.
- **Calendar and Schedule Board** — Review monthly project coverage, then inspect owners, task status, duration, progress, dependencies and timeline in one schedule view. Drag, reschedule and shift projects with undo and redo.
- **People Pool and Resource Planning** — Compare allocations by project, drag people into assignments, fill missing roles and scroll projects and people independently.
- **Projects and Access Control** — Manage milestones, delivery dates, members, blockers and the recycle bin. Administrators, project managers and designers receive different data scopes and permissions.
- **Performance and Operations Analysis** — Track delivery, quality, hours, collaboration and commissions by month, then review estimated output, gross margin, contribution ranking and delay reasons. Reports can be exported.
- **Extensible Tools** — Search, templates, reviews, asset versions, weekly operations reports, period comparisons and other modules can be enabled by permission. The More Tools area is a continuous, wheel-scrollable list.
- **Security and Auditability** — Account approval, password reset, session revocation, audit history, local database backup and restore. AI analysis shows local results first and only calls an external model after an explicit action.

### Screenshots

All screenshots use the built-in demonstration workspace and contain no customer data.

| Warm Light | Spectrum Dark |
| --- | --- |
| ![Workbench light](docs/screenshots/workbench-light.png) | ![Workbench dark](docs/screenshots/workbench-dark.png) |

<details>
<summary><strong>Open calendar, schedule, project and people-pool screenshots</strong></summary>

| Warm Light | Spectrum Dark |
| --- | --- |
| ![Calendar light](docs/screenshots/calendar-light.png) | ![Calendar dark](docs/screenshots/calendar-dark.png) |
| ![Schedule light](docs/screenshots/schedule-light.png) | ![Schedule dark](docs/screenshots/schedule-dark.png) |
| ![Project overview light](docs/screenshots/projects-light.png) | ![Project overview dark](docs/screenshots/projects-dark.png) |
| ![People pool light](docs/screenshots/people-light.png) | ![People pool dark](docs/screenshots/people-dark.png) |

</details>

### Installation

#### Windows x64 installer

1. Download `ZeroGPM-Setup.exe` from [Releases](https://github.com/wavmson316/zerogpm-releases/releases/latest).
2. Quit any running older tray host and run the installer. It never bundles or overwrites a company database.
3. Open Zero Gravity Project Management and sign in to the host launcher as an administrator.
4. Choose the service port, LAN sharing, an optional fixed internal alias and the light or dark theme, then select **Start and open workspace**.
5. Closing the window keeps the host in the system tray. To stop it completely, right-click the tray icon and choose **Exit Project Management**.

Requirements: Windows 10/11 x64, WebView2 Runtime and .NET Framework 4.8. A new empty workspace asks you to set a non-default password of at least eight characters for `admin`.

The workspace and backups live under `%LOCALAPPDATA%\ZeroGPM\工作空间\data`. Uninstalling removes application files while preserving the workspace and backups.

#### UGREEN NAS and other Linux NAS systems (Docker Compose)

The public package is intended for a new deployment. The container supports Linux x86-64 and ARM64.

1. Create a dedicated directory on the NAS, for example `/volume1/docker/zerogpm`.
2. Download `docker-compose.yml`, `start.cjs`, `nas.json` and `nas-program.json` from the [latest release](https://github.com/wavmson316/zerogpm-releases/releases/latest) into that directory.
3. Edit `docker-compose.yml` and set `ZG_NAS_FIRST_IP` to the LAN IPv4 address of the administrator computer used for first sign-in. Set `ZG_NAS_ALIAS` if you have created a company DNS or router alias for the NAS.
4. Run `docker compose up -d` in the directory. The first start pulls the pinned Node image and verifies the signed application package.
5. On the administrator computer, open `http://NAS-LAN-IP:3801/`, sign in with `admin / admin`, then use the avatar menu to change the administrator password. Other employees can then use their own accounts on the LAN.

NAS data is stored in `data/workspace/zg.db`, and pre-upgrade backups are stored in `data/workspace/backups`. Keep `data` when upgrading or recreating the container, and never mount the same `data` directory into more than one container.

> **Migrating existing data:** never replace an existing NAS or Windows workspace with the public empty database. Public releases do not contain customer data. Existing deployments should retain `data` and use built-in online updates; migrating an existing workspace requires the administrator's private migration package or a system backup. Deployments older than 1.16.2 should first update to gain the complete retry and recovery flow.

### Online Updates

Starting with 1.16.2, both Windows and NAS installations support administrator-approved online updates:

- **Windows** — The launcher checks after administrator sign-in and also offers a manual check. It downloads and verifies the signature and SHA256, stages the next version separately, backs up data, switches directories and verifies that the new launcher can start.
- **NAS** — Administrators use **Settings → Administrator → System Update**. After confirmation, the system backs up the database, downloads and verifies the package, starts it in a staging directory, and commits the switch only after the health check succeeds.
- **Browser users** — After the host updates, open pages receive a refresh notice. Unsaved editing state is protected; the system does not force a reload.
- **Recovery** — Invalid downloads or signatures never install. Windows restores the previous version if the new launcher times out or fails its startup check. NAS keeps the old version until the new process passes health checks.

Clients poll the release feed rather than maintaining a real-time push connection. Windows refreshes release information when an administrator signs in to the launcher and on manual checks. NAS checks at administrator sign-in and every 30 minutes afterward. The administrator decides when to install.

Versions older than 1.16.2 need one manual installation of 1.16.2 before built-in online updates become available.

### Data and Security

- Business data stays on the local computer or company NAS and is not uploaded to a cloud service by default.
- LAN sharing requires a private or domain network, a valid private address and an administrator password that is no longer the initial password.
- Use the service only inside a trusted LAN. Do not expose the HTTP port directly to the public internet; remote users should connect through a company VPN.
- Update manifests are signed with Ed25519, and installers are also checked by size and SHA256. The publisher's private signing key stays in the publisher's protected Windows user profile.
- Clearing browser cache does not remove the working database. Export or back up data from Administration → Data before resetting a workspace.

### FAQ

**Why can't another computer open the LAN address?**  
Confirm that the host network is Private or Domain, the administrator has changed the initial password, Windows Firewall allows the selected port, and colleagues try the LAN IP shown in the launcher. A fixed hostname must resolve to the host's IP through company DNS or the router.

**Why does an update report a network error?**  
Updates are served from GitHub Releases and require access to `github.com` and GitHub download domains. Version 1.16.2 automatically retries temporary disconnects, timeouts, temporary server failures and interrupted downloads. You can also install the latest setup manually.

**Why does the application keep running after the window closes?**  
The host continues serving LAN users. Closing the window only hides it to the tray. To stop it completely, right-click the tray icon and choose **Exit Project Management**.

**Does it work on phones?**  
Yes. Open the same LAN address in a mobile browser on the same network. The main views adapt to narrow screens.

**Why are there no databases or accounts in this public repository?**  
That is intentional. Public releases contain application and deployment files only. Each company's database and accounts remain on its own computer or NAS.

### Download and Feedback

- [Latest stable release](https://github.com/wavmson316/zerogpm-releases/releases/latest)
- [All releases and changelogs](https://github.com/wavmson316/zerogpm-releases/releases)
- [Report an issue](https://github.com/wavmson316/zerogpm-releases/issues)

Please do not attach business databases, real credentials, internal addresses or other sensitive information to an issue.

---

<p align="center">
  <strong>零重力设计 · Zero Gravity Design</strong><br>
  Clear planning. Calm execution. Better delivery.
</p>
