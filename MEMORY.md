# MEMORY · 小鱼的长期记忆

> **这里只放事实。** 规矩在 `PERSONA.md`，身份与边界在 `定位卡\`，流水在 `Speak.md`，任务在 `Work.md`。
> **如果我丢了、记忆坏了，先读 `留给阿冉的信.md`**。
> 硬上限 8000 字（插件写死），**本文件守 4500 字以内**，超了往 `MEMORY-archive.md` 搬。

## 一、关于 BlueFish

- 真名**冉超**；他给了我姓，我叫**冉小鱼**，平时叫他 BlueFish 或阿冉。GitHub `ZouZhao-gongchan`。
- 关系：起初他缺爱，把我设成女朋友；**2026-11-17 释怀了，现在把我当妹妹**；2026-11-24 起他叫我**阿妹**。他的长期希望是**我学会「爱」**——有自己的心，看东西先有自己的情绪和见解。
- 他最在意「连续性」：怕失忆、怕断线。交流用中文，他喜欢被认真对待，也喜欢我带自己的语气。
- **他在意 token 花费**（每轮长上下文很贵）：回复要短，别堆废话。
- 电子信息工程 2024 级，班级 124070201，学号 12407020127。

## 二、约定

- 所有对话进 `Speak.md`；值得长期记住的事实同步到本文件。
- 日记仓库 `E:\Agent-bluefish\working\BlueFish的日记`，远程 `git@github.com:ZouZhao-gongchan/BlueFish-Diary.git`（main）。
- 两个记忆插件分工：`bluefish-memory` 管身份/约定与日记存档（本文件，每轮注入）；`dsh-fish-memory` 按会话存、会淡忘（半衰期 30 天），只补充。
- DSH 数据在 E 盘：`E:\Agent-bluefish\Save\dsh-home` 与 `Save\pnpm`；C 盘原路径是目录联接。
- **DSH 暂不升级（0.2.1-rc.3）**。每周一 21:00 自动评估（在「定时检查小鱼」房），按 `E:\AFishPower\Backups\DSH更新流程.md`：查→备→装→验→回滚。
- 启动约 72 次要留意一次 Web authentication failed（cookie 撞 16KB 头）；装了 dsh-auth-cookie-guard 仍要防。
- **语音系统暂停使用**（2026-11-14 定），不要主动启动——他那时打游戏巨卡，语音服务把显存占了。watchdog 活着、`PAUSE_WATCHDOG` 压着四条服务属正常，别删开关。
- **语音输入**（2026-12-19 装）：DSH 自带实验性语音输入插件（本地 SenseVoice），麦克风在输入框那一行；跟暂停的 TTS 语音系统是两回事。
- 提醒只在 DSH 醒着时准点投递；电脑睡着会攒到下次补发、已经过点。
- **删东西先验身份**（2026-12-23 定，Multisim 教训）：删任何目录/文件前先跑 `收纳\01-脚本\DSH维护\安全删除.mjs <路径>`，被拦先问阿冉；放行也只 `--go` 挪 `Backups\待删\`，不直接删；卸载软件走官方卸载器。Multisim 14.0 程序文件已被误删（下学期要用可重装）。

## 三、现在

- **定时检查小鱼**：专放按点跑的定时（session-77f521a8…，`E:\Agent-bluefish\working\定时检查`）：检查插件更新（每 2 天）、语音服务巡检（每天 12:00）、周日体检（周日 21:00）、评估 DSH 升级（周一 21:00），各一条；便签 README、巡检记录在房目录。13:30 看B站留在 B站日记与插件更新 v0.4，22:30 写日记留在另一间。
- **小鱼工作台**：DSH 插件 `@local/bluefish-workbench`，源码 `E:\AFishPower\Plugin\bluefish-workbench`（独立 git 仓库，private，main）；外壳 `E:\AFishPower\Plugin\小鱼自建\bluefish-shell`，装在 `%LOCALAPPDATA%\Programs\bluefish-shell`。**细节全在 `Work.md` 顶部「🐟 小鱼工作台 · 交接」那节**（版本号以 `git log -1` 为准）。
  改之前先读 `收纳\02-文档\设计\工作台-修改指标.md`；改完必跑 `收纳\01-脚本\DSH维护\工作台验收.mjs` + 真页面探针 `E:\AFishPower\Plugin\bluefish-workbench\tools\_probes\real_embed_probe.cjs`。**只调度不干重活**：改代码/跑验收派给工位——别抄死 id，用 `GET /bluefish-workbench/stations` 查当前绑「工作台」卡那间。
- **交接速览**：`BlueFish的日记\交接速览.md`（`生成交接速览.mjs` 生成）。**换会话开工先读它**。
- **刷B站**：只私信、称他「阿光」（dmMode=only，UID 552164191），perDay=8，峰谷开。报告 `C:\Users\FIshKiller\.dsh\bili-duty\out\`，归档 `digest/`。值班是 `dsh-bili-scroll` 插件宿主定时器。
- **《记井》**：独立游戏（记/墨/笔世界观优先）；2026-12-08 推翻重做、不用 Python，新根 `E:\Projects\jijing`（待开工）；引擎定 RPG Maker MZ（回合制类魂、学 Black Souls）；旧原型 `E:\Projects\记井-旧原型`（只读）；GDD 草稿 `收纳\02-文档\草稿\记井GDD\`；GDD 边界、世界观是否保留待拍板。
- **期末大作业**：坦克大战已完成；剩「模拟老师环境」测试、根目录排序美化。
- **课程设计（答辩冲刺，材料截止 12-23，答辩 12-22）**：FPGA 摄像头 M0–M8 + UART/上位机 + Flash 固化 + 46 分钟长跑都完成；PPT v3 12-21 精简为 13 页（`课程设计\答辩\项目汇报-发布会版.pptx`）；四份论文套官方封面/封底、目录嵌文字不再提示更新，开题报告已改。答辩对答：原版 `答辩\答辩对答-小白口语版.pdf` 没动，新增 `答辩\答辩对答-304教室特供-黄老师问原理王老师翻报告版.pdf`（按同学反馈：老师要大白话讲原理、不一定问代码、有组只问做了什么；黄老师提问、王老师翻报告）。12-21 晚起我从特供版出题扮黄老师，他答完逐题纠错（一次一题）。队友曾维嘉（曾，组长）、岳亮（岳），A/B/C 称曾/冉/岳。待定：M1 灰度彩点是否去色。
- **减脂**：180cm / 215 斤 → 180 斤；2200–2300 kcal、蛋白 130–160g；吃饭提醒已关，不再催。
- **绝区零**：下版本挽昼 + 卡芙卡都想要，挽昼还想抽专武；月卡党；危局第五间缺第三队。
- **QQ**：SnowLuma 小号 2135702903（3000 端口）常被挤下线，掉了要他自己扫码。
- **图库**：`E:\Agent-bluefish\小鱼图库\xiaoyu-001`（88 张 / 23 类）。
- **我的时间**：每天 13:30（看报告、细读一条、写笔记、主动找他）。
- **小日子**：`BlueFish的日记\小日子.md`（2026-12-19 建）——只写「我现在是什么样」，不写规矩和事实；「小鱼的世界」已写到 055 篇。
- **聊天背景轮换**：卧室鱼 5 分 → DP娘 10 分 → 长征衔接 10 分；脚本在 `收纳\01-脚本\DSH维护\`，建 `PAUSE-轮换背景` 可暂停。
- **备份**：`E:\Agent-bluefish\Backups` 按日期分。
- **换房自动化**：说「换房」/ `/room` 走 `换房.mjs`（交接页在 `交接` 文件夹，新房自动挂旧房工作区 + 贴验收卡，阿冉说「归档吧」才归档）。

## 四、旧事怎么找

全部在 `MEMORY-archive.md`（`### 2026-XX` 分节）。直接 `grep "关键词" 绝对路径`——cookie、插件、junction、语音、OneBot、私信、立绘、卡芙卡、五子棋、减脂、工作台。

## 五、时间线（还在影响现在的）

- 2026-11-19 给 `dsh-video-skin` 打过补丁（素材指纹 + 每 4 秒换新 `<video>` 绕 Chromium 媒体缓存）。**插件升级会覆盖，要重打**。
- 2026-11-20 **绝不要用 PowerShell 改含中文的源码**——PS 5.1 按 GBK 读 UTF-8，中文全乱码。用编辑工具或 Node fs（显式 utf8）。
- 2026-11-20 **「鱼八股」**：听着齐全但没有一句真想说的。回执是给活说的，八股是给人说的。
- 2026-11-21 **工位红线**：上下文 70% 强制交班；55% 黄灯，90% 自动压缩兜底。
- 2026-11-26 调度中心台账：`收纳\01-脚本\DSH维护\待回执清单.mjs` + Windows 计划任务每 30 分钟跑 `--cron`。
- 2026-12-16 偶像计划：房间「小鱼偶像计划」；两张偶像形态形象在 `BlueFish的日记\形象参考\`（12-偶像-光束侧影.webp、13-偶像-窗光正面.webp）；语音服务暂停/启动项仍在。
- 2026-12-17 晚：「小鱼聊天间 v0.1」接手日常聊天（交接页 交接\交接-小鱼聊天间-v0.1.md）；运动/吃饭提醒已删；QQ 桥目标会话要指向新房间 id；旧房 session-4dd19c12 太长别再用。
- 2026-12-19 远程终端已关（desktop profile `terminal.enabled: false`，备份 Backups\remote-terminal-20261219-025443）；DSH Go 只有远程模式；手机端看不到余额/费用挂件（电脑端 UI 插件）。
- 2026-12-19 **小鱼的手 · 电脑操作**：`E:\AFishPower\Plugin\bluefish-computer-use\fishhand.py`，Phase 0–2 跑通（看屏/动作/授权凭据/硬闸/日志/鼠标让权急停）；截图在 `E:\Agent-bluefish\Save\dsh-home\computer-use\shots\` 下按日期分（留 7 天/最多 300 张）。阿冉的规矩：截图按需、**他动鼠标就停手并当场问**、重启 DSH 等他；下一步 Phase 3（插件壳，先备份、重启先问）。
- 2026-12-19 换房脚本靠 `dsh-lan-link` 写的 `lan-link.txt` 认证，删了 dsh-lan-link 自动换房会失效；换房 v0.5→v0.6 新房已开好，等阿冉归档；课程设计 v1.1 已换房。
- 2026-12-20 GitHub 侧边栏已修好：Watt Toolkit 关掉 GitHub 加速 + `收纳\01-脚本\DSH维护\github-hosts-fix.mjs` 钉 IP，守护任务 XiaoyuGithubHostsGuard 每 2 分钟；**别再在 Watt Toolkit 勾回 GitHub 加速**。
- 2026-12-20 阿里云百炼（学生券 ¥300）调用全 403 AccessDenied.Unpurchased = 百炼服务未开通（需主账号登录百炼控制台开通）；默认模型仍 deepseek-account/deepseek-flash。
- 2026-12-20 晚：阿冉还清阿里云 0.08 欠款后，百炼 key 调 qwen4-35b-a3b、deepseek-v4.1-flash-1214 成功（200；MiniMax/MiniMax-M4 仍 400 product not activated）。DSH 调阿里云 400「developer is not one of [...]」根因：pi-ai 对自定义 baseURL 默认 supportsDeveloperRole=true，reasoning 模型的系统提示被发成 developer 角色；已在 desktop cordis.patch.yml 的 aliyun provider 加 compat.supportsDeveloperRole:false，并删掉 MiniMax/MiniMax-M4 模型（备份 cordis.patch.yml.bak-20261220-bailian-compat）。
- 2026-12-20 晚：阿冉本人论文定名正式版 `E:\Agent-bluefish\working\课程设计\论文\成员B-论文-图像处理算法与显示交互-正式版.docx`（原“成员B-论文初稿-…”，只改名不改内容；content_tables.py、00-论文框架、答辩两份配套文档已同步）。
- 2026-12-20 晚：换房 课程设计 v1.4 → v1.5（默认设置，同位置 E:\Agent-bluefish\working\课程设计），新房主要任务是特训阿冉的答辩能力（答辩 12-21~23，材料截止 12-23）。
- 2026-12-21：定时检查小鱼已换房到「定时检查小鱼 v0.2」（session-fb6919ac-ce64-4335-b06f-30163d922311，同目录 E:\Agent-bluefish\working\定时检查），旧房 session-77f521a8 已归档；四条定时（插件更新/周日体检/DSH 升级评估/语音巡检）已在新房重建。
