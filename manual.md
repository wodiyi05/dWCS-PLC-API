# WCS 网关实施手册 V1

> 适用程序：dWCS-PLC-API（WCS-WMS-INTERFACE 固定 Java 网关），现行版本 V4.1.5。
> 本手册面向新项目实施与现场部署，内容依据网关源码与多项目（巴西/印尼 Shopee、TikTok 美国、智利 Chilexpress、桐庐海康）实施经验定版。
> 原则：所有项目共用同一网关程序，差异只在数据库侧（通道配置＋存储过程）与 config 配置，程序本体不按项目改代码。
> 使用方式：现场实施人员先按下面「快速开始」用默认配置在本地把程序跑起来，再按正文逐项落项目配置。

---

## 快速开始：本地先跑起来（默认配置）

发布包里多数配置是默认值，本地跑通只需动四处：数据库连接、实例名、版本戳、启动。

1. 装好 64 位 Java 8+，命令行 `java -version` 能出版本。
2. 本地 SQL Server 建一个测试库，把项目框架表与存储过程脚本执行进去（顺序：表 → 函数 → 过程）。
3. 解压发布包，把整个 `dWCS-PLC-API` 文件夹放到无空格、无中文的路径。
4. 改 `config/c3p0-config.xml` 里 default-config 的 jdbcUrl、user、password，指向第 2 步的测试库。其余连接参数不动。
5. 改 `config/properties.properties`：`DVC_TP` 填库里已有的实例名（或留空、用改名后的 jar/exe 文件名当实例名）；其余键保持默认。
6. **刷版本戳**：把该实例在 `wcs_dvc` 里 isOK=1 的行，`WCS_VERSION` 全部改成与程序相同的版本号（如 V4.1.5）。这一步漏了，程序能启动但一个通道都装不上（原理见 5.4）。
7. 启动：Windows 双击 `dWCS-PLC-API.exe`；或命令行 `java -server -Xmx1000m -jar dWCS-PLC-API.jar`。
8. 看 `log/` 当日日志：无连接异常、每个启用通道都有装配成功行、通道数与 wcs_dvc 启用行数一致，即跑通。
9. 本地联调：用包外配套的 PlcSimulator 在本机模拟 PLC（默认监听 2001），发一帧地址请求，验证网关能回目的地回复（流程见第 10 章）。
10. 跑通后再按第 4 章逐项换成现场正式配置（对端地址、上位接口、格口基线等），不要在没跑通前同时改一堆参数。

---

## 1. 网关定位与总体架构

- 网关只负责四件事：**建连接、收报文、发报文、按配置调存储过程**。全部业务逻辑在 SQL Server 存储过程里，不在 Java 里。
- 数据流：设备/WMS → 通道（wcs_dvc 一行一个通道）→ REV_PROC 接收过程处理 → 业务表/wcs_tools_feedback 上行队列 → SEND_PROC 轮询取报文发送；跨通道点名走进程内总线（SendMessage）。
- 入口类 `WCS.ClientForm`，可带界面（Swing）运行，也可无头（后台服务）运行，两种模式共用同一套通道装配逻辑。
- 程序版本与通道行版本强绑定（版本门，见 5.4），这是实施时最容易踩的坑，务必先读。

## 2. 运行环境要求

| 项 | 要求 | 说明 |
|---|---|---|
| 操作系统 | Windows 或 Linux | 现场两种都有在产实例 |
| Java | JRE/JDK 8 及以上，64 位 | 程序为 Java 8 级别 fat jar；exe 路线同样依赖本机 Java |
| 数据库 | SQL Server（主路线） | 另有 MySQL / Oracle / Kingbase 变体配置，见 4.3 |
| 内存 | 建议 ≥2 GB 可用 | jar 路线默认 -Xmx1000m；exe 路线按 .vmoptions（-Xms64m / -Xmx800m） |
| 磁盘 | 程序目录 ≥2 GB | 主要是日志：按天滚动、单文件 100 MB、保留 30 天 |
| 网络 | 按项目通道清单放行 | PLC/设备端口、WMS 接口域名与端口、被动接口监听端口须逐项核对 |

## 3. 发布包结构

发布包为一个 `dWCS-PLC-API` 文件夹（压缩包按版本号命名，如 V4.1.5.zip），结构固定，只换 jar/exe、其余文件原样带过：

```
dWCS-PLC-API/
├─ dWCS-PLC-API.jar          程序本体（fat jar）
├─ dWCS-PLC-API.exe          exe 启动器（与 jar 同级，双击运行、无黑框）
├─ dWCS-PLC-API.vmoptions    exe 的 JVM 参数（-Xms64m、-Xmx800m）
├─ start.bat / start.sh      jar 路线启动脚本
├─ README                    版本说明
├─ error.log                 启动器错误日志
├─ log/                      运行日志目录（程序自动生成）
└─ config/                   主配置目录（见下）
   ├─ properties.properties   实例与运行开关（核心，见 4.4）
   ├─ c3p0-config.xml         数据库连接池（DB_CONN_FILE_TYPE=0 用）
   ├─ c3p0.properties          数据库连接池（DB_CONN_FILE_TYPE=1 用）
   ├─ log4j2.xml              日志配置
   ├─ 66.png / 66.ico        程序图标
   ├─ agent.lock              单实例锁文件（占位，勿删）
   └─ plugins/                加密插件 jar（如 shopee3-plugin.jar，按项目放）
```

另有两套备选配置目录 `config - mysql`、`config-oracle` 随包附带，实施时按项目数据库类型选用其连接配置写法，不要与主 config 混放。

**注意**：exe 按自身所在目录找 config，所以 exe 必须与 config 文件夹同级放置；移动 exe 时要整夹一起移。

## 4. 部署步骤

### 4.1 数据库准备

1. 在目标 SQL Server 上建项目库（字符集、排序规则按公司模板）。
2. 按顺序部署框架对象：**表 → 函数 → 存储过程 → 通道行数据 → 配置数据**。
   - 固定框架表：表名以 `wcs_` 开头的（不含 `wcs_tools_`），每个项目不多不少；`wcs_tools_feedback`（上行队列）与 `wcs_tools_hand_cmd`（下行命令邮箱）虽是 tools 前缀，也按固定表对待。
   - `wcs_tools_` 其余表为项目业务定制表，按项目脚本部署。
3. 关键配置数据逐项落实：
   - `wcs_dvc`：通道行，见 4.5。
   - `wcs_mem_config`：业务参数（内存配置表），按项目参数清单录入。
   - `wcs_pos_config`：格口配置（如项目有分拣机）。注意 `plc_to_pos` 列必须非空——它是格口换算函数的返回值列，留空会导致格口换算失败（智利项目实测教训）。
4. 给网关建专用数据库账号，授予项目库的执行/读写权限（存储过程执行、业务表增删改查、框架表维护）。

### 4.2 程序目录放置

1. 把整个 `dWCS-PLC-API` 文件夹放到目标机器固定路径（如 `D:\wcs\` 或 `/usr/local/wcs/`），路径不要带空格和中文。
2. 确认 `java -version` 可用且为 64 位 Java 8+。
3. Linux 部署如遇 SELinux 拦截 jar 执行（印尼现场出现过 execmem 拦截），给程序目录打 `bin_t` 标签处理，不要直接关 SELinux。

### 4.3 配置数据库连接

连接配置由 `properties.properties` 的 `DB_CONN_FILE_TYPE` 决定走哪条路线，两条路线二选一：

**路线 A（默认，=0）：c3p0-config.xml**
- 改 default-config 的 jdbcUrl（库地址＋库名）、user、password。
- 此路线建两个连接池 ds 与 ds2。ds2 取具名配置 `"a"`；**现行 c3p0-config.xml 只有 default-config、没有 "a"**，此时 ds2 不报错、静默回退成与 ds 相同的配置（即两个池同指主库）——单库项目这样没问题；真双库项目（如 DB/TWO 跨库通道）必须在 xml 里补上具名配置 "a" 并指向第二库，否则跨库方向会写错库。

**路线 B（=1）：c3p0.properties**
- 改其中的连接串与账号，password 为 Base64 形态（不是明文）。
- 此路线**只建 ds、ds2 恒为空**：项目里只要有 DB/TWO 通道就必然报错，**用了 DB/TWO 就不能走这条路线**。

Kingbase 变体：包内有 `c3p0-config - kingbase.xml` 示例（Kingbase8 驱动），国产库项目按它改写主配置文件名与内容。

### 4.4 配置实例（properties.properties）

| 键 | 含义 | 实施要点 |
|---|---|---|
| `DVC_TP` | 实例名（通道组名） | 程序按它去 wcs_dvc 拉本实例的通道行。**留空时程序取 exe/jar 文件名（去扩展名）当实例名**——一机多实例就靠这条：复制程序、改文件名即是新实例 |
| `DVC_TABLE` | 通道表名 | 默认 `wcs_dvc`，一般不改 |
| `DB_CONN_FILE_TYPE` | 连接配置路线 | 0＝xml 双池，1＝properties 单池，见 4.3 |
| `app.ui.enabled` | 是否带界面 | 1＝有界面（Windows 现场常用）；0＝无头模式（后台服务），无头模式日志恒记录到文件 |
| `single.instance.lock` | 单实例锁 | 保持 1，靠 config/agent.lock 防同目录重复启动 |
| `SYS` | 授权到期串（加密） | 按项目授权填写；程序每 60 秒校验，到期只置停机标志、各通道自行收尾。填错或解不出时程序有兜底日期，但实施时必须按授权原文核对，不要依赖兜底 |
| `QUERY_CLOSE` | 运行开关 | 保持发布包默认值，不动 |

改完 properties 后必须重启程序才生效，无热加载。

### 4.5 配置通道（wcs_dvc）

一行一个通道，关键列：

| 列 | 说明 |
|---|---|
| `dvc_no` | 通道名（如 plc1、hc46），跨通道总线点名、日志标识都用它，项目内唯一 |
| `DVC_TP` | 所属实例名，与 properties 的 DVC_TP 对应 |
| `COM_TYPE` | 通讯方式（共 22 种，见附录 A），决定装配哪个通道类 |
| `DVC_IP` / `PORT` | 对端地址。注意此列多义：TCP 类是裸 IP（与 PORT 合成地址）；HTTP 类是完整 URL（与 PORT 无关）；入站类只是日志串。按类型填，别套用 |
| `REV_PROC` / `SEND_PROC` | 绑定的接收/发送存储过程名，必须是库里已存在的过程 |
| `REV_BEGIN` / `REV_END` | 多义列：TCP 类是帧头/帧尾；HTTP 类是解密钩子/预处理标记；AMQ 类借存队列名；**HTTPS/CLIENT2 借 REV_BEGIN 作发送模式开关：填 2＝异步并行发送（V4.1.5 起），填 1、空或任意其他值＝同步发送（默认）**；**HTTP/SERVER3 借 REV_END 作鉴权配置：空＝不鉴权、填存储过程名＝过程鉴权、填插件注册名＝插件鉴权（V4.1.6 起，见第 11 节）**。按类型填 |
| `SEND_TIME` / `HEART_TIME` | 轮询间隔 / 心跳与超时（单位随类型不同：TCP 家族心跳按秒、HTTP 客户端按毫秒，填前查附录 A 对应类型）；HTTPS/CLIENT2 异步模式下此值是往线程池投递发送任务的节拍（毫秒），实际吞吐由并发数决定 |
| `THREAD_NUM` | 线程数，0 时程序回落取 CPU 核数，一般按模板填（TCP 家族常用 6）；HTTPS/CLIENT2 异步模式下此值是发送线程池大小（程序兜底 1–32），同步模式不读此列 |
| `DVC_ST` | 子类型/方向位，多数类型有各自语义（如 TCP/CLIENT：1＝默认分帧、4＝直通无帧校验），按类型定版填，不要随手改 |
| `WCS_VERSION` | **版本戳，必须与程序版本全等**，见 5.4 版本门 |
| `isOK` | 启用开关，1 才装配 |

实施顺序：先建行、isOK 先置 0，过程部署完、联调通过一行再启用一行，不要整表一次全开。

### 4.6 业务参数与格口

- 业务开关、阈值类参数统一进 `wcs_mem_config`，不要硬编码进过程默认值；改参数走改表＋按过程约定生效（多数过程每轮读表，个别需重启通道，以项目过程定版为准）。
- 分拣项目先落 `wcs_pos_config` 基线（格口号、plc_to_pos、所属设备），再联调动态目的地。

### 4.7 出站接口选型：对方是 GET 接口时用 HTTP/GET

- 网关出站 HTTP 通道里，HTTP/CLIENT、HTTPS/CLIENT、HTTPS/CLIENT2 全部只发 POST，请求方法写死在通道类里，没有配置项可改。对方接口若是 GET（如极昼 queryPlan），用 POST 打过去对方恒回「请求方式异常」类错误（极昼为 code=999006020），换参数、换正文都没用，必须改用 HTTP/GET 通道。
- HTTP/GET 配置要点：
  - `DVC_IP` 只填基础地址，完整地址由通道按 DVC_IP＋"/"＋SEND 出参 url 拼成；接口路径与查询串写在 url 里（如 `queryPlan?equipmentCode=xxx`）。
  - SEND/REV 过程恒 5 参数（uuid、url、send、code、msg），不看 DVC_ST。
  - SEND 的 send 只放 header 块（名@@值; 形式）并以 ##### 结尾、其后不带正文，通道才整段解析 header；##### 后放了非空正文，header 会被整段忽略且日志无异常。
  - REV 收到的响应是通道合成的 `httpCode=<状态码>;httpMsg=<文本>#####<正文>`，过程先按 ##### 剥前缀再解析正文；读不到响应时 REV 拿到空串，过程要能处理。
  - `HEART_TIME` 是读超时（毫秒）；`SEND_TIME` 是轮询节拍，SEND 出空报文时不发请求，「开机刷新一次」这类业务触发靠过程内的开关门控实现。

## 5. 启动与验证

### 5.1 启动方式

- **exe 路线**（Windows 推荐）：双击 `dWCS-PLC-API.exe`，无控制台黑框，参数读 .vmoptions。
- **jar 路线**：`java -server -Xmx1000m -jar dWCS-PLC-API.jar`（跨现场定版命令；Windows 控制台变体可加 `-Dfile.encoding=utf-8`）。
- **后台托管**：Linux 用 systemd 每实例一个 service（印尼模式：实例改名 jar 后分别建服务、开机自启）；Windows 可用计划任务设开机启动，工作目录必须设为程序目录。

### 5.2 启动过程（程序内部顺序，了解即可）

读 properties → 设 TLS 与日志/连接池配置 → 扫描 config/plugins 加载加密插件 → 抢 agent.lock 单实例锁 → 按 DVC_TP 装配通道 → DB 看门狗每 5 秒探活数据库连接。

### 5.3 启动成功判据

1. 日志里每个启用通道都有装配成功行，无异常堆栈。
2. 有界面模式下状态栏数据库连接为已连接；无头模式看日志的连接状态行。
3. 通道数与 wcs_dvc 中本实例 isOK=1 的行数一致——**少了就是版本门或过程缺失在截断**，见 5.4 与第 7 章。

### 5.4 版本门（重点）

装配时程序按 `dvc_id` **降序**逐行校验：行的 `WCS_VERSION` 与程序 `APP_VERSION` **全等**才装，**遇到第一行不符立即停止，该行及之后（更小 dvc_id）的行全部不装**，且不报醒目错误。

- 症状：程序能启动、数据库连得上，但通道少装甚至一个都没装。
- 实施铁律：**换程序版本，必须同窗口把该实例全部启用行的 WCS_VERSION 刷成新版本号**；多实例共用一个库时，只刷要升级的那个实例的行，不要全表刷——全表刷同一版本会把没升级的老实例刷死。

### 5.5 连通性验证清单

- [ ] 数据库：看门狗无断连告警，日志无连接异常。
- [ ] 每个 TCP 通道：设备侧连接建立，收发各一帧正常（可用配套 PlcSimulator 在本机模拟 PLC 联调）。
- [ ] 每个 HTTP 客户端通道：手动触发一笔业务（如扫码查询），回包正常落库。
- [ ] 被动接口（SERVER2）：同实例多行共用一个监听端口与线程池，逐个 URL 发测试请求验证路由（URL 大小写不敏感；正文上限 10 MB；V4.1.1 起 GET 与 POST 均可，GET 参数会拼成平铺 JSON 走同一过程）。
- [ ] 上行队列：造一条 feedback，确认 SEND 通道按 SEND_TIME 轮询发出。
- [ ] 日志：log 目录下当日日志在写，REV/SEND 记录完整（V4.1.1 起每条只记一遍，且标记带方法如 `REV POST`）。

## 6. 多实例部署

- 一台机器跑多个实例的标准做法：整夹复制 → jar/exe 改名（如 dFEEDBACK、dCLEAN）→ 各自 properties 里 DVC_TP 留空（自动取文件名）或写死各自实例名 → 各实例独立目录、独立日志、独立 agent.lock，互不影响。
- 端口冲突逐项排查：被动接口监听端口、TCP 服务端端口按实例错开；连同一台设备时注意设备侧单连接限制。
- Linux 下每实例一个 systemd 服务，服务名与实例名对应（如 wcs-dplc1），便于单独重启与查状态。

## 7. 升级与回滚

1. 停旧程序（确认通道全部收尾、无在途报文）。
2. 备份旧程序文件夹与 wcs_dvc 本实例行（导一份行数据留底）。
3. 新包整夹替换（config 里的现场连接串、properties 要按现场值改回，不要把联调配置带进生产——发布包 config 默认指向联调环境，不是生产配置）。
4. **同窗口刷版本戳**：本实例全部启用行 WCS_VERSION 改新版本号。
5. 启动后按 5.3/5.5 清单复验，通道数对齐才算完成。
6. 回滚：停新程序 → 恢复旧文件夹 → 版本戳刷回旧版本号 → 启动复验。只换回 jar 不刷戳，版本门照样截断。

## 8. 日常运维

- **日志**：log4j2 按天＋100 MB 滚动，保留 30 天（log4j2.xml 可调）；排查先看 ErrorLog，再看全量 DailyLog 按通道名（dvc_no）过滤。
- **业务日志表 wcs_log**：量大（大项目可达一天 200 万行），框架过程 `sp_wcs_clear_data` 每日把当天以前的行搬到 `wcs_log_bak` 保留 8 天，主表只留当天——查历史报文去 _bak 表。此清理要挂每日计划任务执行。
- **注意**：仓库/发布包自带的 mybackup 脚本是旧项目残留口径（库名写死旧库），新项目部署备份任务时必须改成本项目库名，不要原样启用。
- **数据库备份**：按公司数据库备份规范执行，网关侧无额外要求；恢复演练时注意 wcs_dvc 与过程版本要与程序版本配套恢复。
- **到期管理**：SYS 授权到期前提前续期换串；到期表现是通道陆续自行停摆而不是程序整体退出，发现「程序在跑但通道一个个停了」先查到期。

## 9. 常见问题速查

| 现象 | 先查什么 |
|---|---|
| 程序启动但通道少装/没装 | 版本门：本实例启用行 WCS_VERSION 是否与程序版本全等（5.4）；再查 REV/SEND_PROC 过程是否存在 |
| 连不上数据库 | c3p0 配置的 jdbcUrl/账号；DB_CONN_FILE_TYPE 路线是否选对；网络与 SQL Server 端口 |
| DB/TWO 通道一跑就报错 | 是否误走 DB_CONN_FILE_TYPE=1（ds2 为空）；或 =0 但 c3p0-config.xml 缺具名配置 "a"、ds2 静默指错库 |
| TCP 设备连得上但报文全丢 | REV_BEGIN/REV_END 帧头帧尾与设备实际帧不一致（印尼 BCR1 实测案例：报文完整、配置不符被帧校验丢弃，日志表现为收到原始帧后紧跟丢弃记录） |
| 格口换算不对/为空 | wcs_pos_config 的 plc_to_pos 是否为空或与 PLC 实际上报口径不一致 |
| 被动接口 404/路由不到 | 该行是否与同实例其它 SERVER2 行同组装配（共用端口、种子行取最大 dvc_id）；URL 路径与大小写 |
| 同一报文日志出现两遍 | V4.1.1 之前的已知问题（HttpServer2 双写），升 V4.1.1 已修复；其它通道不应出现 |
| 对方接口回「请求方式异常」（如极昼 999006020） | 多半是拿 POST 通道打了 GET 接口：核对接口文档的请求方法，GET 接口改用 HTTP/GET 通道（见 4.7） |
| 程序重复启动/起不来 | 同目录已有实例在跑（agent.lock）；确认旧进程退出后再启 |
| 通道在跑但业务不处理 | 先看 wcs_tools_feedback 是否积压、SEND_PROC 是否被启用、过程内业务开关（mem 配置）是否打开 |

## 10. 典型业务流程：扫码问址闭环

交叉带分拣最常用的主流程，体现的是网关「多通道接力」的典型用法——三个环节走三个相互独立的通道，实施时逐个通道对位配置：

1. **BCR 把数据传给网关**：包裹过扫码点，BCR 把条码等数据直接传给我们的网关程序，网关经 BCR 接入通道收到数据、调接收过程处理。
2. **网关向上位请求地址**：网关收到数据后，在处理过程中通过另一个通道（如 HTTP 通道）向上位系统请求这个条码的目的地地址，上位回包带回地址。
3. **网关回复 PLC**：获取到地址之后，网关再通过另外一个通道把目的地地址回复给 PLC，PLC 按目的地控制分拣。

实施注意：

- 三个环节是三个独立通道：收 BCR 的通道、问上位的通道（HTTP 或其他方式）、回 PLC 的通道，分别在 wcs_dvc 里配置、分别联调，不要当成一条连接的一问一答。
- 第 2 步的上位接口地址、超时（HEART_TIME，HTTP 客户端按毫秒）按项目接口定版填；上位无应答或回异常时的兜底格口/异常口策略在存储过程里定版，不要在网关程序侧另加逻辑。
- 条码读不到（NoRead）也是这条链的一类输入，兜底去向同样在过程里定版。
- 个别项目目的地不实时问上位、而是本地预置流向（wcs_pos_config 基线＋波次下发），链条第 2 步换成本地查表，其余不变——属于哪种以项目接口清单为准。

## 11. 入站鉴权与鉴权插件开发（HTTP/SERVER3，V4.1.6 起）

被动接口要验调用方身份（如 WMS 调 WCS 须带 token）时用 HTTP/SERVER3：它与 SERVER2 共用同一套路由与业务过程机制，只多一步——业务过程执行前先做鉴权，鉴权不过直接拦截、业务过程根本不会被调到。老接口留在 SERVER2 不动；要鉴权的接口在 wcs_dvc 里另配一行 SERVER3（端口可自选未占用值），调用方地址随端口变化，迁移时同步通知对方。

### 11.1 启用方法

鉴权配在接口路由行的 `REV_END` 列，三种填法：

| REV_END 填法 | 行为 |
|---|---|
| 空 / NULL | 不鉴权，与 SERVER2 行为一致 |
| 存储过程名 | 过程鉴权：判定逻辑在过程里，可改过程不发版 |
| 插件注册名 | 插件鉴权：判定逻辑在插件 jar 里，适合验签等算法型校验 |

判定顺序：先按插件注册名查插件表，命中走插件；未命中按过程名调过程。过程不存在、插件或过程抛异常，一律拦截（fail-closed），回 HTTP 401 与兜底正文 `{"error":"Unauthorized"}`，并记一条 AUTH 日志（含状态码与实际回复正文）。判定只在业务过程之前发生一次，业务过程的 4 参签名、回执口径都不变。

**过程方式的契约**：鉴权过程与业务过程同形 4 参（参数 1 入、2/3/4 出）。入参是网关拼的包装 JSON：`{"headers":{全部请求头},"body":"正文原文"}`（GET 时 body 为 query 参数转成的平铺 JSON）。OUT 第 2 参＝判定正文：空＝放行，非空＝拦截、该值即响应正文。OUT 第 3 参＝HTTP 状态码（可选）：100–599 的合法数字才用，否则兜底 401；放行判定只看第 2 参。典型用法是 token 校验：另配一条申请口路由（URL 如 `/token/apply`，REV_PROC 配申请过程、REV_END 留空），业务路由 REV_END 配校验过程，token 的发放、存储与有效期全在过程与参数表里定版。

### 11.2 鉴权插件开发教程

插件与加密插件同一套机制：实现接口、打成 jar、放 `config/plugins/`，网关启动时扫描加载。鉴权接口是 `com.damon.crypto.ServerAuth`（在 crypto-api.jar 里，与加密接口 MessageEncoder 同包）：

```java
package com.damon.crypto;

public interface ServerAuth {
    // 注册名：路由行 REV_END 填这个名字启用（大小写不敏感）
    String getAuthName();

    // 鉴权判定：返回 null 或空串 = 放行；返回非空 = 拦截，返回值即响应正文（状态码固定 401）
    // url = 请求路径（如 /api/sorter/block/status），method = GET/POST
    // headersJson = 全部请求头拼成的 JSON 对象（每头取第一个值）
    // body = 正文原文（GET 时为 query 参数转成的平铺 JSON）
    String check(String url, String method, String headersJson, String body) throws Exception;
}
```

**完整示例**：固定 Bearer token 校验，注册名 `FIXEDTOKEN`。

```java
package com.damon.auth;

import com.damon.crypto.ServerAuth;

public class FixedTokenAuth implements ServerAuth {

    // 示例值：换成项目约定的 token，或改为从配置文件读取
    private static final String EXPECTED_TOKEN = "change-me";

    @Override
    public String getAuthName() {
        return "FIXEDTOKEN";
    }

    @Override
    public String check(String url, String method, String headersJson, String body) {
        String auth = headerValue(headersJson, "Authorization");
        if (auth == null || auth.isEmpty()) {
            return "{\"error\":\"Unauthorized: missing Authorization header\"}";
        }
        String token = auth.trim();
        if (token.length() > 7 && token.substring(0, 7).equalsIgnoreCase("Bearer ")) {
            token = token.substring(7).trim();
        }
        if (!EXPECTED_TOKEN.equals(token)) {
            return "{\"error\":\"Unauthorized: invalid token\"}";
        }
        return ""; // 返回空 = 放行
    }

    // 从请求头 JSON 里按名取头（大小写不敏感），取不到返回 null
    private static String headerValue(String headersJson, String name) {
        if (headersJson == null) {
            return null;
        }
        String key = "\"" + name + "\"";
        int i = indexOfIgnoreCase(headersJson, key);
        if (i < 0) {
            return null;
        }
        int colon = headersJson.indexOf(':', i + key.length());
        if (colon < 0) {
            return null;
        }
        int start = headersJson.indexOf('"', colon);
        if (start < 0) {
            return null;
        }
        StringBuilder sb = new StringBuilder();
        for (int p = start + 1; p < headersJson.length(); p++) {
            char c = headersJson.charAt(p);
            if (c == '\\' && p + 1 < headersJson.length()) {
                sb.append(headersJson.charAt(++p));
            } else if (c == '"') {
                return sb.toString();
            } else {
                sb.append(c);
            }
        }
        return null;
    }

    private static int indexOfIgnoreCase(String text, String target) {
        for (int i = 0; i + target.length() <= text.length(); i++) {
            if (text.regionMatches(true, i, target, 0, target.length())) {
                return i;
            }
        }
        return -1;
    }
}
```

**登记文件**（缺了它网关扫不到实现类）：在 jar 里放 `META-INF/services/com.damon.crypto.ServerAuth`，内容一行，就是实现类的全限定名：

```
com.damon.auth.FixedTokenAuth
```

**编译打包**：依赖只有 crypto-api.jar，按 Java 8 编译。用 IDEA 时照加密接口工程的做法 Build Artifacts 出 jar 即可；命令行：

```
javac -encoding UTF-8 -cp crypto-api.jar -d classes src/com/damon/auth/FixedTokenAuth.java
jar cf fixed-token-auth.jar -C classes .
```

注意登记文件要一并进 jar（把 `META-INF/services/...` 放在 classes 目录下再打包，或事后用 `jar uf` 补入）。

**部署与验证**：

1. jar 放进 `config/plugins/`，重启网关；启动日志出现 `External auth plugin loaded successfully: [FIXEDTOKEN]` 即加载成功。
2. 接口路由行 com_type 须为 HTTP/SERVER3，REV_END 填 `FIXEDTOKEN`（大小写不敏感）。
3. 验证三发：不带 Authorization 头调 → 401 与示例里的缺头正文；带错 token 调 → 401 invalid token；带对 token 调 → 正常业务响应。拦截时网关日志有一条 `Rejected(401) by FIXEDTOKEN: {正文}`。

**注意事项**：

- check 每个请求都会同步调用，别在里面做慢查询或远程调用，会拖住接口线程池；要查库、查缓存的鉴权用过程方式。
- 返回值就是给调用方看的响应正文，不要把堆栈、SQL 等内部细节写进去。
- check 里能判的情况都用返回值表达；真抛了异常，网关一律按 401＋兜底正文拦截，不会放行。
- 插件方式状态码固定 401；要按情况回不同状态码（如改 403、或 200＋业务码），用过程方式（OUT 第 3 参）。
- 注册名与某个鉴权过程重名时，插件优先。
- 插件只能直接用 JDK 与 crypto-api 的类；要用的第三方库须打进同一个 jar。
- 改了插件 jar 必须重启网关才生效（启动时加载一次）。

## 附录 A 通讯方式速查（22 种 COM_TYPE）

| COM_TYPE | 用途一句话 |
|---|---|
| TCP/CLIENT | 主动连设备（PLC/扫码器），帧头帧尾分帧，最常用 |
| TCP/SERVER | 网关做服务端等设备连入 |
| HTTP/CLIENT、HTTPS/CLIENT、HTTPS/CLIENT2 | 主动调 WMS/平台 HTTP 接口，轮询 feedback 取报文发送，参数形随 DVC_ST 变化；CLIENT2 自 V4.1.5 起支持异步并行发送（REV_BEGIN 填 2 开启） |
| HTTP/GET | 主动调 GET 型接口：DVC_IP＋"/"＋url 拼地址、SEND/REV 恒 5 参数，用法见 4.7 |
| HTTP/PUT | 文件/报文 PUT 上传类通道，URL 由 SEND 过程出参给全路径 |
| HTTP/SERVER、HTTP/SERVER2、HTTP/SERVER3 | 被动接口监听（SERVER2 为现行版：路由表＋过程直调，见 5.5；SERVER3 在其基础上加 REV_END 入站鉴权，V4.1.6 起，见第 11 节） |
| SOAP/CLIENT | 老 WMS WebService（XML 直发） |
| DB | 库内定时作业型（借 SEND_PROC＋SEND_TIME） |
| DB/TWO | 双库搬运，方向由 DVC_ST 定，依赖 ds2 |
| AMQ/UP、AMQ/DOWN | ActiveMQ 上行投递 / 下行消费（队列名存 REV_BEGIN） |
| WS/CLIENT | WebSocket 长连接通道 |
| DPS/RYB、DPS/AIOI | 电子标签/亮灯系统 SDK 通道 |
| LABEL/BT | BarTender 标签打印（DVC_IP 存模板路径） |
| PIC/SCAN | 拍照/扫码一体设备通道 |
| SCRIPT/CLEAN | 定时脚本伪通道（借 DVC_IP 存执行时刻），如每日清数 |
| SCRIPT | 动态脚本通道 |

> 各类型的 REV/SEND 过程参数个数与列语义以网关知识库《03-通道配置-wcs_dvc》与《15-通讯方式行级解读》为准，实施填表前按类型查对，不要跨类型套用。

## 附录 B 上线前检查清单

- [ ] 程序版本与本实例全部启用行 WCS_VERSION 全等
- [ ] config 为生产值（连接串、实例名、授权串），非联调配置
- [ ] DB_CONN_FILE_TYPE 路线与项目通道面匹配（有 DB/TWO 必须 =0 且 xml 有 "a" 或确认单库回退）
- [ ] 每个启用通道的 REV_PROC/SEND_PROC 在库里存在且可执行
- [ ] wcs_pos_config 的 plc_to_pos 非空（分拣项目）
- [ ] TCP 通道帧头帧尾与设备手册/实测帧一致
- [ ] 被动接口端口已放行、逐 URL 测过
- [ ] 插件 jar 已放 config/plugins（加密项目）
- [ ] sp_wcs_clear_data 每日任务已挂，库名已改成本项目
- [ ] 开机自启已设（systemd/计划任务），重启机器实测能自启
- [ ] 旧版本文件夹与 wcs_dvc 行数据已备份，可回滚

---

*V1 依据：网关源码仓库 WCS-WMS-INTERFACE（HEAD f435093 / V4.1.1）与 WCS 知识库定版结论；现场差异以各项目实施记录为准。*
