# 第三方 bundle 装载与排查

面向第三方插件包（以 Harness bundle 形态发布的第三方 agent 插件）的装载模型、宿主解析规则、
已知缺陷和排查手册。文中每条结论都标注了验证方式；带「实测」的条目附了可复现的命令。

相关规则见 [Patch 与 Plugin 规范](patch-plugin-contract.md)（选型与 slot 契约）、
[源码与构建产物规范](source-build-contract.md)（第三方分发包边界）和
[DSH Desktop architecture](architecture.md)（Profile 与插件恢复）。本文不重复这些文档的规则，
只记录第三方 bundle 这条路径上**已验证的事实**和**踩过的坑**。

---

## 1. 第三方 bundle 是什么形态

Harness 的 bundle 就是一个普通 npm 包，只是在 `package.json` 里多声明两段：

```jsonc
{
  "dsh": {
    "bundle": { "patch": "./cordis.patch.yml" },   // 这个包自己的 patch 层
    "client": { "platform": "web", "inject": [ /* 要注入的客户端包 */ ] },
    "manifestVersion": 1
  }
}
```

`cordis.patch.yml` 里是 loader 的 patch 行（`insert` / `config` / `disabled`），可以带
`!!js` 表达式（宿主 loader 会求值，见 `@deepseek-ai/cordis-plugin-loader`）。

宿主侧**已经**把 bundle 当一等公民处理：

| 位置 | 行为 |
| --- | --- |
| `src/main/state/patch-layer.ts:22` `bundleEntryIds()` | 解析 bundle 自己 `cordis.patch.yml` 的 `insert` 行 id |
| `src/main/state/plugin-removal.ts:726` | 读 `dsh.profile.bundles`，卸载时同步清理 |
| `src/main/state/development-repair-demo.ts:85` | 造一个带 `dsh.bundle.patch` 的本地插件包做启动失败演练 |

所以「第三方 bundle 能不能被 Desktop 装载」的答案不是「要改宿主」，而是「这个包的声明对不对」。

---

## 2. 装载模型：profile 是 patch 层的堆叠

一个 profile 不是一份配置文件，而是一摞 patch。合成顺序（`@deepseek-ai/dsh-app-boot` 的
`composeProfile`）：

```
1. dsh.profile.bundles 里每个 bundle 自己的 cordis.patch.yml
2. profile 自己的 cordis.patch.yml      ← 用户层
3. --patch 指定的覆盖层
4. $DSH_HOME/cordis.patch.yml           ← 机器级偏好，优先级高于 profile 层
```

`dsh.profile.bundles` 写在 profile 的 `package.json` 里：

```json
{ "dsh": { "profile": { "bundles": ["@deepseek-ai/dsh-base", "@deepseek-ai/dsh-web-app", "dsh-superagent"] } } }
```

**排查提示**：bundle 声明了但没装好时，症状是 loader 报 `cannot resolve profile bundle`，
而不是「插件缺失」。这类报错由 `src/main/runtime/harness-runtime.ts` 的
`extractPluginReferences` 从日志里提取，指向可卸载的包。

---

## 3. 两条安装路径

| 路径 | 入口 | pnpm 命令 | 谁在用 |
| --- | --- | --- | --- |
| Profile pnpm | `dsh plugin --profile <p> install`（`src/main/runtime/profile-plugin-command.ts:104` 拼参数） | `pnpm add <spec>` | 修复、Profile 自有依赖 |
| generation（市场） | `installGeneration`（`packages/dsh-desktop-market-installer/generations/installer.mjs`） | 先 staging 再发布 | 市场插件安装/升级 |

两条路径对 `@deepseek-ai/*` peer 的处理**一致**：留给宿主，不装私有副本。
`docs/architecture.md` 的「Profiles and plugin recovery」一节对此有明确记载：

> A generation supplies missing required, non-optional **third-party** peers as ordinary private
> dependencies during staging … This does not widen the host fallback namespace or turn on blanket
> peer auto-installation: React, React DOM and `@deepseek-ai/*` remain host-owned …

---

## 4. peer 声明的真实行为（实测，pnpm 10.34.5）

**这是最容易误判的一点。** 第三方 bundle 声明一堆精确版本的 peer，*看起来*会拖进来一整套
重复的宿主依赖。实测不是这样。

### 4.1 pnpm 不自动装 peer

```sh
pnpm config get auto-install-peers
# → false
```

pnpm v10 的默认就是 `false`（v8 才是 `true`）。桌面那个 `.desktop-bin/pnpm` shim 只包了一层
Node 运行时，**不改**这个设置。

### 4.2 装一个声明了 `cordis: 4.0.5-alpha.1` 的包，会看到一堆 warning

```
WARN  Issues with peer dependencies found
│ ├── ✕ missing peer @deepseek-ai/cordis@4.0.5-alpha.1
│ ├── ✕ missing peer @deepseek-ai/dsh-agent@^0.2.1-alpha.2
│ └── …（其余 20 余个 dsh-* peer 同理）
Packages: +6          ← 只有普通 dependencies 被安装，peer 一个都没装
```

### 4.3 装完，Profile 树里一份宿主依赖都没有

```sh
find <profile> -path "*cordis/package.json" -o -path "*schemastery/package.json"
# （空）
ls <profile>/node_modules/@deepseek-ai
# （不存在）
```

### 4.4 运行时这些包由宿主提供

插件里的 `import { Service } from '@deepseek-ai/cordis'` 照样成功：

- `@deepseek-ai/dsh-app-boot` 的 `installRuntimeInterception` 拦截 Node 的 ESM/CJS 解析，
  用 `ResolutionRouter` 把裸包名路由到宿主那份；
- Safe Mode 另有一条显式锚点：`Symbol.for("dsh.desktop.host-module-base-url")`
  （`mountRootInclude` 发布，客户端发现消费）。

**实测输出**（存根插件，peer 声明 `4.0.5-alpha.1`）：

```
[PROBE] import 成功：@deepseek-ai/cordis 解析到了，Service = function
[PROBE] plugin apply() 被调用，ctx = object
```

### 4.5 结论与唯一的风险点

- 第三方 bundle 的 `@deepseek-ai/*` peer **不会**产生第二份宿主依赖，**不需要**为此加
  `overrides` 或 `peerDependencyRules`。
- 装完只会留一条 `✕ missing peer` warning，那是**正常现象**，不是故障。
- **风险点**：如果将来 pnpm 打开 `strict-peer-dependencies`（当前 `undefined`，即 false），
  同一个 warning 会变成**安装直接失败**。排查「装了但装不上」时先看这一项。

---

## 5. 已修的缺陷：市场兼容性检查的比较范围

`src/main/state/plugin-market-check.ts` 的 `inferPluginRuntimeCompatibility()` 过去把
**所有** `@deepseek-ai/*` peer 的范围拿去和 **DSH runtime 版本**比较（cordis 除外）。

问题在于 `@deepseek-ai/*` 不止一条版本线：DSH 自身是 `0.2.x`，而
`@deepseek-ai/cordis` 是 `4.0.x`、`@deepseek-ai/schemastery` 是 `3.18.x`。
拿 `3.18.5-alpha.1` 去比 `0.2.1-rc.3` 必然不相等 → **任何声明了 cordis/schemastery peer
的插件都会被误判为不兼容**。

Harness 侧（`@deepseek-ai/dsh-app-boot` 的 `evaluatePluginCompatibility`）规则是对的：

```js
if (name !== "@deepseek-ai/dsh" && !name.startsWith("@deepseek-ai/dsh-")) continue
```

**已按同一规则修正**：只有 `@deepseek-ai/dsh` 和 `@deepseek-ai/dsh-*` 参与和 runtime 版本比较，
其余 `@deepseek-ai/*` 一律跳过。回归见 `test/plugin-market-check.test.ts`
的 `compares only the runtime packages with the runtime version`。

> 附带说明：Desktop 的 `satisfiesRange()` 是自实现，Harness 用的是 `semver.satisfies(v, r,
> { includePrerelease: true })`。两者在 `^0.2.1-alpha.2` 对 `0.2.1-rc.3` 这类预发布范围上
> 结果一致，但并非逐条等价。排查范围判定不一致时，以 Harness 的实现为准。

---

## 6. 实例：dsh-superagent-prototype 的实测

上游：[`deepseek-ai/dsh-superagent-prototype`](https://github.com/deepseek-ai/dsh-superagent-prototype)，
MIT，2026-10-31 首次提交。它是 **Harness bundle**：一个面向单个 GitHub 仓库的主动式 agent，
监听 issue/comment（可选飞书），按 Policy 授权后生成 Ticket，每个 Ticket 在独立 Session 与
独立目录里执行，最后回到原对话回复。

上游自述为「研究原型，非 DeepSeek 正式产品」，且两个 preset 都以**操作者的 OS 用户身份、
`danger-full-access` 运行**。评估它时这一点优先于功能。

### 6.0 实测跑通的完整链路（本机，2026-11-10）

一次完整的「issue 评论 → agent 干活 → 开 PR → 回帖」：

```
laiyinyizao007 在 issue 里评论 @egyptniu-glitch
  → agent 账号收到通知（reason=mention）
  → Source 读到 1 条通知 → Eval → Ticket → Assignment
  → Worker 在自己的 worktree 里改 README、提交、推分支
  → 开 PR #2（分支 agent/add-readme-greeting-d12849c56a3a）
  → 回到原 issue 回复「PR 已提交：… 该仓库未配置自动合并，需要你审阅后手动合并。」
```

产出的 PR 里除了 `README.md`，还有两张 agent 自己截的 before/after 渲染图
（`docs/readme-render-before.png` / `-after.png`）。

跑通它需要四件**互相独立**的事，缺一件都表现为「不工作」：

| # | 需要什么 | 缺了会怎样 |
| --- | --- | --- |
| 1 | **`gh` ≥ 2.48** | 轮询直接报 `unknown flag: --slurp`，Source 连续失败 3 次后进入 `error` |
| 2 | agent 账号**登录** `gh-agent` | 存 GitHub Source 时被拒：`agentCliSignedOut` |
| 3 | agent 账号**接受**仓库邀请 | 存 GitHub Source 时被拒：`repositoryUnreadable`（HTTP 404） |
| 4 | 用**评论**提问，不要改正文 | 通知游标已越过该 issue，触发器永远不来 |

第 1 条的细节：bundle 的分页读取是 `gh api <path> --paginate --slurp`（`src/infra/commands.ts`），
`--slurp` 是 gh **2.48** 才有的 flag。上游文档写的「GitHub CLI 2.48 或更高」是硬门槛，
只检查 `gh api <path>` 会漏掉它。

第 3 条：私有仓库的协作者是**邀请制**，加完协作者还要接受。agent 账号可以用自己的 token
接受，不需要人工点邮件：

```sh
gh api user/repository_invitations --jq '.[] | {id, repository: .repository.full_name}'
gh api -X PATCH user/repository_invitations/<id>      # 不带 body；带 permissions 会被 API 拒
```

第 4 条：Source 的游标（`KV.github.since`）只前进不回头。**在 issue 正文里补 @ 不会产生新通知**，
也不会让已过期的通知被重读。要提问就**发一条新评论**——它会产生一条新通知，时间戳在游标之后。

游标这条比看上去更容易踩坑。第 N 轮轮询读 `notifications?all=true&since=<游标>`，
游标在轮询结束时被推到「本轮开始前 5 秒」，于是第 N+1 轮读到的窗口是
`[T-65s, T]`（轮询间隔 60 秒）。但 **GitHub 的通知在 API 里要晚于它的 `updated_at`
才可见**（实测滞后 2～25 秒）。滞后超过 5 秒时，那一轮正好错过这条通知，
而游标不会回头 → **这条通知被永久丢弃**。表现是「评论发出去了，agent 一直没反应」。

补救只有两个：再发一条**新评论**（新 `updated_at` 落在游标之后），或者把游标改回通知之前：

```sh
# 游标在 <stateDir>/orchestrator.sqlite 的 kv 表里，键名 github-since
# 改它要先停掉写它的进程
```

第 5 条（同样容易误判）：**agent 不接受自己派的活**。Policy 的允许名单里是「提问的人」，
不是 agent 账号。用 agent 账号发的评论会被正常地忽略——看起来就像「它不理我」。
排查时先确认那条评论的作者：

```sh
gh api repos/<owner>/<repo>/issues/<n>/comments --jq '.[-1].user.login'
```

另外，**`gh` 的身份会被环境变量悄悄改掉**。`GH_CONFIG_DIR`、`GH_TOKEN`、`GITHUB_TOKEN`
任一存在，`gh` 就不是你的那个账号了；把 `GH_CONFIG_DIR` 指到 agent 的目录，
你发的评论就变成 agent 自己发的、agent 不接；把 `GH_TOKEN` 指向 agent 的 token，
你**所有** shell 里的 `gh` 都变成 agent 身份。发请求前先确认：

```sh
gh api user --jq .login
```

### 6.0.1 本机跑通时的实际配置

| 项 | 值 |
| --- | --- |
| 实例 | `dsh-superagent.service`，`DSH_HOME=~/.dsh-superagent`，`--host 127.0.0.1 --port 3082` |
| Profile | `superagent`（从 web 模板派生），bundles = `dsh-base` + `dsh-web-app` + `dsh-superagent` |
| bundle | `~/.dsh-superagent/profiles/superagent/node_modules/dsh-superagent`，依赖嵌在它自己的 `node_modules` 下 |
| 模型 | 照抄 public profile 的 `llm-pi-ai`（minimax-cn / ark）与 `dsh-agent-default-model` 两行 |
| 凭据 | `~/.dsh-superagent/.credentials.yaml`（0600），只含那两个 provider 需要的 API-key 引用 |
| agent CLI | `~/.local/bin/gh-agent`，用**绝对路径**调 gh，`GH_CONFIG_DIR=~/.config/gh-agent` |
| GitHub Source | `repository=laiyinyizao007/superagent-playground`，`cli=~/.local/bin/gh-agent`，`pollSeconds=60` |
| Policy | `sources.github.allowed = [{id: "laiyinyizao007"}]`（**提问的人**是操作者，不是 agent 账号） |
| Executor | `directory=~/.dsh-superagent/work`，prepare 命令用 `git fetch` + `git worktree add` 建每个 Ticket 的检出 |
| seed clone | `~/.dsh-superagent/seed/<repo>`，prepare 命令从它开 worktree |

### 6.0.2 三个容易踩的细节

- **`gh-agent` 要用绝对路径调 gh**。Harness 跑 worker 命令时会清洗环境变量，PATH 查找可能捡到
  旧版 gh（Debian 的 2.46）。wrapper 里写死 `/usr/local/bin/gh` 才稳。
- **两个 gh 账号必须分目录**。wrapper 设 `GH_CONFIG_DIR=~/.config/gh-agent`，agent 的 token 与
  操作者自己的 `~/.config/gh/hosts.yml` 完全分开。
- **Policy 的允许名单是「谁能派活」**，不是「谁在干活」。名单里应该是提问的人。

### 6.1 装载步骤（实测可复现）

```sh
# 1. 取源码（固定 commit；上游目前只有 1 次提交）
git clone --depth 1 https://github.com/deepseek-ai/dsh-superagent-prototype.git sa-src

# 2. 只改 devDependencies 到宿主版本（编译期需要）；dependencies 与 peerDependencies 保持上游原样
#    devDeps 里的 @deepseek-ai/cordis / schemastery / dsh-* 换成宿主正在用的版本
# 3. 构建（需要 pnpm + 官方源；npmmirror 经常 502/503）
cd sa-src && pnpm install && pnpm build

# 4. 打成 npm 格式的 tarball（顶层目录必须是 package/）
#    包含 lib/ cordis.patch.yml locale/ prompts/ skills/ package.json README.md

# 5. 建一个从 web 模板派生的 profile
DSH_HOME=<home> node <repo>/node_modules/@deepseek-ai/dsh/lib/bin.js \
  --profile saw --from-default-profile web --dump-config

# 6. 装进该 profile（pnpm 不会自动装 peer，只会 warning）
#    用桌面的 pnpm shim 复现真实路径：~/.dsh/.desktop-bin/pnpm
cd <home>/profiles/saw
~/.dsh/.desktop-bin/pnpm add "file:/abs/path/dsh-superagent-0.1.0.tgz"
#    注：pnpm 的 store 必须可写；桌面把实际用的 store 记在 profile 的 .npmrc 里
#    （store-dir=…），复现时要指向一个可写目录

# 7. 声明 bundle，并给出它唯一必填的机器配置
#    package.json → dsh.profile.bundles 追加 "dsh-superagent"
#    cordis.patch.yml:
#      - id: dsh-superagent
#        config:
#          stateDir: /abs/path/to/state

# 8. 启动（开发仓库里的 harness 入口；打包后由 Desktop 自己拉起）
#    这个实例必须只绑 loopback：bundle 的管理 API 拒绝非 loopback 的 webserver（第 6.5 节）
DSH_HOME=<home> node <repo>/node_modules/@deepseek-ai/dsh/lib/bin.js --profile saw --port 3099 --no-open
```

启动日志里会打印面板地址：`dsh web: http://127.0.0.1:3099/?token=…`。
浏览器打开它，左侧栏选 **Superagent**。因为这个实例只绑 loopback，从别处访问要靠
SSH 端口转发或另加一层反代。

> 这个 Profile 必须**独立于**宿主的 live Profile。同一个 Profile 里既有对外暴露的 harness、
> 又有这个 bundle 是不行的——见第 6.5 节，那是实测会拖垮站点的做法。

本机已经按这个形态部署好了（systemd 单元 `dsh-superagent.service`，独立 `DSH_HOME`，
只绑 `127.0.0.1:3082`），见第 9.1 节。

### 6.2 实测结果

用 **headless** 模板时，bundle 被宿主识别为 4 个 loader entry，但因模板不含它需要的服务而挂起：

```
Plugins waiting for services (4):
  Plugin                                   Missing services
  dsh-superagent (required)                sessionController, workspaceRegistry, webServer
  dsh-superagent-github (required)         orchestrator
  dsh-superagent-worker-preset (required)  agentPresets
  dsh-superagent-router-preset (required)  agentPresets
```

换成 **web** 模板（上游 SETUP 本来就要求从 web 模板派生 profile）后**完全启动成功**，
无任何启动错误。管理 API 应答真实数据：

```sh
curl -s -H 'x-orchestrator-request: 1' http://127.0.0.1:3099/orchestrator/api/state
```

```json
{"setup":{"machine":{"stateDir":"/abs/path/state"},
          "problem":{"place":"github","code":"repositoryUnset",
                     "detail":"The GitHub Source names no repository."}},
 "load":{"running":0,"queued":0,"maxWorkers":3},
 "masterId":"orchestrator-…",
 "health":{"runtime":{"state":"paused","code":"setupPending"},
           "relay":{"state":"ready"},"notice":{"state":"ready"},
           "launch":{"state":"ready"},"delivery":{"state":"ready"}}}
```

`setup.problem` 停在 `repositoryUnset` 是**正确状态**：GitHub Source 还没配仓库。
`node:sqlite` 的 ExperimentalWarning 说明它的 Store 确实打开过数据库。

### 6.3 客户端发现阶段也已验证

用浏览器打开探针那个 Web 实例（`http://127.0.0.1:<port>/?token=…`），**侧栏会出现
`Superagent` 入口**，位于 `Global panels` 里（`Plugins` 之后）。点开后面板完整渲染：
Overview / Source / Trigger / Eval / Execution / Settings 六个页签都可用，数据来自
管理 API。

![Superagent 面板 Overview](images/superagent-panel-overview.png)

Overview 在未配置时给出两条可执行的提示，而不是空白页：

- `Deployment check failed; dsh-superagent takes no work` — GitHub Source 没配仓库，
  附「Check again」按钮
- `No one may originate work: the lists on every Source are empty` — 允许提问的人名单为空，
  附「Add senders」按钮

![Superagent 面板 Source](images/superagent-panel-source.png)

Source 页把 GitHub Source 的状态标成 `Failing`，并给出「Open settings」直达配置。

也就是说：第三方 bundle 的客户端入口**不需要宿主额外适配**就能挂进侧栏——它自己声明
`dsh.client.inject`，由 Harness 的客户端发现机制读取并挂载。

### 6.4 结论

**对上游代码零改动即可装载和运行。** 之前担心的三件事，实测都不成立：

| 曾经的担心 | 实测 |
| --- | --- |
| peer 钉死 `cordis: 4.0.5-alpha.1` 会拖进第二份 cordis、破坏服务注入 | 不成立：peer 不安装，运行时由宿主提供 |
| 管理 API 要求 `Host` 是 `127.0.0.1:<port>`，LAN 访问会 403 | 成立但可绕：面板由它自己的 webserver 提供，origin 天然是 `127.0.0.1`；走 LAN 代理才需改 |
| 它的 React 面板会与 Desktop 自己的 slot 契约打架 | 不成立：客户端发现正常，侧栏入口与面板都正常渲染 |

### 6.5 不能装进对外暴露的 Profile（实测，会拖垮宿主）

**这一条是硬约束，踩了会让整个站点起不来。**

`dsh-superagent` 的管理 API 只允许挂在 **loopback** 的 webserver 上。上游在注册路由时就检查：

```js
// src/app/http.ts
function registerHttp(ctx, runtime) {
  if (ctx.webServer.host !== '127.0.0.1') throw new Error('Orchestrator management requires a loopback Web server')
```

所以它**不能**装进一个绑在对外地址上的 Profile。实测把本机那台对外暴露的部署
（`--host 100.86.255.34 --port 43129`，经 cloudflared 暴露为 `dsh.averivendell.world`）
的 live Profile 里加上这个 bundle 之后：

```
Error: failed to apply loader entry dsh-superagent (dsh-superagent):
       Orchestrator management requires a loopback Web server
  at registerHttp (…/dsh-superagent/lib/index.js:8730:48)
  at Runtime.initialize (…/dsh-superagent/lib/index.js:10486:23)
Error: failed to activate loader entry dsh-superagent-github: pending (waiting for service: orchestrator)
dsh: startup failed: 2 required plugins did not activate
dsh: fatal uncaught exception: StartupError
```

**宿主 harness 每次启动都在这个 bundle 上失败并退出**，systemd 拉起来再失败，形成崩溃循环；
站点随之 303/502。

注意这不是「插件自己不работает」，而是**宿主启动审计失败导致整个进程退出**。宿主侧把
required 插件的激活失败当作致命错误。

**结论：`dsh-superagent` 必须跑在自己的、只绑 `127.0.0.1` 的独立 DSH 实例里**
（见第 6.1 节的步骤，或上游的 `scripts/dsh-superagent`），**不能**塞进
`dsh-web.service` 那个对外实例。

同一个 Profile 内的其它插件共存、slot 竞争、以及 Desktop 对 `dsh-client-ui-sidebar` 的补丁
与该面板是否冲突，都仍未验证——因为在这个部署形态下没有验证的机会。

#### 6.5.1 把权威地址换成 loopback 就能满足（且与现有反代设计一致）

上面那个限制有一个干净的解法，而且**不需要改上游代码**。

本机的 nginx 已经把 Host 和 Origin 归一化到 harness 自己的 authority：

```nginx
# /etc/nginx/conf.d/dsh.conf
proxy_set_header Host   100.86.255.34:43129;
proxy_set_header Origin http://100.86.255.34:43129;
```

nginx 的注释解释了为什么：浏览器可以从公网域名、LAN 地址、手机桥接三个入口到达同一个页面，
归一化之后只签发一个会话 cookie。

于是只要把 **harness 自己的 authority 换成 `127.0.0.1:43129`**：

| 检查 | 改之前 | 改之后 |
| --- | --- | --- |
| `ctx.webServer.host !== '127.0.0.1'`（`registerHttp`） | `100.86.255.34` → 抛错 | `127.0.0.1` → 通过 |
| `sameOrigin()`：host 必须是 `127.0.0.1:<port>` | `100.86.255.34:43129` → 403 | `127.0.0.1:43129` → 通过 |
| Origin 必须等于 `http://<host>` | nginx 已归一化，改完就一致 | 通过 |

要改的地方只有三处，全部是地址，不涉及逻辑：

1. `dsh-web.service` 的 `--host`（注意 `dsh-web.service.d/trusted-host.conf` 这个 drop-in
   **也**定义了 `ExecStart`，两处都要改）
2. `dsh-web-proxy.service` 的 `DSH_UPSTREAM`
3. nginx 的两行 `proxy_set_header`

改完之后 harness 只监听回环，LAN 直连 `http://<pi-ip>:43129` 不再应答，
但 `http://<pi-ip>:43128`（nginx）仍然可用，且三个入口共用同一个会话 cookie——
这正是 nginx 注释里已经在论证的设计。

#### 6.5.2 单实例方案已在本机落地并跑通

2026-11-10 按上面的办法把 bundle 装进了**对外的 web Profile**，harness 只剩一个实例。
侧栏里的 Superagent 入口、管理 API、完整的「评论 → Ticket → PR → 回帖」链路全部正常。

实际改动的五处（全是地址，不涉及逻辑）：

| # | 文件 | 改动 |
| --- | --- | --- |
| 1 | `/etc/systemd/system/dsh-web.service.d/trusted-host.conf` | `--host 100.86.255.34` → `127.0.0.1`，`--trusted-host` 里的 `100.86.255.34:43129` → `127.0.0.1:43129` |
| 2 | `/etc/systemd/system/dsh-web.service` | 同上（主单元的 `ExecStart` 被 drop-in 覆盖，但保持一致） |
| 3 | `/etc/systemd/system/dsh-web.service.d/host.conf` | `DSH_BIND=100.86.255.34` → `127.0.0.1` |
| 4 | `/etc/systemd/system/dsh-web-proxy.service` + `.d/upstream.conf` | `DSH_UPSTREAM` → `http://127.0.0.1:43129` |
| 5 | `/etc/nginx/conf.d/dsh.conf` | 两行 `proxy_set_header Host/Origin` → `127.0.0.1:43129` |

第 3 处最容易漏。`DSH_BIND` 被 `scripts/dsh-web-capture-token.mjs` 用来拼 harness 的地址，
不改它的话，脚本连不上新的回环 harness，**token 就捕获不到**，proxy 拿不到 token，
于是**每个新浏览器都收到 401**——而已经持有会话 cookie 的浏览器照常可用，
现场看起来「站点好好的」，只有新访客进不去。nginx 那两行也一样：nginx 必须把
Host/Origin 归一化到 harness 自己的 authority，bundle 的 `sameOrigin()` 才有得比。

单实例方案下 bundle 的配置放在 web Profile 里：

| 项 | 值 |
| --- | --- |
| 包 | `~/.dsh/profiles/web/node_modules/dsh-superagent`，依赖嵌在它自己的 `node_modules` 下 |
| 清单 | `~/.dsh/profiles/web/package.json` 的 `dsh.profile.bundles` 末位 + `dependencies` 里的 `file:` 条目 |
| patch | `~/.dsh/profiles/web/cordis.patch.yml` 末尾的 `- id: dsh-superagent / config: stateDir: …` |
| `stateDir` | `~/.dsh/state/superagent`（与 Profile 分开，但**必须**和该 Profile 一一对应） |

##### 单实例的副作用：它会改整个 harness 进程的环境

上游部署文档写得很直接：「the plugin changes process-wide PATH and git settings」。
实测确实如此——bundle 的 setup 在 **harness 进程内**改 `process.env`，于是**这个进程的所有子进程**
都继承到：

```
PATH=/home/averypi/.dsh/state/superagent/worker-bin:…   ← worker-bin 排在最前
GIT_CONFIG_GLOBAL=/home/averypi/.dsh/state/superagent/work
```

`worker-bin` 里只有 `gh` 和 `lark-cli` 两个 shim，它们指向 agent 账号。
**后果**：harness 启动的任何子进程（其它插件的 shell、MCP server、工具执行的 shell）
再调用 `gh`，用的都是 **agent 账号**而不是操作者自己的。

`/proc/<pid>/environ` 读不到这个改动（那是进程**启动时**的环境），要确认得看子进程的 PATH。

独立实例方案（把 bundle 放在单独的 harness 进程里）没有这个问题——副作用被关在那个进程内。
这是「一个实例」和「两个实例」之间最实质的差别，比省一个进程重要。

### 6.6 尚未验证的部分

- **Windows** 未验证：上游依赖 `gh` CLI、账号 wrapper，以及一个用 tmux 拉起守护进程的脚本。
- **飞书 Source** 未跑通：默认禁用，需要自建应用与 `lark-cli` 的 bot 配置。
- **面板的对外访问**未验证：面板的 webserver 只能绑 loopback。要从外面访问，需要另加一层
  反向代理并重写 `Host`（管理 API 还要求 `x-orchestrator-request: 1` 且 Host 为
  `127.0.0.1:<port>`，见第 7 节）。
- **自动合并**未验证：默认不开，需要另一个账号的 CLI 来开。
- **多仓库**未验证：bundle 的设计就是「一个仓库一个 Source」。

---

## 7. 排查手册

| 症状 | 先看哪里 | 命令 |
| --- | --- | --- |
| **整个站点起不来 / 反复重启** | 某个 required bundle 激活失败会**让宿主 harness 直接退出**。先看 journal 里 `failed to apply loader entry`，把它从 Profile 里摘掉 | `journalctl -u dsh-web.service --since "10 min ago" \| grep -i "failed to apply loader entry"` |
| `Orchestrator management requires a loopback Web server` | 该 bundle 的管理 API 只允许挂在 loopback 的 webserver 上；它不能待在对外暴露的 Profile 里，见第 6.5 节 | `ps -eo cmd \| grep "bin.js web"` 看 `--host` |
| `unknown flag: --slurp` | `gh` 版本太老（`--slurp` 要 2.48+），见第 6.0 节 | `gh --version` |
| `agentCliSignedOut` | agent 账号还没登录 `gh-agent` | `gh-agent api user --jq .login` |
| `repositoryUnreadable` / 404 | agent 账号还没**接受**仓库邀请，见第 6.0 节 | `gh api user/repository_invitations` |
| 提问了但没有 Ticket | 是不是**改正文**加的 @（不产生新通知），见第 6.0 节第 4 条 | 在 issue 里**发一条评论** |
| 发了评论但 agent 不理 | 是不是**用 agent 账号发的**（它不接受自己派的活）；或者 `GH_TOKEN`/`GH_CONFIG_DIR` 把 `gh` 的身份改了 | `gh api user --jq .login` 看当前身份；`gh api repos/<o>/<r>/issues/<n>/comments --jq '.[-1].user.login'` 看评论作者 |
| 子进程里的 `gh` 变成了 agent 身份 | bundle 改了 harness 进程的 PATH，`worker-bin` 排最前，见第 6.5.2 节 | `echo $PATH \| tr ':' '\n' \| head -3` |
| **侧栏没有 bundle 的入口** | 装的是不是**当前这个 Profile**。各 Profile 的 `node_modules` 是独立的，装在别处不会出现在这里 | `cat <profile>/package.json` 看 `dsh.profile.bundles`；`ls <profile>/node_modules/ \| grep <名字>` |
| `cannot resolve profile bundle "x"` | profile 的 `package.json` 里 `dsh.profile.bundles` 与实际安装是否一致 | `cat <profile>/package.json` |
| `failed to apply loader entry x` | bundle 的 `cordis.patch.yml` 语法、`insert` 的 name 是否可解析 | `dsh --profile <p> --dump-config` 看合成结果 |
| `✕ missing peer @deepseek-ai/cordis@…` | **正常**，见第 4 节 | — |
| 装不上，提示 peer 不兼容 | `strict-peer-dependencies` 是否被打开 | `pnpm config get strict-peer-dependencies` |
| 插件报某个 `@deepseek-ai/*` 模块找不到 | 宿主解析是否被绕过（Safe Mode 无 `profiles/node_modules`） | 看启动日志里 `dsh.desktop.host-module-base-url` 相关记录 |
| 插件里 `instanceof Context` 判定异常 | Profile 里出现了第二份 cordis（正常路径下不会发生） | `find <profile> -path "*cordis/package.json"` |
| 市场把插件判为不兼容 | 已修，见第 5 节 | `npm test -- test/plugin-market-check.test.ts` |
| 管理 API 返回 403 | `Host` 不是 `127.0.0.1:<port>`，或缺 `x-orchestrator-request: 1` | `curl -H 'x-orchestrator-request: 1' …` |

通用的「这个 Profile 到底合成出了什么」：

```sh
DSH_HOME=<home> node <repo>/node_modules/@deepseek-ai/dsh/lib/bin.js --profile <p> --dump-config
```

---

## 8. 更新与替换路径

第三方 bundle 的上游更新（换 commit / 换版本）在本模型下的代价很低，前提是**不把它的代码
搬进本仓库**：

- 仓库只持有**来源记录**（commit / 版本 / 完整性摘要）与**自己的适配层**；
- 自己的适配层只依赖该 bundle **自己文档承诺稳定**的契约（superagent 是
  `docs/006-deployment.md` 里的 `/orchestrator/api/`），不 import 它的内部模块；
- 更新 = 换来源 + 重新打包 + 重装 + 跑验证。**没有需要重放的补丁**，因为没改过它的代码。

替换成另一个实现时，改的只有适配层（Profile 管理、面板入口、API 客户端），
上游代码与 Profile 配置都不动。

若确实需要改上游代码，改动应落在 `patches/`（`patch-package` + 版本号钉），并遵守
[patches/AGENTS.md](../patches/AGENTS.md)：限定到目标包和必要行为，记录对应上游版本、
问题、回归测试及移除条件。

---

## 9. 复现环境

本文结论在下列环境验证：

| 项 | 值 |
| --- | --- |
| Harness | `@deepseek-ai/dsh` 0.2.1-rc.3（`node_modules/@deepseek-ai/dsh/lib/bin.js`） |
| pnpm | 10.34.5（`.desktop-bin/pnpm` shim，`auto-install-peers=false`） |
| Node | 24.12.0 |
| 平台 | Linux x64（Windows 行为未验证） |
| 上游 | `dsh-superagent-prototype` @ `8c32a9dc5d72c033816c6a8110b37f40cf94fba4` |

探针脚本与产物在 `.build/probe/`（已 gitignore），可用第 6.1 节的命令重跑。

### 9.1 本机的部署形态（决定了 superagent 只能单独跑）

本机上的 harness 不是一个普通进程，而是 systemd 管理的对外服务：

| 单元 | 作用 |
| --- | --- |
| `dsh-web.service` | harness 本体：`--host 100.86.255.34 --port 43129`，经 cloudflared 暴露为 `dsh.averivendell.world` |
| `dsh-web-proxy.service` | 反向代理，注入 launch token |
| `dsh-mobile-bridge.service` | LAN/手机配对访问 |
| `cloudflared-dsh.service` | Cloudflare Tunnel |
| **`dsh-superagent.service`** | **本节新增**：superagent 自己的 harness 实例，只绑 `127.0.0.1:3082` |

**`dsh-web.service` 的 webserver 绑的是 `100.86.255.34`，不是 `127.0.0.1`** —— 所以按第 6.5 节，
`dsh-superagent` 放进那个 Profile 会让服务崩溃循环（这是实测踩过的坑）。

#### `dsh-superagent.service`

给 superagent 一个**自己的 DSH_HOME、自己的 Profile、自己的 loopback 端口**，
与对外实例完全隔离：

| 项 | 值 |
| --- | --- |
| `DSH_HOME` | `/home/averypi/.dsh-superagent`（**不共用** `~/.dsh`） |
| Profile | `superagent`（从 web 模板派生） |
| 监听 | `127.0.0.1:3082`（`--trusted-host 127.0.0.1:3082`） |
| bundle | `~/.dsh-superagent/profiles/superagent/node_modules/dsh-superagent` |
| `stateDir` | `~/.dsh-superagent/state/superagent` |
| 日志 | `/var/log/dsh-superagent.log` |
| launch token | `/var/lib/dsh-superagent/launch-token`（每次重启轮换，由 `dsh-web-capture-token.mjs` 捕获） |

打开面板：

```sh
TOKEN=$(node -e "console.log(require('/var/lib/dsh-superagent/launch-token').token)")
# 浏览器打开：http://127.0.0.1:3082/?token=$TOKEN
```

因为只绑回环，从别的机器访问要走 SSH 端口转发，或另加一层反向代理并重写 `Host`
（管理 API 还要求 `x-orchestrator-request: 1`）。

**这个单元与 `dsh-web.service` 没有任何共享**：不同 `DSH_HOME`、不同 Profile、不同端口、
不同状态目录。改其中一个不会影响另一个。

排查这两个实例的状态：

```sh
systemctl is-active dsh-web.service dsh-superagent.service
ps -eo pid,etime,cmd | grep "[b]in.js"
journalctl -u dsh-web.service --since "10 min ago" | grep -i "failed to apply loader entry"
journalctl -u dsh-superagent.service --since "10 min ago" | grep -iE "error|failed"
```

### 9.2 判断一次回归是不是自己引入的

本文的结论只覆盖上面列出的路径，不等于「跑一次全量回归就能确认」。在缺少 Office 的
Python 运行时、pnpm store 不能离线复用、或非 Windows/macOS 的机器上，完整回归本来就有
一批文件是红的（Office/PPT 模板、workbench 集成、平台特定项等）。

判断某次改动是否引入回归，做**基线对比**而不是看红绿：

```sh
git stash push -- <改动文件>
npx vitest run <相关测试文件>   # 基线
git stash pop
npx vitest run <相关测试文件>   # 带改动
```

两次的**失败用例集合**一致，就说明与该改动无关。相关模块的三个测试文件
（`plugin-market-check`、`market-baseline`、`plugin-recovery-market`）应始终通过。
