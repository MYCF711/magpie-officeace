## 0.3.9 — 2026-12-05

**给带工具调用的请求默认加 `tool_stream: true`（#54）：GLM-5.x 会把 `delta.tool_calls` 憋到整段参数
生成完才发，生成超过约 60 s 就撞上网关空闲超时，连接被切断 —— 下游已收到字节，宿主无法透明重试，
agent 每次都在同一个地方再断一次。**

- **实测（本机 0.3.8 + `glm-5.3-flash`，走插件自己的 `loader.fetch`）**：600 行 `write_file`，
  不带该参数时**最大静默 43.3 s**、67 个 chunk，参数在最后一块一次到达；带上之后
  **最大静默 1.0 s**、3630 个 chunk，而且整轮更快（46.7 s → 41.5 s）。
- **五个模型都 200**：`glm-5.3-flash` / `GLM-5.2` / `kimi-k3` / `deepseek-v4.1-flash-1017` /
  `openpangu-2.1-pro`，带上这个参数无一被拒。
- **非流式（fold）路径不受影响**：同一请求带与不带都返回 `tool_calls=1`、`arguments` 3617 B、
  JSON 可解析且完整。
- **无 tools 时不加**（没有工具它没有意义），**调用方显式设了 `tool_stream: false` 就不覆盖**。

## 0.3.8 — 2026-12-03

**修复 0.3.6 起「续期成功却没落盘」：`persistCredential` 传的是扁平对象，而宿主只认 OpenCode SDK 的 `{ path: { id }, body }` —— 新凭据一个字节都没存，下一次 `auth.refresh` 照样 `STS5.1806`，用户只能重新登录。**

- **调用形状**：`client.auth.set({ path: { id: "officeace" }, body })`。`host.js` 的 `makeClient`
  用 `opts?.path?.id ?? opts?.id ?? opts?.providerID` 取 key、`opts?.body ?? opts?.auth` 取记录，
  **两个都拿不到就什么都不做，仍然回 `{ data: true }`** —— 所以 0.3.6/0.3.7 既不报错也没有日志，
  看上去像保存成功了。同包的 `src/codearts` 一直用的是正确形状。
- **异步失败要接住**：`auth.set` 返回 Promise，原来的 `try/catch` 只拦同步异常。
- **测试的假宿主改成照宿主规矩办事**：拿不到 `path.id`/`body` 就不记录。这条改动让 #58 的测试
  在错误实现下真的会红 —— 已验证回退成扁平形状时 `chat renew` 那条立刻失败。
- 贡献者 [@cy078891](https://github.com/cy078891) 定位并提交（PR #63），附 magpie 宿主源码依据。

## 0.3.7 — 2026-12-01

**修复对象形式 `tool_choice` 一律 400（issue #61）：Responses API 的调用方在「必须调用某个工具」时下发的就是这个形状，而码道路由只接受字符串形式 —— 整轮被拒，还被映射成 502 交给 magpie 做 failover，一路重试到预算耗尽（报告人实测 28 次、每次 1m40s–3m）。**

- **`sanitizeUnsupportedParams()` 把对象形式的 `tool_choice` 折成 `"required"`**：这是上游唯一接受、
  且保住「必须调工具」语义的形式。实测（`speed`，用不需要工具的提示词）：`"auto"` 直接作答、
  **不调用**工具；`"required"` 强制调用、`tool_calls=1`；legacy `function_call: {name}` 回 200
  但被**静默忽略**。
- **同时丢弃对象形式的 legacy `function_call`**：它既然被忽略，留着只会让调用方以为工具被强制了。
- 位置在 `shortenToolNames()` 之后（`prepareChatBody` 原有顺序）：工具名截断先跑完，再把整个
  `tool_choice` 折成字符串，两条逻辑互不打架。
- 顺带修一条时间炸弹测试：`tests/trial-auto.test.mjs` 里写死的 `expired_time: 2026-11-30`
  到期后会让两条断言与代码无关地变红（本机 2026-12-01 起已经红了，`main` 上同样 2 fail）。
- 定位与取舍依据来自 [@ywolang000](https://github.com/ywolang000) 在 #61 里的实测矩阵
  （五模型同码、`"required"` 强制调用而 `"auto"` 不调、转换必须排在 `shortenToolNames` 之后）。

## 0.3.6 — 2026-11-29

**修复续期后凭据没写回（#58）与 `APIG.1009` 被当成登录失效（#59）。**

- **#58 续期后调用未定义的 `save()`**：`loader` 的 `renew` 与 `checkin` 的临期续期都调了 `save()`，
  而这个函数在文件里根本不存在 —— 续期一成功，旧 refresh_token 已在服务端作废，新的一份却没交给
  宿主，宿主手里留着作废的 token，下一次 `auth.refresh` 直接 `STS5.1806`，只能重新登录。
  现在两处都走 `persistCredential()`（`client.auth.set`），并在 `refreshOnce` 的 `persist` 回调里
  **STS 成功即刻**落盘，不等 modelInfo。签到的空 `catch` 也补上了日志。
- **#59 `APIG.1009` 不再报 `signIn: "expired"`**：`/v2/models` 走的是 `modelAppKey:modelAppSecret`
  Basic 认证，与 OAuth/STS 登录态无关。`fetchCatalog()` 现在保留响应正文与条目代码，`models()`
  遇到 `APIG.1009` 只退回静态表、不再把账号标成「需要重新登录」。对话侧 `diagnose()` 同步改成
  「模型密钥被拒，不是登录失效」。
- 回归：`tests/maas.test.mjs` 新增 3 条 —— 续期成功必须有 `client.auth.set` 且带新 refresh_token；
  `/v2/models` 401 `APIG.1009` 退回静态表且不抛 `signIn`。

## 0.3.5 — 2026-11-26

**修复自动更新的孤儿锁与失败静默（issue #55）：更新子进程挂住或插件宿主重启后，锁永久留存、
节流永不生效，于是每次插件重载都再起一个 `magpie plugin update` —— 实测单日吃掉 ~90GB 计费流量。**

- **锁改为按子进程 PID 判定存活**：`takeLock` 现在写 `{ pid, child, at }`；`lockHeld` 依次看
  `child`（`magpie plugin update` 子进程）→ `pid`（插件进程）的存活（`process.kill(pid, 0)`，
  `EPERM` 算活着），两者都没有才退回时间戳。持有者死了 = 孤儿锁，**立刻接管**，不再等 10 分钟
  「自愈」—— 旧逻辑在持有者死亡后的那 10 分钟里仍然会挡住更新，10 分钟后又会与还在跑的子进程
  并发。接管时新锁记 `tookOver`，排障能看出接的是谁的锁。
- **`spawn` 之后立刻写 `lastAttempt`**（这是风暴的直接放大器）：旧写法只在 `exit` 回调里写，
  子进程挂住时那回调永不触发，6 小时节流形同虚设 ⇒ 每次插件重载都再 spawn 一个全量
  `plugin update`。现在 spawn 完就写，`state.childPid` 一并记下。
- **看门狗**：父进程还活着时，`LOCK_MS`（10 分钟）超时就 `kill` 子进程、释放锁，记
  `reason: "timeout"`。
- **`writeAutoState` 不再完全静默**：返回布尔，写失败这件事本身要能查（写失败 = 节流失效）。
- 本机实测：`~/.cache/magpie/officeace-auto-update.lock` 里那把 `{"pid":60772,…}`（2026-11-20
  留下、进程已死 143 小时）在新判定下是 `lockHeld=false` —— **因为持有者死了**，而不是因为过期。

## 0.3.4 — 2026-11-20

**重新打包 0.3.3：同一个版本号不会让已装的 magpie 重拉代码，三处边界修复到不了用户手里。**

- **内容与 0.3.3 完全相同**：`runsOut` 夹到承载窗口自己的剩余；`.trial` 桶（不带到期时间）也算活桶；
  每个活动桶各自带自己的失效时刻。
- **为什么必须换版本号**：`github:` 安装按 `package.json` 的 `version` 判缓存，同版本号重装会命中
  bun 缓存 —— 本机装的就是 `@GH@MYCF711-magpie-officeace-34570bd`（只有 #48），`magpie plugin list`
  却显示 0.3.3。见 AGENTS.md 坑表第 13 条。

## 0.3.3 — 2026-11-20

**修复 OfficeAce 每日签到积分在「到期前用完 / Use before expiry」里被 30 天套餐桶压住。**

- **最长命窗口带上最快作废的桶**：OfficeAce 把套餐桶和签到桶做成两个独立窗口。50 分今天（约 4 小时后，实际是 5→4→3 的倒计时）作废，300 分 30 天后才到期；magpie 按每个窗口取最紧的 pace，30 天的 0.139 会压掉当天的 25。现在把签到桶的剩余量和到期时刻挂到**到期最晚**的窗口的 `runsOutAt` / `runsOut`，magpie 会把它折进这个窗口的 pace，50 分先被烧掉；各窗口自己的 `resetsAt` 不变，卡片显示不变。
- **用完的桶不把账号归零**：签到桶烧完后仍是一个 `used: 100` 的窗口，会把账号 pace 变成 0、掉进「已用完」层。现在只要有活着的桶，就把剩余为 0 的桶标 `aside` 收进折叠区；全部用完时仍保留已用尽的读数，不会把空号当成新号。
- **`runsOut` 夹到主窗口自己的剩余**：失效量取「最快作废那桶的剩余」与该窗口自身剩余的最小值，与 codearts 的 `Math.min(lapse.credit, left)` 同构 —— 否则主窗口只剩 5 分时会报「50 分即将失效」。
- **`.trial` 桶（不带到期时间）也算活桶**：它不进 `runsOutAt` 的挑选（没有到期时刻可挂），但能阻止「用完的签到桶把账号归零」—— 只有体验版 + 签到桶的账号同样受修。
- **每个活动桶各自带上自己的失效时刻**：主窗口一次只能承载一个 `runsOutAt`，同时有「签到 50 分（今天）」和「周末加码 300 分（明天）」时第二批会丢。现在每个还有剩余、没到期的活动桶都给自己带 `runsOutAt` / `runsOut`；主窗口仍承载最早那批，它烧完后改承载下一批（失效量跟着换）。
- 回归：`tests/maas.test.mjs` 新增用例 —— 月窗口记住签到桶的 50 分/到期时刻；签到桶用完变 `aside`，月窗口不再挂 `runsOut`；主窗口只剩 5 分时 `runsOut` 夹到 5；只有 `.trial` 桶时签到桶同样收进折叠区；双活动桶各自带失效时刻、最早那批烧完后主窗口改挂下一批。

## 0.3.2 — 2026-11-15

**修复码道 CodeArts 真实对话稳定 400 `InferHub.001001005.400`：连续两条 user 消息被拒。**

- **根因是轮次形状，不是参数**：`/api/v1` 只收严格 `user` / `assistant` 交替的对话。实测
  （同一账号、同一模型、body ≈ 120 B，逐项只改形状）：`[user:"hi"]` 200、
  `[user:"hi",user:"hello"]` **3/3 400**、`[user:"hi\n\nhello"]` 200、
  `[user,assistant,user]` 200、`[developer,user,user]` 与 `[system,user,user]` 400。
  换成中性长文（2×300 到 3×10000 字符）同样 400，单条 30000 字符反而 200 ——
  排除长度、内容与角色名，只剩「两条 user 相邻」。
- **签名前合并相邻同 role 消息**：`prepareChatBody` 新增 `mergeConsecutiveTurns`，把连续的
  `user` / `system` / `developer` / `assistant`（不带 `tool_calls` / `function_call`）用
  `\n\n` 拼成一条；多模态 `content` parts 直接拼接。`tool` 消息与带 `tool_calls` 的 assistant
  **永不合并** —— 它们靠 `tool_call_id` 配对。合并无损：调用方说的每个字都还在。
- **端到端复验**：归档里那条真实失败请求（117 KB、7 条消息、57 个 tools、
  `max_completion_tokens=128000`）经 `prepareChatBody` 处理后重放 → **200**；修复前是 400，
  智能路由在同一请求上 15 次全失败（5 个账号 × 3 轮）。
- 回归：`tests/codearts.test.mjs` 新增五个用例 ——「连续同 role 合并」「已交替不动」
  「tool_calls 不合并」「多模态 parts 拼接」「prepareChatBody 输出已合并」。

## 0.3.1 — 2026-11-14

**修复码道 CodeArts 聊天稳定 400 `InferHub.001001005.400`（The request param is invalid）。**

- **输出上限按 /api/v1 收紧到 32000**：`MAX_OUTPUT_TOKENS` 从 `65536`（/api/v2 的范围）改为 `32000`。
  实测（2026-11-13，同一账号、同一 STS 签名，deepseek-v4.1-flash / kimi-k3.1-pro / glm-5.3 /
  openpangu-2.0-pro 四个模型一致）：`max_tokens` 32000 回 200，32001–32768 回
  `InferHub.001001005.400`（约 0.3 s，生成前校验）。模型目录 `GET /v1/model/builtin` 自报的
  65536 不是聊天端的值，不能直接当 `max_tokens` 上报给宿主或下游客户端。
- **额外两族参数同样会被 /api/v1 拒（同一个错误码）**，现在在签名前就地清洗：
  `seed` 只放行 0 / 1（其它值 `42`、`"42"`、`42.0`、`-1`、`2048`… 都 400，实测 3/3），
  `stop` 只收单个字符串（数组形态 `["\n"]`、`["x","y"]`、甚至 `[]` 都 400，实测 3/3）。
  单元素数组按同义转成字符串；空数组 / 多元素数组无法表达则丢弃。注：`stream: false`
  的折叠路径会把 `seed` 丢掉，所以非流式调用掩盖了 `seed` 这一族，`stop` 数组则仍然 400。
- **`max_completion_tokens` 与 `max_tokens` 同样按 32000 夹**。本机配对复测进一步确认：
  `max_tokens=32000` 为 200、`32001/65536` 为 400；同一模型当前的 `max_completion_tokens=32001/65536`
  仍可为 200。真正让真实对话失败的是宿主按旧目录额外写入的 `max_tokens=65536`；两个键都夹可避免形状差异。
- **泛化 400 正确交给智能路由**：请求适配后仍出现 `InferHub.001001005.400` 且文案是
  `The request param is invalid, Please check it` 时，无论 HTTP 400 还是 200 SSE 内的错误事件，
  都按 scaffold 返回 **502** 让 magpie 换号/换模型；`RANGE_VALIDATOR` 等明确客户端错误仍为 400。
- **流式回答不再为空**：上游 `choices[].text` 是截至目前全文的累积快照，不是逐块增量；
  折流只取新增后缀（非前缀则整体替换），流式转发重写为标准 `delta.content`，旧 delta 形状继续兼容。
  这修复了参数 400 修好后仍可能出现的 `200 + content:""`。
- **贡献保留**：参数矩阵与修复来自 **@Muki182** 的 PR **#40**（原始提交 **a551bf2**）；
  快照适配来自 **@rwjxrj** 的 PR **#35**（原始提交 **298b200**）。发布提交以 `Co-authored-by`
  记录两位作者并保留原 PR / SHA 引用；只选取快照相关代码，不带入旧版 `normalizeMessages` / 版本号改动。
- 回归：`tests/codearts.test.mjs` 新增「上限钉死 32000」「seed / stop 清洗」及真实错误形状测试；钉住
  `MAX_OUTPUT_TOKENS === 32000`，防止以后又改回 65536。

## 0.3.0 — 2026-11-13

**CodeArts 自动邀请 + 签到契约；OfficeAce 第二登录入口 + 一次性隔离窗口。**

- **第二登录入口**：`auth.methods` 现在是两个入口 —— 主入口「华为云账号」保持原行为
  （先复用 OfficeAce 客户端登录态 / 已保存凭据，都不行才走华为云 OAuth）；第二入口
  「添加其他华为云账号」**跳过凭据复用探测**，直接走华为云 OAuth。
- **一次性隔离窗口**：第二入口每次点击都用 `mkdtemp` 在系统临时目录建一份全新的 Chromium
  `--user-data-dir`（`officeace-isolated-login-*`），不读、不复制、不删除日常浏览器的
  profile / Cookie / LocalStorage，也不开 CDP 调试端口；返回 `opened: true`（插件自己开窗，
  宿主不再用系统浏览器）；OAuth 完成 / 失败 / 取消都在 `callback` 的 `finally` 里关掉**本次**
  进程并删除**本次**临时目录；启动失败如实返回失败，不回退日常浏览器，并 `close()` 取消授权码轮询。
  实现见 `src/isolated-login.mjs`，回归见 `tests/isolated-login.test.mjs`（18 条，含 Linux 事件循环
  必须 ref 等待定时器的独立 Node 进程回归，以及 Windows/POSIX 浏览器路径名兼容）、`tests/add-account.test.mjs`（3 条）与 `tests/login-cancel.test.mjs`。
- **签到归属写清**：「每日自动签到」开关（magpie 设置 → 用量）与每账号行的「立即签到」按钮
  由 **magpie 宿主**在插件实现 `auth.checkin` 时提供；插件**不写定时器**、**不新增重复开关**，
  只实现 `auth.checkin` 的一次领取（临期先续期；今天已经领过也按最新契约返回 `claimed` + `credit:0`，不重复记账）。
- **贡献保留**：Issue #31 的根因（日常浏览器会话让「加号」静默换回旧账号）与第二入口建议
  来自 **@manjughosa**；基础修复与回归（两个入口的拆分、`tests/add-account.test.mjs`、
  `tests/maas.test.mjs` 的两入口断言）来自保留 PR **#37** 的 commit **12dc8ea**；本次在其上
  补齐一次性隔离窗口（`src/isolated-login.mjs` + `authorize({ isolated: true })` 接线）。
- **CodeArts 邀请模式**：新增 `auth.options[].invite_mode`（默认关、`placement:"top"`）。关闭时使用
  最新注册账号的邀请链接，没码则在 `ask()` 阶段通过官方 `INVITE_USER` 活动与
  `POST /v1/ops/invite/generate`（`channel:"WEB"`）取码，失败回退上一个可用账号再到预留码；
  开启时只使用 magpie「Make first」首选账号，失败只回预留。新账号 OAuth 成功后用
  `confirm-by-code` 建立邀请关系；登录前已存在的账号重登跳过确认，失败不影响登录。协议与接线回归见
  `tests/codearts-invite.test.mjs`（36 条）与 `tests/codearts-invite-wire.test.mjs`（5 条）。
- **边界**：邀请能力仅属于 CodeArts；OfficeAce 域没有对应协议，未伪造同名选项或端点。
- **贡献历史随本 PR 一起合并**：PR #37 的原始提交 `12dc8ea` 直接作为本分支基座，后续功能与
  隔离修复追加在其上，以 merge commit 合入，保留作者与提交历史，而不是只复制代码文本。

## 0.2.9 — 2026-11-10

- **修复码道 CodeArts 聊天返回 `400 InferHub.APIG.0101.404`**：聊天基址从 `/api/v2` 切换到已发布的 `/api/v1`。同一账号、同一模型、同一签名逻辑的隔离 A/B 中，v2 返回上述 400，v1 返回 200 并回显 `deepseek-v4.1-flash`；新增固定端点的防回归测试。
- **公开仓库与 npm 包脱敏**：真实凭据前缀、订单号、非示例手机尾号、IAM / 租户 / 网关标识统一替换为合成夹具；协议字段形状与平台功能常量保持不变。

## 0.2.8 — 2026-11-05

**图标里的 `HUAWEI` 文字提亮**

华为官方图是红色花瓣 + 黑色 `HUAWEI` 文字；深色主题下花瓣看得见、文字是黑的。现在把黑色部分提到 `#e5e7eb`（浅灰），红色保留，裁边后撑满 96×96。

## 0.2.7 — 2026-11-05

**卡片图标换成华为云官方图；`magpie.summary` 改成按语言的对象**

- 图标：原来是手工 PNG 的旧版，现用 `www.huaweicloud.com` 的官方 96×96 图，等比放到
  128×128 透明画布内嵌为 data URI（9.9 KB），在 magpie 的 36×36 圆角格子里不留底板边。
- `magpie.summary` 由字符串改成 `{"zh": …, "en": …}`。yetone/magpie#394 的 `ownSummary`
  读的是 `map[string]string`，字符串会被整个丢掉——所以 **0.2.6 之前即使写了 summary，
  卡片上也显示不出来**；改成对象后中英各一（153 B / 157 B，上限 300）。

## 0.2.6 — 2026-11-04

**出站 UA 全部换成官方客户端 UA（同步脚手架 0.3.10 的坑表第 38 条）**

- 上游网关按 `<product>/<version>` 形态识别「第三方客户端」，命中即回
  `403 {"error_code":"TM.00000001","error_msg":"网络繁忙，请稍后重试"}`；而 magpie 给插件宿主
  的 UA 固定是 `magpie/<version>`，插件不显式覆盖就原样透传，同样命中
- 本仓库所有打上游的出站点改为显式带**官方客户端** UA；不再出现 `<包名>/<版本号>`、
  `node`、`Bun/…` 或截断的 Mozilla
- 新增 `scripts/check-ua.mjs`（`npm run check:ua`，0 = 合规）、`AGENTS.md` 坑表第 15 条、
  `CHECKLIST.md` 的 UA 勾选项

## 0.2.5 — 2026-10-31

- **码道 CodeArts 图标四角透明**：源图是带黑色圆角底的方块，之前按方裁切把四角外的黑色带进了画布，放进 magpie 圆角格子后四角露黑。现在按 24 px 圆角 alpha 遮罩（对应源图 18/96）把圆角外全部置为 alpha=0，四角像素 `(0,0,0,0)`，内容 bbox 仍为 `(0,0,128,128)`。

## 0.2.4 — 2026-10-31

- **图标改为满格（无 margin）**：`华为云 HUAWEI` 卡片图标去掉四周 padding（花瓣按宽度铺满 128×128，上下按比例留透明）；`码道 CodeArts` 重新按圆角方块的真实边界裁切（x 40–136 / y 72–168），不再带上方的黑色条带；`果办 OfficeAce` 原本就是满格，未动。三者都是 128×128 透明 PNG data URI。

## 0.2.3 — 2026-10-31

- **显示名改用 `magpie.name`，包名回到 slug**：`package.json.name` = `magpie-officeace`（bun 依赖键不再含空格/中文，`magpie plugin update` 不再报 `unrecognised dependency format`）；显示名放在 `magpie.name` = **华为云 HUAWEI**，并由 `magpie.summary` 说明双 provider。`magpie plugin list`/GUI 卡片按 `magpie.name` 显示；provider 名保持 `码道 CodeArts` / `果办 OfficeAce`，图标保持 0.2.2 的三级设置。

## 0.2.2 — 2026-10-31

- **图标分三级**：插件卡片图标（`package.json` 的 `magpie.icon`）改为**华为云 HUAWEI** 的红色花瓣标志；`codearts` provider 用**码道 CodeArts** 的方形标志（客户端素材裁切，128×128）；`officeace` provider 保留原来的果办橙色图标。没有独立图标的 provider 会回退到插件级（华为云）。两处 data URI 都远小于 magpie 的 1 MB 上限。

## 0.2.1 — 2026-10-31

- **英文部分照抄官方品牌字样**：`华为云 HUAWEI`（HUAWEI 全大写）、`码道 CodeArts`、`果办 OfficeAce` —— 与华为云官网首屏/产品页一致。
- **显示名调整（只改显示，不改包名/provider id）**：卡片标题从 `OfficeAce` 改为 **`华为云 HUAWEI`**（`package.json.name`，git 安装时它就是卡片标题；npm 包名仍是 `officeace-auth`，已装用户不用重装）。provider 名称：`officeace` → **果办 OfficeAce**，`codearts` → **码道 CodeArts**。`registry-entry.json` 的 `name`/`providers`/摘要同步更新（现在列出两个 provider）。
- **模型别名去重**：CodeArts 的 agent 列表同时给出 `deepseek-v4.1-flash` 与 `deepseek-v4.1-flash-1017`（同一模型、同名同倍率），以前两条都列。现在按 `normalizeModelId` 的基名去重：账号 benefit/注册 id 优先，否则保留裸 id —— 实测该账号 10 → 9 条。
- **可读的账号名**：`codearts` 的 `usage().user` 有手机号就显示打码手机号，否则显示 accountId 尾 6 位（`…543210`），不再出现完整 `iam::…`；`officeace` 同样加了尾 6 位兜底。
- **插件自动更新**：magpie 只自动更新 `@magpie-community/*`；本包复刻 `magicrew` 的 `src/auto-maintenance.mjs` —— 读 `plugin-updates.json` 的 `waiting`，调 `magpie plugin update`，成功后补 `updated[]`（「已自动更新」徽章读它）。找不到 magpie exe 时静默记 `no-magpie-exe`。
- **核实「officeace 模型 14 → 7」不是回退**：`src/models.mjs` 自 0.1.20 起未变；同一台机器、同一账号 138****8000，装 0.1.26 与 0.2.0 跑 `magpie plugin list` 都是 **7 models**。7 是设计值（`/v1/model-token-rates` 白名单 ∩ `/v2/models` 目录，README 与 internals 都写 7）。14 只可能是旧构建/旧缓存（静态表 10 ∪ 实时 7 去重后正好 14），不是本次合并引入的。

## 0.2.0 — 2026-10-31

- **合并双平台：一个包同时提供 `officeace` + `codearts` 两个 provider** —— 包名/目录仍是 `magpie-officeace`，两个 provider id 不变（现有 `plugin-auth.json` 记录无需重登）。`codearts`（华为云码道）提供 OAuth 登录、模型目录/额度/每日领取签到，代码在 `src/codearts/index.mjs`；`officeace` 保留 0.1.26 的全部能力（client-subscription 自动接模型、个人体验版自动领取、OfficeAce 客户端登录态复用、MaaS 标记语义）。登录入口统一走 `src/login-method.mjs`（当前浏览器实现，后续可接内置登录）。

## 0.1.26 — 2026-10-31

- **新增：缺「个人体验版」时自动免费开通** —— `usage()`（首次读额度）与 `authorize()`（登录后/复用客户端登录态时）会检查 `GET /v1/subscription` 的 `skus`：只有明确没有 `officeace.personal.package.trial`（或该条已过期）时，才调 `POST {CLAW_BASE}/v1/subscription/period` 下单（免费 0 元、MONTH×1、auto_pay:1）。每个账号每进程只尝试一次（失败不重试，结果缓存在内存）；下单前后各重读 skus 确认。真机实测（138****8000）：下单 200 `{status:"PAYING"}`，约 5 秒后 `subscribe_status=SUBSCRIBED`、`skus` 出现 `个人体验版`（500 分 + 200 次联网搜索/30 天），`usage()` 显示「个人体验版 · 剩 500 / 新用户福利 4000 / 签到 100」——与 4000 福利不冲突。`loader()`/chat 不触发写操作。

## 0.1.25 — 2026-10-31

- **新增：自动接入模型（登录即得 MaaS key）** —— 登录/加载账号时如果 `client-permission-validate` 没有 `model_info`，插件自动调 `POST {CLAW_BASE}/v1/claw/client-subscription`（`x-subscription-type: v2`、V11 签名、body `{}`，与 OfficeAce 客户端登录后「开通」按钮同一个端点）拿到 `model_info.model_auth_info`，写回账号 —— 不需要打开 OfficeAce 客户端 UI。真机实测：138****8000 / 138****8000 / 138****8000 三个原本「未接入 MaaS」的账号自动接入后，`client-permission-validate` 均返回 model_app_key，网关 `/v2/models` 均 200（25 个模型）；插件 `usage()` 不再标「未接入 MaaS」，`models` 含 deepseek-v4.1-flash。

## 0.1.24 — 2026-10-31

- **新增：复用 OfficeAce 客户端登录态** —— 点「重新登录」时先读 `~/.office-claw/session.cookie`（DPAPI，只读）拿 `oc_sid`，请求本地 `https://127.0.0.1:3003/api/islogin` 判断客户端当前登录的账号；若 magpie 里已有该 `account_id` 的凭据，就直接完成登录 —— **不打开任何登录页**。客户端没开/没登录/账号不匹配才回退华为云 OAuth。实测：客户端登录的是 138****8000，`authorize()` 约 2 秒返回 `opened:true`、`url:`、说明「已复用 OfficeAce 客户端的登录态（138****8000），无需再次登录」，callback 直接 success。另查：leveldb 的 `office-claw-sessionId` 是过期 Bearer（401），当前 `sessionId` 只能调本地 `/api/messages` 会话协议（非 OpenAI 兼容），聊天直连未采用。

## 0.1.23 — 2026-10-31

- **修复：缺 modelAppKey 时不再误标「已退出登录」** —— 以前 `usage()` 在 `maasMissing` 时返回 `signIn: "expired"`，magpie 于是显示「已退出登录 — 请在此账号上选择重新登录」，但这些账号的 STS 凭据是好的（额度、签到正常），只是云端没下发 model_info（例如 138****8000 / 138****8000 / 138****8000）。现在只标 `plan: "未接入 MaaS"`，并说明「用这个账号打开一次 OfficeAce 客户端接入模型」；只有 refresh_token 真失效才要求重新登录。另：旧记录补全现在会对四个号逐个验证（138****8000 云端有 model_info → 自动恢复可用；其余三个云端确实没有，如实显示）

## 0.1.22 — 2026-10-31

- **修复：老记录不再被误判「未接入 MaaS」** —— 旧版插件写的记录可能只有 STS、没有 `modelAppKey`（例如 138****8000），但云端 `GET /v1/claw/client-permission-validate` 其实已经返回了 `model_info.model_auth_info`（`modelgw-*.officeace...` 网关的 Basic 凭据）。现在 `usage()` / `loader()` / `models()` / chat 检测到缺字段会先向云端补一次（按账号缓存 6 小时），补到就直接用 —— **登录完就能用 deepseek-v4.1-flash 等模型，不需要去 MaaS 控制台创建 API Key**。实测：138****8000 的旧记录补全后 `usage → 个人体验版（3 个额度桶）`、`models → 7 个（含 deepseek-v4.1-flash）`

## 0.1.21 — 2026-10-31

- **新增：受控浏览器登录态（cookie）** —— 「重新登录」在没开通 MaaS 时不再把控制台链接丢给系统浏览器，而是插件自己起一个受控 Chromium（持久 profile，每账号一个）：第一次在这个窗口登录一次，插件用 CDP `Storage.getCookies` 抓 `.huaweicloud.com` 的 cookie 存到 `~/.cache/magpie/officeace-huawei-<account>.json`；以后打开控制台用同一个 profile 并先注入 cookie 再导航，直接进控制台、不再跳华为云登录页。拿不到浏览器（或 `MAGPIE_OFFICEACE_NO_BROWSER=1`）回退系统浏览器。另核实：官方「token 方式创建云服务登录地址」第②步对我们 STS 凭据回 401（security token 不是 IAM 的），OIDC id-token 交换回 IAM.0007（没有配置 IdP），所以只能走 cookie。

## 0.1.20 — 2026-10-31

- **修正：没开通 MaaS 时打开的是 MaaS（ModelArts）控制台，不是 AgentArts 授权页** —— 原来的说明让人去 AgentArts「授权管理 → 批量开通模型」，那是 AgentArts 自己的授权，**不开通 MaaS 的预置服务**。现在指向 MaaS 控制台（`model-studio`：在线推理 → 预置服务「开通服务」；管理与统计 → API Key 管理「创建 API Key」），并如实写明为什么插件不能替你开通（开通预置服务没有公开 OpenAPI；API Key 的 OpenAPI 要 IAM token，且把 Key 绑给 OfficeAce 也没有公开接口）

## 0.1.19 — 2026-10-31

- **修复：重启后不再要求重新登录** —— 「重新登录」以前只看**内存**里那份「刚读过额度、还没接 MaaS」的凭据；magpie 一重启（或这张卡的 `usage()` 还没跑过）内存就是空的，于是一律跳华为云登录，**磁盘上明明还存着凭据**。现在内存为空时从 `plugin-auth.json`（键 `officeace` / `officeace#…`，只读、不写、不加锁）读出已保存的账号来探测；凭据已过期且带 `refresh_token` 时先续一次再探；真的 401/403、或磁盘上确实一个 officeace 账号都没有，才走华为云登录

## 0.1.18 — 2026-10-31

- **改为单入口自动分流**：「重新登录」只有一个入口。进去先用**已保存的登录态**打一次 MaaS 侧接口（只读、短超时 1.2 秒）：已经开通就直接完成（不用做任何事）；没开通就打开 AgentArts 控制台并用同一份凭据每 5 秒检测（最长 3 分钟），检测到 `model_auth_info` 就合并进同一份记录回写；凭据被拒（401/403）或还没有登录态才走华为云登录。用户不再需要在两个登录方式之间选
- **文案如实**：控制台是浏览器 cookie 会话，插件没有「拿 OAuth 凭据换控制台会话」这条路（华为云无此公开接口）——说明里直接写「控制台如果要你登录，用同一个华为云账号登一下」，不假装能免登

## 0.1.17 — 2026-10-31

- **新增：「去 AgentArts 控制台开通 MaaS」登录方式** —— 以前卡片上只有一个「重新登录」（华为云 OAuth 登录），点了既不会跳到 MaaS、也不会替你开通，文案却容易让人以为它会。现在这张卡有两条登录方式：①**华为云账号（浏览器）**＝真正的登录（换账号/加账号/重登）；②**去 AgentArts 控制台开通 MaaS**＝打开控制台，插件用**已保存的登录态**每 5 秒只读检测一次 `client-permission-validate`（最长 3 分钟），检测到 `model_auth_info` 就合并进同一份记录回写并让 magpie 重读额度（不重登、不新增账号）；超时如实报「还没有检测到 MaaS 开通」。华为云登录那条的说明也改成如实描述：它是登录本身，不会替你开通 MaaS

## 0.1.16 — 2026-10-30

- **未接入 MaaS 的账号在卡片上可见**：`usage()` 给 `plan: "未接入 MaaS"` + `signIn: "expired"`，卡片显示标记与「Sign in again」按钮（点了不是重新登录，是去接 MaaS）；登录说明里给出 AgentArts 控制台的具体路径。不用 `error`（会顶掉额度条、让账号从额度表消失、路由还会把未知当没用过优先选）。

# 更新记录

> 每个版本一节，**一条一行**，说用户能感知的变化。
> 格式与发布流程见 [magpie-plugin-scaffold](https://github.com/MYCF711/magpie-plugin-scaffold) 的 [UPDATING.md](https://github.com/MYCF711/magpie-plugin-scaffold/blob/main/UPDATING.md)。

## 未发布

- **改进：未接入 MaaS 的账号在卡片上标「未接入 MaaS」并给出「Sign in again」按钮** —— `usage()` 在没有 `modelAppKey` 时返回 `plan: "未接入 MaaS"` + `signIn: "expired"`（不用 `error`：它会顶掉额度条、让账号从额度表消失，路由还会把「未知」当成「没用过」优先选它）；按钮本身走登录流程，登录说明里附 AgentArts 控制台「授权管理 → 批量开通模型 / 鉴权管理」的官方步骤。多账号时按钮只能按 provider 级判断、对不准具体卡片；「同浏览器 SSO 免登」未实测（README 已写明）

## 0.1.15 — 2026-10-30

- **改进：未接入 MaaS 的 400 文案给出两条可执行路径** —— 从只说「去 OfficeAce 客户端完成接入」改为逐步骤的两条路（① OfficeAce 客户端「模型 → 接入模型 → 接入华为云 MaaS 模型」；② AgentArts 控制台「授权管理 → 批量开通模型 / 鉴权管理」）并附官方步骤链接；`MaaSNotLinked` 的 `code` / `type` / `status` 一字未动

## 0.1.14 — 2026-10-29

- **修复：卡片上的账号名是一串 domain id（`0123456789abcdef0123456789abcdef`），不是手机号** —— 华为云 OAuth 的 `refresh_token` 里 `user_profile` 只有 IAM 自己的 id，**从来没有手机号**；`toStored()` 又把 `cred.accountId`（domain id）当卡片名。三个账号并排时是三串看不懂的 ID，用户以为是乱码
- **登录后读一次手机号**（`src/phone.mjs`）：`GET https://iam.cn-north-4.myhuaweicloud.com/v3.0/OS-USER/users/{principal_id}`，用同一套 STS 三元组走 SDK-HMAC-SHA256，返回 `user.phone`（实测 `0086-<PHONE>`；同路径 `/v3.1/` 是 `APIGW.0101`，只有 `/v3.0/` 通）。打码成 `138****8000` 存进凭据 `user_phone`，每个 IAM 用户每进程读一次
- **`accountId` = 手机号，`uid` = domain id** —— 名字给人看、身份给宿主去重；取不到手机号就回落到 domain id，**绝不编造、也不影响登录**
- 续期路径同样补取（老的已登录账号在下一次续期时改名），凭据形状只多一个可选字段 `user_phone`
- 新增 `tests/phone.test.mjs`（5 组 18 条断言，`npm test` 18 通过）：打码边界、JWT claim、IAM 读取与缓存、失败回落、名字/身份分离
- **修复：只有 STS、没接入 MaaS 的账号，模型测试报「400 · Failed to get the authorization header」**（issue #2）—— 凭据里没有 `modelAppKey` 时，请求会落到 magpie 的空 apiKey 上，上游回 `ModelArts.81002`，用户看不出「账号还没接入 MaaS」。现在 `loader()` 直接回一个写明原因的 400（`MaaSNotLinked`），提示去 OfficeAce 客户端完成「接入华为云 MaaS 模型」；不再把空 Basic 头发给上游。新增 2 条测试（STS-only 回 400、完全未登录仍不接管）

## 0.1.13 — 2026-10-29

- **修复：只有 STS、还没接入 MaaS 的账号被误判成「未登录」** —— `credentialOf()` 以前只认带 `modelAppKey` 的凭据。但额度（`/v1/subscription`）与签到（`/v1/subscription/bonus/claim`）走 V11-HMAC-SHA256，只用 STS 三元组；`modelAppKey` 只用于 MaaS 的 Basic 认证（模型目录 / 对话）。于是「登录成功、STS 有效、`client-permission-validate` 还没下发 `model_auth_info`」的账号：卡片显示未登录、额度看不到、每日签到固定失败，重新登录也修不好。现在只要 `access` + `securityToken` 齐全就认作已登录
- **对话与目录仍然要 `modelAppKey`** —— 没有就不接管请求、模型目录回退静态表；不会拿空 appKey 去打上游（那样只会得到一个 401）
- 凭据存储形状**一行未改**（`toStored` 不动），老用户不掉登录
- 新增 `tests/credential.test.mjs`（13 条，`npm test`）：完整凭据 / STS-only / 缺字段 / 存储形状 / `loader` 与 `models` 的守卫

## 0.1.12 — 2026-10-28

- **修正文档里的错误说法**：AGENTS 与 CHECKLIST 都写着「本仓库没有 .github/workflows ⇒ Release 手工建」，实际本仓库**有** `release.yml` —— 推 tag 后 workflow 自动建 Release。上一版发布时 `release.mjs` 打出「交给 release.yml」才暴露出来

## 0.1.11 — 2026-10-28

- **AGENTS 新增「零、magpie 升级时：只看稳定版」** —— magpie 有「更新渠道：每个版本 / 稳定版」，用户默认跑稳定版。两渠道实测差 **400 多个版本**（每版本 0.1.1763 / 稳定版 0.1.1327），但插件相关的契约字段**一条不差** ⇒ 追每版本几乎全是白跑。判断依据只有一条：**稳定版版本号变了**才需要重新同步

## 0.1.10 — 2026-10-28

- **新增 `AGENTS.md`** —— 给 AI 执行者的入口：按「你在哪一步」给阅读顺序，外加本仓库 14 条会静默出错的坑（症状 → 判据 → 出处）。坑全部来自 `docs/internals.md` 的实测：`dpopPrivateJwk` 续期不能重建、三个域不能混、26/9/7 三个模型口径、`model_name` 带尾部换行、额度三桶的 `.trial` 与 `aside` 语义
- **新增 `CHECKLIST.md`** —— A 表 13 项代码交付前，B 表发版前七步带命令与判据
- [README](./README.md) —— 顶部加三行指路：改代码 / 发版前先看这两份；发布是七步，`git push` 只是第 4 步
- [CHANGELOG](./CHANGELOG.md) 与 `publish-npm.mjs` 里的脚手架链接从旧名 `magpie-plugin-template` 更新为 `magpie-plugin-scaffold`（旧名靠 GitHub 的 301 还能打开，但不该依赖它）
- `package.json` 的 `files` 补上这两份，否则 npm 包里没有它们

## 0.1.9 — 2026-10-27

- **插件不再写 magpie 自己的缓存** —— 删掉 `src/self-register.mjs` 与 index 里的调用：`~/.cache/magpie/plugin-market.json` 属于 magpie，插件每次加载都去改它，等于把 registry 条目盖掉
- **卡片标题与文案改由 registry 条目承担** —— 提交到 `magpie-community/plugins` 的 `registry-entry.json` 是唯一受支持的做法
- 其余行为（登录、模型、额度、签到）**一行未动**，凭据形状不变，不用重新登录

## 0.1.8 — 2026-10-26

- **模型数纠错** —— README 与市场文案写「26 个」，实际界面只显示 7 个（26 是平台注册表，7 是计费清单过滤后的结果）
- **README 重写** —— 按 magpie-plugin-template 的九段结构：数字在前、功能一条一行、安装放最后
- **新增 `docs/internals.md`** —— 登录流程、凭据形状、三域分工、26/9/7 的过滤判据都挪到这里
- **市场卡片文案同步修正** —— 原文案写的 Qwen3 / openPangu，一个都不在可计费清单里
- **LICENSE 换成标准 MIT 正文** —— 归属说明移到 `NOTICE.md`，GitHub 才认得出许可
- **删掉「跟随代理」一条** —— 包内没有任何代理代码
- **新增 `CHANGELOG.md`**，并让推 tag 自动生成 GitHub Release
- **仓库里的 `name` 改成 `OfficeAce`** —— 卡片标题就是包名（`plugins/package.json` 的依赖键由包内 `name` 决定），改这里才永久生效：`add` / `update` 不会再把它重置回 `officeace-auth`
- **新增 `publish-npm.mjs`** —— npm 上的包名仍是 `officeace-auth`（registry 不接受含大写的新包名）；发布改用 `npm run publish:npm`，别再裸跑 `npm publish`

## 0.1.7 及更早

未留档 —— 同一天的连续迭代，`git log --oneline` 是唯一的记录。
