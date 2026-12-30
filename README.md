# CNSdrama — TikTok / 红果短剧抓取与更新追踪助手（授权版）

CNSdramas（TikTok / 红果短剧抓取助手）的官方安装包与使用文档发布仓库。

## v2.0.1 更新亮点：总时长筛选 + 红果短剧抓取

- **v2.0.1 新增总时长显示与区间筛选**：表格和导出 Excel/CSV 新增「总时长」「总时长（分钟）」；抓取前可设置总时长区间（例如不超过 90 分钟 / 1.5 小时），支持快捷区间按钮与按时长排序，自动巡检同样生效。
- 左上方一键切换 **TikTok 短剧 / 红果短剧**。
- 红果支持 **最新上架、今日上新（App 免登录接口，支持真人剧/漫剧/AI剧与上新天数筛选）**，以及 **真人新剧榜、真人热播榜、漫剧热播榜、AI 热播榜**。
- 红果抓取**无需浏览器、无需登录账号、默认国内直连**；自动拉取全量分集列表，跨次对比精确识别「加更 N 集」并嵌入高清封面导出 Excel。
- 红果拥有独立的累计库、重点监控清单与自动巡检设置，不会与 TikTok 数据混淆。

> **仓库说明**
> - 本仓库 **只发布使用文档与安装包（Releases），不包含源代码**，与源码仓库分离。
> - 本软件为**授权使用软件**：首次启动需完成授权激活（支持离线授权文件/授权串导入，绑定本机机器码）后方可使用。
> - 所有安装包均在本地构建并生成 `SHA256SUMS.txt` 校验值，支持应用内自动更新，**更新后自动清除升级包残留**，不会覆盖你的数据与授权。

## 最新版本下载（v2.0.1）

直接点击下面对应你系统的安装包链接（始终指向最新正式版）：

| 系统 | 安装包 | 大小参考 | 运行方式 | 是否需装 Python |
| --- | --- | --- | --- | --- |
| Windows 64 位 · 安装版（推荐） | [CNSdramas-2.0.1-windows-x64-setup.exe](https://github.com/kmitwone/CNSdrama/releases/latest/download/CNSdramas-2.0.1-windows-x64-setup.exe) | 约 52 MB | 双击安装（含桌面/开始菜单快捷方式与卸载器），安装完自动启动 | **不需要**（内置完整运行环境） |
| Windows 64 位 · 便携版 | [CNSdramas-2.0.1-windows-x64.zip](https://github.com/kmitwone/CNSdrama/releases/latest/download/CNSdramas-2.0.1-windows-x64.zip) | 约 72 MB | 解压后双击 `CNSdramas/CNSdramas.exe`（保持 `_internal` 目录完整） | **不需要** |
| macOS · Apple 芯片 / Intel 通用版 | [CNSdramas-2.0.1-macOS-universal.zip](https://github.com/kmitwone/CNSdrama/releases/latest/download/CNSdramas-2.0.1-macOS-universal.zip) | 约 172 MB | 解压得到 `CNSdramas.app`，拖入「应用程序」，首次右键「打开」 | **不需要**（内置双架构 Python 3.13 与全部依赖） |
| Linux x86_64 · 轻量版 | [CNSdramas-2.0.1-linux-x64.tar.gz](https://github.com/kmitwone/CNSdrama/releases/latest/download/CNSdramas-2.0.1-linux-x64.tar.gz) | 约 75 KB | 解压后进入 `CNSdramas` 执行 `bash install_and_run.sh`（首次自动安装依赖与浏览器） | 需要 Python 3.10+ |

完整性校验：[下载 SHA256SUMS.txt](https://github.com/kmitwone/CNSdrama/releases/latest/download/SHA256SUMS.txt)（在终端运行 `sha256sum -c SHA256SUMS.txt` 可校验安装包是否完整）。

## 首次使用：授权激活

本软件必须激活授权后才能抓取与使用核心功能。启动后浏览器会自动打开本地操作页面（默认 `http://127.0.0.1:8788`），未授权时会弹出「软件授权激活」窗口：

1. 点击弹窗中的 **「复制机器码」**，将本机机器码发给授权方/卖家。
2. 授权方会根据你的机器码签发专属授权（离线授权永久或按天有效，与电脑绑定，别人拿去无法使用）。
3. 你收到后任选一种方式导入：
   - **选择 `.lic` 授权文件**：点击弹窗里的「选择 .lic 授权文件」选中文件 → 点「导入离线授权并进入软件」。
   - **粘贴授权码**：把 `CNS1.` 开头的整段授权串粘贴进文本框 → 点「导入离线授权并进入软件」。
4. 导入成功后软件自动刷新进入主界面，右上角显示绿色的「已授权」徽标。

**换机 / 解绑**：点击右上角「已授权」按钮打开授权弹窗，可查看授权详情、执行「联网校验/续期」或「解绑本机授权」。离线授权若有效期非永久，到期后需联系授权方续期。

## 各平台安装注意事项

### Windows
- 安装版默认安装到 `%LOCALAPPDATA%\Programs\CNSdramas`（安装时也可自选目录）；便携版解压到任意位置即可。
- 若出现 SmartScreen 蓝色提示，点「更多信息」→「仍要运行」。
- 浏览器依赖：会自动查找本机 Chrome / Edge / Chromium，或内置运行环境可调用 Playwright 浏览器。若提示未找到浏览器，在软件「网络与浏览器高级设置」中填写浏览器 exe 路径，或确保网络可下载 Playwright Chromium。

### macOS（Universal 包）
1. 解压 zip 后把 `CNSdramas.app` 拖入 **应用程序（Applications）**。
2. 首次打开：在 Finder 中**右键点击 `CNSdramas.app` →「打开」→ 在弹窗再点「打开」**（本包未做 Apple 开发者签名公证，此为正常提示）。
   - 若提示「已损坏」或无法打开，在「终端」执行：
     `xattr -dr com.apple.quarantine "/Applications/CNSdramas.app"`
3. 首次启动若电脑未装 Chrome/Chromium，会自动联网下载 Playwright Chromium（约 150MB，仅首次一次）。
4. 数据与授权文件保存在 `~/Library/Application Support/CNSdramas`，默认导出目录在 `~/Downloads/CNSdramas`（升级覆盖 App 不会丢数据）。
5. 说明：macOS 包内置 arm64 与 x86_64 双架构便携 Python 与预装依赖，在 Windows 上交叉组装，未在真机做 Apple 公证。

### Linux
- 需要系统已安装 Python 3.10+（Debian/Ubuntu：`sudo apt install -y python3 python3-venv`）。
- 首次执行 `bash install_and_run.sh` 会自动建立隔离环境 `.venv` 并安装依赖库与 Playwright Chromium，之后启动秒开。

## 自动更新与升级包清理

- 软件启动后会静默检查本仓库最新 Release（每 6 小时缓存复查一次）；发现新版本时顶部显示提醒横幅，右上角版本号徽标也会点亮提示。
- 点击「检查更新」（或点击版本号）打开更新弹窗：
  - **打包版支持一键自动更新**：点「下载新版」→ 自动下载安装包并按 `SHA256SUMS.txt` 校验完整性 → 点「立即安装并重启」。
  - **升级后自动清理**：覆盖脚本与新程序启动时会**自动删除下载的安装包、解压暂存目录、覆盖辅助脚本与旧版本备份（`.old`）**，不会残留升级垃圾。
  - **数据与授权零丢失**：覆盖过程保留 `data/`（累计去重库、历史任务、监控配置、授权文件）、`output/` 导出文件和 `.browser_profile/` 浏览器缓存。
  - 源码运行模式下不支持直接覆盖，会显示各平台安装包的手动下载按钮（手动覆盖时同样保留旧目录的 `data/` 文件夹）。

## 功能简介

- 一键抓取 TikTok 短剧榜单（最新/新剧等）的封面、标题、链接、作者、精确更新时间与剧集信息。
- **累计去重库 + 加更识别**：自动识别「新剧 / 加更（精确到第几集）/ 资料变更 / 无变化」，无变化默认不重复导出。
- **重点监控清单 + 自动巡检**：重点短剧掉出榜单也能单独追踪加更；支持最低 5 分钟间隔的自动巡检。
- **更新规律分析**：统计每部短剧近 14 天常更新时段、平均更新间隔与预计下次更新时间。
- **Excel / CSV 美化导出**：内嵌封面缩略图与超链接，含字段说明与更新明细 Sheet。
- **手动 / 自动双模式标签切换**：顶部切换「手动抓取 / 自动巡检」，开始/停止按钮固定在左下角。

## 使用与许可声明

- 本软件仅限授权用户在个人合法场景下使用，**禁止未经授权的二次分发、转卖或公开传播安装包**（授权与机器码绑定）。
- 短剧内容受各地区网络出口影响（日本节点返回日区、美国节点返回美区），可在高级设置中配置代理地址（如 `http://127.0.0.1:7890`）。请遵守目标网站服务条款与当地法律法规，仅采集你有权使用的公开信息。
