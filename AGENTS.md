# AGENTS.md —— 给 AI 执行者的入口

> 人类请看 [README](./README.md)。这份只回答两件事：**你现在该读哪一份**、
> **忘了哪一条会静默出错**。
>
> 结构照搬 [magpie-plugin-scaffold](../magpie-plugin-scaffold/AGENTS.md)；
> 第二节是本仓库自己的坑，来自 `docs/internals.md` 的实测记录。

---

## 零、magpie 升级时：只看稳定版

**判断「要不要跟着 magpie 改这个插件」看稳定渠道，不看每版本渠道。**
magpie 设置里有「更新渠道：每个版本 / 稳定版」，用户默认跑后者，插件要跟的也是后者。

```bash
curl -s "https://usemagpie.ai/api/latest?channel=stable" | grep -o '"version":"[^"]*"'
```

实测（2026-10-28）：两档差 **400 多个版本**（每版本 0.1.1763 / 稳定版 0.1.1327），
但把两边内嵌契约都提取出来逐字段比对后 —— **插件相关的字段一条不差**。
多出来的段是 GUI 历史，不是插件契约。⇒ 追每版本几乎全是白跑。

**稳定版版本号变了**，才需要重提取契约（脚手架的 `extract-contract.py`）→
跑 `contract-diff.mjs` → 看差集里有没有「不写会关掉某个能力」的字段。
完整判据见脚手架的
[HOOKS.md](https://github.com/MYCF711/magpie-plugin-scaffold/blob/main/HOOKS.md) 顶部
与 [UPDATING.md](https://github.com/MYCF711/magpie-plugin-scaffold/blob/main/UPDATING.md) 第七节。

---

## 一、先定位你在哪一步

| 你在做什么 | 必读（按顺序） | 做完的判据 |
|---|---|---|
| **改登录 / 凭证** | [docs/internals.md](./docs/internals.md) 的「登录」 | 三条登录路径都能登；老用户的旧凭据仍能直接复用 |
| **改接口域名 / 拼接 URL** | internals 的「三个域，不能混」 | 打的是订阅面，不是 CLAW 域；裸域名补了 `https://` |
| **改模型目录** | internals 的「模型：26 / 9 / 7」 | 只列真能调的；`model_name` 做了 trim |
| **改额度 / 签到** | internals 的「额度分桶」 | 三个桶各自语义对；查询失败不吞；跳过 `aside` 桶 |
| **代码写完，准备交付** | [CHECKLIST.md](./CHECKLIST.md) 的 **A 表** | A 表全勾 + check 脚本退出 0 |
| **要发版本** | [UPDATING.md](https://github.com/MYCF711/magpie-plugin-scaffold/blob/main/UPDATING.md)（七步） | CHECKLIST B 表全勾 + 四条验证 |

**最容易漏的是最后一行。** 禁止直接推 main；只能推功能分支，PR 的 `rules` 全绿并合并后才发布。

---

## 二、本仓库的坑

| # | 症状（出问题时你看到什么） | 判据 | 出处 |
|---|---|---|---|
| 1 | 点登录后界面转圈很久，或整张卡片卡住 | `authorize()` **必须立刻返回**，真正等的是 `callback()`；网络请求挪进 `loader` | internals 登录 |
| 2 | 续期后账号掉登录，或 key 用不了 | `dpopPrivateJwk` 是 DPoP 私钥，**续期必须用同一把**，不能丢、不能重建 | internals 登录 |
| 3 | 老用户升级后要求重新登录 | 凭据形状是**前版插件留下的**，保持不变老登录态就能复用；改字段名等于把所有老用户踢下线 | internals 登录 |
| 4 | 报 `Failed to parse URL` | `maasBaseUrl` 可能是**不带协议的裸域名**，必须补 `https://`；也可能是空串 → 走回退 | internals 登录 |
| 5 | 额度 / 签到接口回错、或回空 | 有**三个域**：额度与签到挂在**订阅面**，不是 CLAW 域；打错域就是这条症状 | internals 三个域 |
| 6 | 列表里有模型，选中就报错 | 平台注册表给 26 个，其中 19 个**选不了** —— 只列真能调的，界面可见 7 个（**比少给更糟**） | internals 模型 26/9/7 |
| 7 | 某个模型 id 一直 404，换什么头都没用 | `1017` 带 `maas_type: benefit` 重试**仍 404** —— 别照抄 CodeArts 那条路；换官方直连也没用（要 AK/SK 签名） | internals 模型 |
| 8 | 模型名后面多出空白 / 匹配不上 | 上游 `model_name` 带**尾部换行**（`"kimi-k3\n"`），必须 `trim` | internals 模型 |
| 9 | 额度条数字不对、或把试用额度当成永久额度 | 额度分**三桶**；`.trial` 后缀桶不带到期时间（不猜、照实显示）；已过期桶标 `aside: true` 收进折叠区 | internals 额度分桶 |
| 10 | 额度查询一失败，整张卡片空白 | 查询失败**不吞**：带原因抛出，由调用方显示；静默变 0 会被当成空号排到队首 | internals 额度分桶 |
| 11 | 签到明明成功，界面却显示「今天已领」/ 反之 | 重复领取是**幂等**的：服务端 2xx 且 `bonus_skus` 为空 = `claimed` + `credit:0`（今天已领取、本次无新增，宿主才盖当天时间戳）；不重复记账、不编造 streak | internals 额度分桶 · scaffold 0.3.13 |
| 12 | `magpie plugin add xxx.tgz` 报 `exports no OpenCode plugin function` | 这个命令把 tgz 当 JS 模块 `import()`，**用不了**；本地包要走 `plugins.json` + `plugins/package.json` 登记 | README 安装段 |
| 13 | 改了代码重装，行为没变 | 同版本号重打包会命中 bun 缓存 —— 必须 bump `version` | 脚手架 UPDATING 第 1 步 |
| 14 | 想让卡片标题 / 许可 / 「源码」按钮对，去改了 magpie 的缓存 | 插件对 magpie 目录**只有读的份**；唯一载体是 `registry-entry.json` | internals 卡片标题 |
| 15 | **上游偶发或固定回 403 `TM.00000001`（文案是「网络繁忙，请稍后重试」），重试和换账号都没用**；或者某个 provider 换到新网络 / 新账号后就不通 | 每个打上游的 `fetch` 都**显式**带 `User-Agent`，值是**该服务官方客户端**的 UA —— 绝不写 `<包名>/<版本号>`，也绝不让宿主的 `magpie/<version>` 透传（插件不设 UA 时它就这么上去）。官方是网页就用完整 Chrome UA；有 App / CLI 客户端就用那个客户端的 UA。判据：`node scripts/check-ua.mjs` 退出 0（模板坑表第 38 条） | README「3. User-Agent 常常是硬校验」· `scripts/check-ua.mjs` |
| 16 | 已有健康账号时点添加仍换回旧账号 | 第二入口「添加其他华为云账号」不做复用探测，并且自己开一次性隔离 Chromium、返回 `opened: true`；只返回 `url` 会再次落到日常浏览器（Issue #31 / PR #37） | `index.mjs` · `src/isolated-login.mjs` |
| 17 | 邀请开关不出现、拨了不生效或邀请挂到别的账号 | 仅 CodeArts 声明 `invite_mode`（`placement:"top"`、使用点实时读）；联网取码只在 `ask()`，off 最新 / on Make first（首选失败只回预留）；generate body 用 `channel:"WEB"`，新账号 OAuth 成功后才 `confirm-by-code` | `src/codearts/invite.mjs` · `tests/codearts-invite-wire.test.mjs` |
| 18 | CodeArts 聊天稳定回 400 `InferHub.001001005.400`「The request param is invalid」，重新登录也没用；小请求/探针却 200 | **不是登录问题**：/api/v1 的 `max_tokens` > **32000**、`seed` ∉ {0,1}、`stop` 数组都会触发；目录自报的 65536 是 v2 值。`MAX_OUTPUT_TOKENS === 32000`，违规 seed/stop 先清洗；适配后仍是这条泛化文案时（含 200 SSE）映射 **502** 交智能路由，RANGE_VALIDATOR 等明确客户端错误保持 400；`choices[].text` 累积快照只取新增后缀并转 `delta.content`，不能折成空回答 | CHANGELOG 0.3.1 · `tests/codearts.test.mjs` |
| 19 | 码道渠道**小请求 200、真实对话稳定 400** `InferHub.001001005.400` | **第四族：轮次形状，不是参数** —— 连续两条 `user` 消息就被拒（`[user,user]` 3/3 400；同一段文字作单条 `"a\n\nb"` 200；`user/assistant/user` 200；`developer+user+user` 400）。`prepareChatBody` 的 `mergeConsecutiveTurns` 在签名前合并相邻同 role 消息（`tool` 消息与带 `tool_calls` 的 assistant 不合并），归档里 117 KB / 57 tools 的真实请求合并后重放 200 | CHANGELOG 0.3.2 · `tests/codearts.test.mjs` |
| 20 | 插件更新完没反应，或 `~/.cache/magpie/officeace-auto-update.lock` 里留着几天前的 PID；更新进程越积越多、流量暴涨 | 锁按**子进程 PID 存活**判定（`process.kill(pid,0)`，死了立刻接管），不靠 `child.on("exit")` 释放也不靠 10 分钟时间戳「自愈」；`spawn` 之后**立刻**写 `lastAttempt`（挂住的子进程不会触发 exit，节流否则永不生效）。排障看 `officeace-auto-officeace.json` 的 `reason` 与锁里的 `tookOver` | CHANGELOG 0.3.5 · `src/auto-maintenance.mjs` · issue #55 |
| 21 | Responses API 的调用方（Codex 等）发来 `tool_choice: {type:"function",function:{name}}`，码道整轮 400 `InferHub.001001005.400`，还被映射成 502 触发 failover、一次等 1~3 分钟 | 码道 chat 路由**只收字符串形式**的 `tool_choice`；对象形式在 5 个模型上一致被拒。`sanitizeUnsupportedParams()` 把它折成 `"required"`（唯一既被接受、又保住「必须调工具」语义的值：`"auto"` 会不调工具），对象 `function_call` 直接丢弃（上游静默忽略）。转换必须在 `shortenToolNames()` 之后 | CHANGELOG 0.3.7 · `src/codearts/index.mjs` · issue #61 |
| 22 | 续期成功、日志也没有报错，但下一次 `auth.refresh` 还是 `STS5.1806`，只能重新登录 | `client.auth.set` 只认 OpenCode SDK 的形状 **`{ path: { id }, body }`**：`host.js` 的 `makeClient` 用 `opts?.path?.id ?? opts?.id ?? opts?.providerID` 取 key，取不到就**什么都不存、照样回 `{ data: true }`** —— 不抛错、不记日志。扁平 `auth.set({type,access,…})` 等于没存。另：它是 async，失败要 `.catch`，否则 try/catch 拦不住 | CHANGELOG 0.3.8 · `index.mjs` · PR #63 |
| 23 | 写大文件那一步固定失败：`connection lost mid-reply (ECONNRESET)`，上游状态却是 200、`out=0`、没有 `finish_reason`；从最后一块数据到报错间隔稳定在约 60 s | GLM-5.x 把 `delta.tool_calls` **整段缓冲**到生成完才发，期间连接上一个字节都没有 ⇒ 撞网关约 60 s 空闲超时。`sanitizeUnsupportedParams()` 在**有 tools 且调用方没指定**时加 `tool_stream: true`：实测 600 行最大静默 43.3 s → 1.0 s（67 → 3630 块），整轮还更快。无 tools 不加；调用方设 `false` 不覆盖 | CHANGELOG 0.3.9 · `src/codearts/index.mjs` · issue #54 |

---

## 三、命令

```bash
# 合规检查（脚手架里的脚本，指到本仓库）
node ../magpie-plugin-scaffold/scripts/check.mjs .

# 打包面预演
npm pack --dry-run

# 发布（包内 name 与 npm 包名不同时）
npm run publish:npm

# Release：先打 tag 推上去，再手动跑 workflow 建 Release
git tag v0.3.4 && git push origin v0.3.4
gh workflow run release.yml -f tag=v0.3.4
#   （推 tag 不会自动建 —— 自动跑会和本地 npm 发布撞车出 409；
#     建完约 1 分钟查 /releases/tags/v<version>）
```

真实登录态与缓存在 `~/.cache/magpie/officeace*`；探针脚本需要现场凭据时从那里取。

---

## 四、两个交付门

**门 1 · 代码交付**

```
□ node ../magpie-plugin-scaffold/scripts/check.mjs . 退出码 = 0
□ CHECKLIST.md 的 A 表全勾
□ 模型列表按「真能调」过滤过（26 里只有 9 个能调，界面 7 个）
```

**门 2 · 发布**

```
□ CHECKLIST.md 的 B 表全勾（七步）
□ 四条验证：npm view officeace-auth version / tarball 内容 / magpie plugin list / Release 在
```

⚠ 没过门 2 不许说「已发布」。

---

## 五、文档地图

| 文件 | 管什么 | 什么时候读 |
|---|---|---|
| [README](./README.md) | 用户门面：功能、模型、签到、安装、常见问题 | 改用户可见行为时 |
| [docs/internals.md](./docs/internals.md) | 九项清单、登录、三个域、模型口径、额度分桶、卡片文案 | 改代码前按章查 |
| [CHANGELOG.md](./CHANGELOG.md) | 每版一节 | 写新版本时 |
| [CHECKLIST.md](./CHECKLIST.md) | 两张勾选表 | 两个交付门 |
| 脚手架 [AGENTS.md](../magpie-plugin-scaffold/AGENTS.md) | 通用坑与 check 能查什么 | 第一次接触这个插件族时 |

---

## 六、这份文件的维护规矩

1. 任何一次「不报错、要几小时才找到」的坑，收工前在第二节加一行（症状 → 判据 → 出处）。
2. 第二节只放一句话判据，论证留在 `docs/internals.md`。
3. 判据要能当场验证（命令、字段、界面现象）。
