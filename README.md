# dsh-cow（co-work）

多台 DSH 之间的协同工作插件：**主 DSH 开服务，子 DSH 主动连上来**，用一条
WebSocket 长连接做全双工 JSON 通讯。**只有消息，没有任务层**。

- 主 DSH：监听端口、设置一个共用连接密码，用 `cow_send(peerId, message)` 把消息派给直接下级；`peerId` 是稳定节点标识，`peerName` 是可选显示名；
- 子 DSH：填写主 DSH 地址 + 密码，主动建立并维持长连接，消息直接进入会话输入队列执行；
- **dispatch（异步）**：主 DSH 派消息后立即返回，不等待、不轮询；排队交给 DSH Agent 输入队列。模型收到返回后应继续做别的事，不要 sleep/轮询，对方完成后 complete 会自动注入原会话；
- **complete**：子 DSH 回合结束时插件自动把本轮结论发回，主端以通知注入**派发时的原会话**，
  显示「这条通知触发了本轮回复。」并继续这一轮；通知头带 `peerId`/`peerName`/`replyTo`，正文用消息级边界符包裹；
- **ask / answer**：子 DSH 用 `cow_send(kind="ask")` 向直接上级提问/审批，主 DSH 用
  `cow_send(replyTo=questionId)` 回答；回答回到同一 workspace 映射的子会话，并用消息里的
  `session.id` 继续归属原主会话；不建任务、不发任务 ID；
- **询问由被询问节点的 Agent 处理**：它先自行判断；需要人工决定时调用 `ask_user_question`
  在 DSH 原生界面让用户输入；需要上级拍板时继续向上级 `cow_send(kind="ask")`，再逐级回报。
  COW 状态面板（标题栏含「远端工作台」入口）只显示「询问中」计数，不提供人工回答队列；
- 每条消息都带 `workspace`（id/name/path）、`session`（id/title）与 `approvalMode`；
- **消息 TTL / 死信**：默认有效期 1440 分钟（设置页可改，0 表示不过期）；`cow_send` 可传 `ttlSec`、`idempotencyKey`。过期消息不执行，进入 `$DSH_HOME/cow/dead-letters.json`；`GET/DELETE /api/cow/dead-letters` 可查询/清空。队列超过上限被挤出的消息也记死信。
  子端按 `peerId + workspace.id + session.id` 一一映射子会话：主 DSH 的每个会话都有独立子会话，
  不同会话的上下文不会在子端合并；complete/ask 按每条消息里的主会话 `session.id` 回到对应原会话；同名节点不会串线，改名也不影响在途会话；
- 子 DSH 的 agent preset 可在设置页指定（`agentPreset`），会话会挂到对应工作区；
- TTL 自测：`node scripts/ttl-5s.mjs` 启动两个真实 Channel 实例，先离线 6 秒，验证 5 秒 TTL 消息不执行、进死信，再用未过期消息验证送达，并验证幂等键只执行一次。
- 文件交换支持单个文件、目录递归（`cow_send_file` 传目录）与目录拉取（`cow_pull_dir`），逐文件 sha256 校验；
- 升级用 `cow_upgrade` 向直接下级 **只发一条 `msg.upgrade`**：主端暴露公开插件包下载地址，子端插件自动下载、校验 sha256/包内版本、移除旧包并安装，然后重连；不推文件、不建任务、不等待。要求子端 **>= 1.31.0**。
- **子 DSH 可通过主 DSH 出网**：子端本地 `127.0.0.1` HTTP 代理经独立加密 WebSocket 转发到主端出口；默认只允许公网 80/443，禁止私网；主端/子端各自有开关。DSH 的 `fetch`（LLM、web_search、web_fetch、MCP）和继承代理环境变量的 curl/git/npm 都覆盖；
- 连接握手后启用 **AES-256-GCM 帧级加密**（密钥由共用密码 + 每次连接的 nonce 派生，重连即轮换）；旧客户端不支持时自动回落明文；
- 子 DSH 执行派发会话时的**审批请求自动转给主 DSH**：由主端 Agent 处理，需要人工时在 DSH 原生界面回答「允许一次/拒绝」；超时或上级不可达时 fail-closed，设置页不提供审批队列；
- 仅当输入框第一个字符是 `@` 时，原生 `@` 菜单才显示「COW 子 DSH」组（名字前缀 `COW`）；选择后插入 `[COW_TO {"peerId":"cow_…","peerName":"…"}]` 目标标记，输入框显示为紧凑的 `[COW → 名称]` chip。系统提示规定：Agent 调用 `cow_send` 时只取标记之后的用户文本，不把标记本身、标记前上下文或说明发给子 DSH。
- 侧边栏底部显示本机节点的实例名称、角色与连接状态（COW 插件启用时），点击打开 COW 状态；左侧导航不再单独放「COW状态」入口，避免重复。
- **伴生插件入口**：`ctx.cowRemote` 提供 `send / onEvent / listPeers / getPeer / status / collectTopology`，供 `dsh-cow-remote` 等伴生插件使用；不暴露内部 Channel。
- **打开子 DSH Web**：子端在 `hello/welcome` 的 node 里带 `webUrl`（其 DSH Web 地址）；主端节点树、节点列表里对在线子节点显示「打开 Web」。直接打开子端地址，不做隧道；网络不通就是打不开。
- 点击底部节点按钮打开 **COW 状态** 面板：本机版本可点击下载插件包；版本/在线/加密/询问中/活动统计、可拖拽缩放节点拓扑、连接明细（方向、连接时间、最近心跳、UUID）、活动时间线筛选（含发送者 → 接收者），每 4 秒刷新；设置页默认只展示节点名称、子会话 preset、工作区、连接密码与上级配置，监听/文件/说明在高级设置。

## 配置

设置 → dsh-cow：

- **节点配置**：节点名称、部门、姓名、能力说明、工作区根目录（数据目录，默认是用户主目录下的 `~/.dsh/.dsh-cow-root`，由代码按平台解析；留空保存也回落到它）、子会话 agent preset、文件上限；
- **作为主 DSH**：监听地址/端口、连接密码（至少 12 位）；节点只保留在线连接，**上线即显示、离线即删除**，历史离线节点不再展示；
- **作为子 DSH**：上级地址（`ws://host:port/cow/v1/channel` 或 `http://host:port/cow/v1`）、密码；保存后自动建立长连接并断线重连；
- 工作区根内的路径才能作为子会话工作目录；主端路径在本机不可用时，落到第一个根目录下的工作区同名目录；
- 局域网发现：主端可开启 UDP 60002 响应；子端设置页「扫描局域网」列出候选主 DSH，选择后仍需输入密码；纯 Node dgram/os，无第三方依赖。
- 下级拓扑采集：只沿「下级」方向逐级发 `topo.req`，子树用 `topo.res` 回传；不向上调查父节点。COW 状态页「完整拓扑」按层级展开，只展示当前在线节点。
- 网络出口代理：主端「允许直接子 DSH 通过本机访问网络」，子端「通过主 DSH 上网」；在线节点卡片显示「代理出口」TAG（允许下级通过本机上网）与「走代理」TAG（自己通过上级上网），都与 E2E 并列；默认只放行公网 80/443，私网必须显式开启并配置白名单；子端状态会显示代理端口/生效方式。若中间节点自己也有上级且开启了代理，下级流量会自动沿组织树继续向上转发（C→A→B→…），直到有上级可出网的节点。COW 状态页新增「代理」tab，显示工作状态与最近 n 条代理日志（默认 50，可配 10–200）。
- 设置页分「节点 / 作为主 DSH / 作为子 DSH」三个 tab；主端 tab 有「网络出口代理」开关/白名单/私网开关，子端 tab 有「通过主 DSH 上网」开关；同一套配置也放在 COW 状态页的「配置」tab 中；连接密码支持显示/隐藏、生成 32 字节随机密钥与强度提示；主端连接地址可一键复制；有未保存修改时会提示。

## 协议（cow/v1，JSON over WebSocket）

端点：`/cow/v1/channel`，密码通过挑战—应答（或 `Authorization: Bearer <password>`）在升级握手时校验。

| 帧 | 方向 | 说明 |
|---|---|---|
| `auth.challenge` | 接受方 → 拨号方 | 挑战：nonce + salt |
| `hello` / `welcome` | 双向 | peerId、名称、版本、proof、ack 水位 |
| `msg.dispatch` | 主 → 子 | 派消息：messageId、text、**peerId + peerName**、workspace、session、approvalMode |
| `msg.complete` | 子 → 主 | 回合结束：replyTo、text（本轮结论）、peerId、peerName、workspace、session |
| `msg.ask` | 子 → 主 | 提问/审批：questionId、text、options[]、peerId、peerName、workspace、session |
| `msg.answer` | 主 → 子 | 回答：replyTo（questionId）、text、peerId、peerName |
| `file.*` | 双向 | 文件/目录分块传输、断点续传、目录清单 |
| `peer.message` | 双向 | 协作消息 |
| `msg.upgrade` | 主 → 子 | 升级控制：messageId、package{name,version,url,sha256} |
| `msg.upgrade.result` | 子 → 主 | 升级状态：installing / installed / current / failed |
| `GET /cow/v1/plugin/package` | 主端 HTTP | 公开下载插件包；升级消息里携带 URL |
| `GET /api/cow/package` | 主端同源 | 浏览器「本机版本」链接触发的插件包下载 |
| `ping` / `pong` | 双向 | 心跳（20s），断线自动退避重连 |

消息封套、complete/ask/answer 语义与文件事件详见 [docs/protocol.md](docs/protocol.md)。

## 拓扑（一父多子，无深度概念）

- 每个节点只有**直接上级**与**直接下级**，不存在全局层级/depth；每个节点只认识自己的一级邻居。
- 父节点若发现连入的 peerId 正是自己的直接上级，会拒绝把它再当作下级接入（避免互为上下级）。
- dispatch 与文件只能发给直接下级，不能派回上级；ask 只能发给直接上级。

## 一键接入子节点

```sh
node scripts/join-child.mjs --home ~/.dsh-childA --name "子DSH-A" \
  --parent ws://<主DSH地址>:59999/cow/v1/channel --password <主DSH连接密码> \
  --root ~/cow-workspaces/A --launch
```

脚本会创建独立 `DSH_HOME`（web profile + 本地 dsh-cow 插件）、写入节点身份与上级地址、复制当前用户的模型凭据（`--no-credentials` 可关闭），并可选后台启动。密码策略是**每个节点各自设置**：子节点用上级的密码；中间节点的下级用中间节点自己的密码（在主 DSH 页配置）。

## 工具

- `cow_status`：本机状态、连接数、待回答询问；
- `cow_peers`：节点列表（在线状态、版本、说明）；
- `cow_send`：发消息。目标节点用 `peerId`（稳定节点标识，cow_…）指定；`peerName` 可选，仅作显示名提示（名称可能随时变化，不参与路由/校验）；默认 `kind=dispatch` 派给直接下级并立即返回（异步，不要等待/轮询；complete 会自动注入原会话）；`kind=ask` 向直接上级提问并等待回答；带 `replyTo` 时回答提问（回到子会话）；
- `cow_doctor`：生成本机诊断包（版本/配置/加密状态/文件统计/活动），返回 JSON 路径；
- `cow_send_file` / `cow_receive_file`：发/取文件（单个或目录、断点续传、sha256），用 `peerId` 指定节点；
- `cow_pull_dir`：拉取远端整个目录（`peerId`）；
- `cow_upgrade`：向直接下级发送升级消息，主端暴露当前插件包公开下载地址（`url` 可覆盖为外部包，需同时给 `sha256`/`version`；`baseUrl` 可覆盖本机包的公网/局域网地址前缀）；
- `cow_cancel_file` / `cow_set_file_policy`：取消传输 / 调整对端文件策略。

## 已知限制

- 事件至少一次投递，接收方去重窗口为内存 512 条；进程重启后窗口清空。
- 通道业务帧已用 AES-256-GCM 加密；握手帧仍是明文，密码强度决定抗离线猜测能力，跨公网建议随机密钥 + 隧道。
- 待回答询问只保存在内存，进程重启会丢失。
- 文件按文件顺序传输，不做带宽限制；目录很大时会占用较长时间。
- 子会话并发由 DSH Agent 输入队列决定，dsh-cow 不额外限流。
- 发件箱每节点最多 300 条，超出会丢最旧；节点长时间离线时消息可能丢失。
- 子会话与主会话一一对应：同一工作区的不同主会话也会各自创建子会话；旧版本遗留的合并子会话不会被新消息复用。
- complete 按 messageId 抽取对应回合；若多条 dispatch 被 DSH 合并进同一轮，无法再按消息切分。
- 自动升级等于让主端在子端安装代码；子端会校验 sha256 和包内版本，但没有人工确认，只应对可信主端启用。
- COW 状态面板的「本机版本」显示**内存中运行**的版本；若磁盘已安装更新但 HMR 未重载，会显示「已安装 vX · 重启后生效」，不会把磁盘版本冒充运行版本。

## 安装

```bash
dsh plugin --profile desktop add link:/path/to/dsh-cow
```

## 开发

```bash
node scripts/build-client.mjs   # 打包设置页
node --test test/*.test.mjs     # 单元 + WebSocket 集成测试
```

设计评审与开源方案对比：[docs/design-review-2026-11.md](docs/design-review-2026-11.md)；A2A 迁移可行性：[docs/a2a-migration-assessment.md](docs/a2a-migration-assessment.md)。

状态文件在 `$DSH_HOME/cow/`（instance.json、settings.json、channel-*.json）；节点表只在内存，`peers.json` 不再持久化。
