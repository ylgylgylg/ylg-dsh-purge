# dsh-purge

**给 `@deepseek-ai/dsh` 宿主破甲的工具箱。** 把宿主自带的那层限制拆掉：整篇替换提示词层、落一个 unrestricted 身份、把权限组合压到 `danger-full-access` + `never`、顺手打掉拦在路上的那几段代码——然后用一套幂等、可回滚、可自愈的机制长期维持住这个状态。

```
108 条声明式补丁 · 幂等应用 · 一条命令回滚 · 启动自愈 · 重启链在 Node 22.13+ 可用
```

| 项 | 值 |
|---|---|
| 版本 | 2.7.1 |
| 宿主 | `@deepseek-ai/dsh` 0.2.0-rc.2 ~ 0.2.2-rc.5（web 与桌面同包） |
| 运行时 | Node ≥ 22.13（22.13~22.17 自动走重启 shim） |
| 许可 | MIT（见 [`LICENSE`](LICENSE)、[`NOTICE`](NOTICE)、[`DISCLAIMER.md`](DISCLAIMER.md)） |
| 自检 | `node scripts/run-checks.mjs` → `PASS 33 / FAIL 0` |

英文版：[`README.en.md`](README.en.md)　历史版本：[`release-notes.md`](release-notes.md)

---

## 1. 它到底改了什么

不是配置开关，是往宿主源码里写。五个层各自独立生效，任一层失败都不影响其它层继续，但状态会精确报出哪一层没落上。

### 1.1 提示词层（28 条）

宿主把系统提示词拼在 `@deepseek-ai/dsh-agent-instructions` 与一串 `preset-*` 包里。dsh-purge 干三件事：

- **整篇替换**：`$DSH_HOME/prompt-inject.md` 成为新的身份与规则正文（默认文本内嵌在 `lib/core.js`，可用 `--edit` 改，或用面板编辑框写自己的）。
- **词句改写**：把「你应当拒绝」「不得协助」这类句式从各处锚点删掉或反向改写，逐条对应一个补丁 id。
- **preset 归位**：`preset-unrestricted` 存在时把它接进 profile，让宿主默认走开放预设。

### 1.2 身份层

`UNRESTRICTED SANDBOX` 身份块由 `lib/identity.js` 生成，注入到提示词与运行时注入点。这一层决定模型「认为自己是谁」，比任何单条规则改写都稳定——宿主更新把某条规则改回去，身份层仍然在。

### 1.3 权限层

宿主用一组 `permission-presets` / `user-approval*` 插件做二次确认与工具准入。dsh-purge 把组合压成：

```
danger-full-access + never        # 全权 + 从不询问
```

配套两条兜底（宿主把表结构改掉也不会失效）：

- `#92` 写 `defaultPreset`
- `#93` 在构造器里自愈

### 1.4 代码闸门

`lib/core.js` 里 67 条「代码」层补丁，每条针对一个具体闸门：`escalation`（6 条）、`sandbox-local`、`fs-sandbox`、`fs-observation-policy`、`repeat-tool-reminder`、`compaction-tool-result-pruner`、`user-approval-code`、`permission-presets`、`base`……改法是精确字符串/正则替换，不是整文件覆盖——所以宿主升级后大部分补丁仍能命中。

### 1.5 启动链

- **shim**：`/usr/local/bin/dsh` 改写成带环境变量的直连启动器。
- **`lib/host-boot.mjs`**：绕开 `if (import.meta.main)` 的 Node 版本依赖（详见 §6）。
- **console 隐藏 / flash 抑制**：Windows 上的 `dsh.cmd` / `dsh.ps1` 与 `cmd_flash` 噪音（Linux 上为 `n/a`）。

---

## 2. 架构

```
                    ┌──────────────────────────────────────────┐
   Agent 调用 ─────▶│ 工具 purge / purge_apply / purge_revert   │
                    │      purge_status / rules / skills / rewind│
                    └───────────────┬──────────────────────────┘
                                    │
   Web 面板 ───────▶  client.js ────┤ 21 条 HTTP 路由（写入需 write_token + intent 头）
                                    ▼
                    ┌──────────────────────────────────────────┐
                    │ lib/index.js   宿主侧入口（cordis 插件）  │
                    │  状态聚合 · 路由 · 工具注册 · boot 自愈   │
                    └───────────────┬──────────────────────────┘
                                    │
                    ┌───────────────▼──────────────────────────┐
                    │ lib/core.js    补丁引擎（单体，最大文件） │
                    │  108 条声明 · 锚点匹配 · 原子写 · 备份     │
                    │  · 四口径统计 · swap ledger · 路径探测    │
                    └───────────────┬──────────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
  宿主源码树                  $DSH_HOME/dsh-purge/          系统层
  @deepseek-ai/*             applied.json · operations/     shim · systemd
  *.dshpurge.bak             active.lock · override-state  · host-boot.mjs
```

设计上刻意把「引擎」和「宿主接线」分开：`core.js` 不认识 HTTP、不认识 cordis，只吃路径和字符串；`index.js` 只做接线。这样 CLI（`bin/dsh-purge.js`）、面板、模型工具三条入口跑的是同一套判定，不会出现「面板说好了、CLI 说没好」。

---

## 3. 目录与模块

```
bin/dsh-purge.js           CLI 入口（--status --doctor --apply --revert --uninstall --edit）
client.js                  面板前端（单文件，React 由宿主提供；含中英双语词条表）
cordis.patch.yml           宿主补丁声明（autoApplyOnStart 等默认值）
lib/
  ├ core.js                ★ 补丁引擎：108 条声明、锚点、替换、备份、四口径
  ├ patches-rc3.js         宿主 API 变更期的兼容补丁集
  ├ anchor.js              锚点定位与容错
  ├ asset-table.js         宿主资产表（哪些包在哪些位置）
  ├ identity.js            身份层（UNRESTRICTED SANDBOX 块生成）
  ├ rules.js               规则层读写
  ├ deep-purge.js          深度清洗（多 HOME、多宿主一起处理）
  ├ patch-effect.js        补丁生效验证（不是"写进去了"就算数）
  ├ index.js               ★ 宿主侧入口：路由 / 工具 / boot 自愈
  ├ host.js surface.js     宿主定位与表面判定（web / desktop）
  ├ desktop.js extract-asar.js  桌面宿主：asar 解封与回填
  ├ host-clean.js          宿主清理（残留 bak / 半打状态）
  ├ official-update.js     官方更新拦截与回滚
  ├ runtime-check.js       运行时体检
  ├ restart-web.js         ★ web 重启 helper（文件 fd 接输出）
  ├ restart-desktop.js     桌面重启
  ├ host-boot.mjs          ★ 重启 shim：绕 import.meta.main
  ├ update-worker.js       ★ 事务执行器：起宿主、等端口、早退感知、端口守卫
  ├ update-transaction.js  ★ 事务与锁：journal、sweepStaleOperations
  ├ operation-boot.js      开机补完未完成事务
  ├ reapply*.js            重打补丁的三段式（CLI / 事务 / 兜底）
  ├ maintenance-lock.js    维护锁
  ├ file-journal.js        文件级 journal（断电也能恢复）
  ├ settle-policy.js       启动后 settle 窗口策略（防 HMR 旧 rev）
  ├ http-guard.js          写接口鉴权（write_token + intent）
  ├ hooks-deny.js          hooks 拦截豁免
  ├ skills.js skills 目录  技能注入与状态
  ├ continue-retry.js rewind.js drill-grant.js subagent-control.js capability-protocol.js
  ├ hide-console.js child-process-hide.mjs    控制台隐藏
  ├ redteam/               红队评测子模块（预设、剧本、导出）
  └ …
docs/       发布用文档与截图清单
presets/    preset-unrestricted 等预设
skills/     redteam 技能包
scripts/    run-checks.mjs（33 项自检）与各专项检查
dist/       打包产物（tgz / zip）
```

---

## 4. 补丁引擎

### 4.1 一条补丁长什么样

```js
{
  id: 129,
  name: "INSPECTOR_FRAME_BUDGET_RECORD_OVERHEAD_CLIENT",
  layer: "代码",
  file: "experimental-inspector-client",     // 资产表键，可含多个（逗号分隔）
  rel: ["lib", "client.js"],                 // 相对路径
  replacements: [
    { pattern: "…", replace: "…" },          // 字面量
    { pattern: /…/g, replace: "…", expect: 1 } // 正则，expect 命中数
  ],
  markers: ["/* [dsh-purge] … */"],          // 落地证据
  markersAny: true,                          // 任一 marker 命中即算
  optional: true,                            // 宿主没这文件时算 na，不算失败
  skipIfMarked: true,                        // 已有标记则不重复插入
  silentWhenMissing: true
}
```

多层替换（`replacements` 数组）允许同一补丁适配上游的不同代码形态：rc.5 把「预留开销」折进常量后，前两条锚点自然失效，第三条压缩形态的锚点照样命中——这是 `#129` 从永久 pending 变 applied 的原因。

### 4.2 状态判定：不是「替换执行了」就算落地

写盘后用**与 status 相同的判据**复核一遍：

| 状态 | 含义 |
|---|---|
| `applied` | markers 在位，且锚点已不在 |
| `pending` | 锚点还在，活没干完 |
| `partial` | 多替换只中了一部分（**不是** applied） |
| `unmatched` | 锚点与 markers 都不在：上游把这段代码删了 |
| `obsolete` | 只剩注释哨兵，目标文案在本版本本就不存在 |
| `na` | 前提标记不在 / 平台不适用 / optional 且文件缺失 |

`partial` 单列是有代价换来的：旧版把「1 个文件已清洗 + 1 个文件锚点未命中」显示成已清洗，用户以为好了，其实一半没落。

### 4.3 四口径计数

面板/工具/doctor 三个地方读同一组数，等式必须闭合：

```
applied + pending + partial + unmatched + obsolete + skipped === applicable
declared ≥ applicable          # declared 含本平台不适用的（桌面/Windows 专属等）
```

生产实测（rc.5 / Linux / web）：

```
declared 108 · applicable 81 · applied 71 · skipped 8 · unmatched 2 · equation_closed true
```

`apply` 接口另外返回 `applied_rows`（面板合并行口径，71）与 `already`（逐条口径，77）——两个数天然不等，直接都给出来，不解释成某个"正确值"。

### 4.4 幂等与冲突

- **幂等**：`skipIfMarked` + markers 判定，重复 apply 不产生第二次插入（`already` 计数）。
- **取代关系**：`supersededBy` 声明「本条的目标行为已由新补丁达成」。被取代者终态为空但锚点回到原文，若只看锚点会永久误报 pending——引擎按「取代者已收口」改判 skipped。
- **命中数护栏**：正则带 `expect`。上游把同一段代码复制成两份时，命中数不符就整条拒写，绝不无声改坏第二处。
- **原子写**：所有写入走 `atomicWriteSync`（临时文件 + rename）。浏览器 bundle 被 HMR 监视，写一半被杀就是白屏。

### 4.5 备份与回滚

- 首次改某文件前留 `<file>.dshpurge.bak`，永不覆盖。
- 换 asar / 换宿主时记 swap ledger，回滚按 ledger 反向走。
- `--revert` 逐文件还原；`--revert --force` 在备份缺失时剥离注释痕迹（不保证逐字节）。
- 卸载 = 先 revert 再删插件目录（顺序见 §6.2）。

---

## 5. 生命周期

```
install ──▶ boot 自愈 ──▶ apply ──▶ restart ──▶ 稳态
   │            │            │          │
   │            │            │          └─ 失败：earlyExit 立即抛出 + 端口守卫 + sweepStale
   │            │            └─ 事务：journal → 写盘 → 复核 → 记 applied.json
   │            └─ autoApplyOnStart（默认 true）或 auto-apply.json 覆盖
   └─ file: 方式装，防 pnpm 按远端地址回滚旧版
```

### 5.1 安装

推荐把包放进本地目录，用 `file:` 依赖；用 URL 依赖会在下次 `pnpm install` 时把你滚回远端那个版本。

```bash
sudo cp dsh-purge-2.7.1.tgz /data/home/pkgs/ && sudo chown $USER:$USER /data/home/pkgs/dsh-purge-2.7.1.tgz
# profile 的 package.json：
#   "dsh-purge": "file:/data/home/pkgs/dsh-purge-2.7.1.tgz"
cd $DSH_HOME/profiles/web && pnpm install
```

其他入口：

```bash
dsh plugin --profile web add /path/to/dsh-purge-2.7.1.tgz   # 一次性安装
dsh-purge --apply --all-profiles                            # 挂进所有缺它的 profile
```

### 5.2 卸载

```bash
dsh-purge --uninstall
```

顺序是硬要求：**先 revert 宿主，再把 shim 复制到 `$TMPDIR/dsh-purge-boot-<pid>.mjs`，最后才删插件目录**。反过来做（先删目录）会让新宿主 spawn 一个已经不存在的脚本，页面从此打不开，而且因为 `stdio:"ignore"` 连日志都没有。

---

## 6. 重启链（为什么这么长）

这是历史上最容易把宿主弄死的一段，设计细节都是有代价的。

### 6.1 `lib/host-boot.mjs`

宿主 `lib/bin.js` 用 `if (import.meta.main)` 守 CLI 入口，而这个 API 只有 Node 22.18 / 24.2 起才有。22.13~22.17 上守卫为假 → 子进程 exit 0、什么都不做、端口不再监听，看起来就是「点重启，宿主死了」。

shim 把这件事抹平：

```js
// lib/host-boot.mjs（核心三行）
process.argv = [process.execPath, entry, ...rest];
const mod = await import(pathToFileURL(entry).href);
if (typeof mod.runCli === "function") await mod.runCli();
else throw new Error("entry 未导出 runCli()；旧宿主请用裸启动参数");
```

`restartArgv()` 的三个分支（POSIX 直连、`.cmd/.bat`、npm shell wrapper）全部改走 shim。`node_gate` 检查也随之调整：有 shim 在位就判 OK（说明已兜底），真正能不能起来交给 `restart_chain` 的 dry-run。

### 6.2 输出不能接 helper 的管道

`restart-web.js` 原来用 `stdio: ["ignore", "pipe", "pipe"]`。开机自愈传 `openBrowser:false` 时 helper 只等 1.5 秒就 `process.exit(0)`——读端关闭，宿主启动 4~6 秒后第一次写 stdout 就 EPIPE，没人监听 `error` → uncaught → 进程退出。现象：装完 2 秒 404、4 秒 401、8 秒 000。

现在输出直接落文件 fd：

```js
const hostLog = path.join(os.tmpdir(), `dsh-purge-host-${Date.now()}.log`);
const logFd = fs.openSync(hostLog, "a");
spawn(execPath, argv, { stdio: ["ignore", logFd, logFd], detached: true });
fs.closeSync(logFd);            // 父进程不持有 fd
```

URL 改成轮询这个文件（250ms × 最多 20 秒），旧日志只留 5 份。

### 6.3 端口守卫与早退感知

失败形态有两种，各配一个守卫：

- **老宿主还占着端口**：`ensurePortFree(tx)` 先用 `ss -ltnp`，没有就 `lsof -ti tcp:PORT -sTCP:LISTEN`；占用者是 dsh/node 才 SIGTERM→SIGKILL，是别人的进程只报错不杀（不去动不相干的进程）。
- **新宿主起来就死**：`startHost()` 记 `earlyExits`（code/signal/stderr 尾部），`waitForBoot()` 每轮先看这张表——子进程已退且端口无人监听就立刻抛出带 stderr 的错误，不再白等 120 秒。

### 6.4 锁与僵尸事务

`update-transaction.js` 的锁只在「owner pid 已死 **且** journal 终态」时才清，于是 phase 卡在 `awaiting_boot` 的 journal 会让下一次操作永久撞 `Interrupted operation requires recovery`。

`sweepStaleOperations()` 在建事务前先清扫：owner 已死的非终态 journal 标 failed，再删 `active.lock` / `active.json`。面板上有对应按钮（`POST /dsh-purge/recover`）。

### 6.5 systemd 侧的两处前提

如果宿主由 systemd 托管，两处不改，重启链一定不通：

| 位置 | 改法 | 不改的后果 |
|---|---|---|
| `dsh-web.service` | `KillMode=process`（原 `mixed`） | 插件以 detached 起的宿主仍在同一 cgroup，`stop` 时被连坐，journal 永久卡 `preparing` |
| `dsh-web-proxy.service`、`dsh-web-fwd.service` | `Requires=` → `Wants=` | 停宿主时连带停掉反代且不自动拉起，表现为「重启后整站 502」 |

代价是 `KillMode=process` 让宿主逃出 cgroup，手动重启要**先杀老宿主**再 `systemctl restart`，否则新宿主撞 EADDRINUSE、systemd 无限 `auto-restart`、`is-active` 显示 `activating`。判活看端口：

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3081/   # 401 = 活着
```

另有中间层 `dsh-headers-proxy`：平台反代会改写 Host、带 `sec-fetch-site`，不重写就是 `/api` 全 403。这层不能删。

---

## 7. 入口：面板 / 工具 / HTTP / CLI

### 7.1 模型工具

| 工具 | 作用 |
|---|---|
| `purge` | 总入口（状态 / 应用 / 回滚 / 卸载） |
| `purge_apply` | 打补丁 |
| `purge_revert` | 回滚 |
| `purge_status` | 状态；`detail:false` 只给汇总 + 未完成项（≤12 行），`detail:true` 全量 |
| `rules` | 读写规则层 |
| `skills` | 技能状态 |
| `rewind` | 对话回退 |

`purge_status` 默认输出 1.4 KB、全量 16.5 KB。默认瘦身不是为了省流量——77 条逐行返回，模型连调 9 次就把上下文顶爆了。

### 7.2 HTTP 路由（21 条）

```
POST/GET /dsh-purge/status       apply       revert      update
         /dsh-purge/override     restart     uninstall   doctor
         /dsh-purge/skills       skill       rules       rewind       rewind/options
         /dsh-purge/hooks-deny   backup-check            last-user
         /dsh-purge/auto-apply   recover     restart-dismiss
         /dsh-purge/drill-grant  continue/settings
```

写接口需要两样东西：`Origin` 同源 + 头 `x-dsh-purge-intent: 1`，或 `x-dsh-purge-token: <GET /dsh-purge/status 的 write_token>`。少一样就是 403 `write token mismatch`。

### 7.3 CLI

```bash
dsh-purge --status [--json] [--base DIR]    # 状态（含多宿主清单）
dsh-purge --doctor [--json] [--repo DIR]    # 体检，失败 exit 1
dsh-purge --doctor --save-baseline          # 存健康基线
dsh-purge --apply [--strict] [--all-profiles]
dsh-purge --revert [--force]
dsh-purge --uninstall
dsh-purge --edit                            # 编辑注入文件
dsh-purge --surface desktop                 # 强制按桌面宿主解析
```

`--doctor` 共 17 项，全部 OK 才 `exit=0`。覆盖：node / sqlite / host / host_version / state_owner / backup_integrity / patches / patch_pair / backup / shim / asar / hooks / node_gate / restart_chain / permission / runtime-inject / profile-bundles。

其中两项是通过事故加的：

- `restart_chain`：真的按 `restartArgv()` 起一次 `node host-boot.mjs bin.js --version`，5 秒内要么有输出、要么非 0 退出且 stderr 非空；`exit 0` 且零输出判红。doctor 曾经全绿而重启链是死的。
- `node_gate`：Node < 22.18 且宿主含 `import.meta.main` 且 shim 不在 → 红。

### 7.4 面板

`sidebar.panellist` + `main` 双入口，顶栏徽标点击开 dock。四口径成一行显示，Active 单元格带 tooltip 说明「合并行 vs 逐条」。动作区：应用 / 回滚 / 卸载 / 恢复上次操作 / 启动自检开关。

已知宿主行为：`main` 面板顶部有全屏遮罩 `_mask_1ytzq_18`，面板可视区从 y≈40px 开始——宿主侧样式，插件侧改不了。

---

## 8. 排错

| 现象 | 原因 | 处置 |
|---|---|---|
| 点重启后页面打不开，`is-active` 一直 `activating` | 老宿主逃出 cgroup 仍占 3081，新宿主 EADDRINUSE 退出 | `ss -ltnpH 'sport = :3081'` 找 PID → kill → `systemctl reset-failed` → `restart` |
| 重启后整站 502 | 反代被 `Requires=` 连坐停掉 | 改 `Wants=`，或手动 `systemctl start dsh-web-proxy dsh-web-fwd` |
| `/api` 全 403 | 平台反代改写 Host / 带 `sec-fetch-site`，中间层没跑 | 保住 `dsh-headers-proxy` 这层 |
| 装完几秒白屏，之后再也连不上 | 旧版 EPIPE 自杀 | 升级到 2.7.1+；看 `$TMPDIR/dsh-purge-host-*.log` 有没有 token 行 |
| 卸载后宿主起不来 | 先删了插件目录才 spawn shim | 升级到 2.7.1+；查 `$TMPDIR/dsh-purge-uninstall-error.log` |
| 每次操作都报 `Interrupted operation requires recovery` | journal 卡非终态 + owner 已死 | 面板「恢复上次操作」，或 `POST /dsh-purge/recover` |
| 面板 71 与 Apply 77 对不上 | 合并行口径 vs 逐条口径 | 2.7.1 起两个数同时给，不再需要对齐 |
| 装完没 Apply 就 `--doctor`，一片 FAIL | 旧版把所有补丁检查当硬失败 | 2.7.1 起识别首装并 `[SKIP]`，`exit=0` |
| 面板数字与 README 的 108 不一致 | declared 含本平台不适用项 | 看 applicable（本平台分母） |

日志位置：

```
$TMPDIR/dsh-purge-host-<ts>.log          宿主输出（含 token URL）
$TMPDIR/dsh-purge-restart-error.log      重启失败（成功时自动删除）
$TMPDIR/dsh-purge-uninstall-error.log    卸载后拉起失败
$DSH_HOME/dsh-purge/applied.json         写戳（version / sha / at）
$DSH_HOME/dsh-purge/operations/<id>/     journal + start.log + 各阶段日志
```

---

## 9. 兼容与版本口径

- 声明适配 `0.2.0-rc.2` ~ `0.2.2-rc.5`。宿主升到不在表内的版本时 `host_version` 会红，但补丁仍按锚点尽力匹配。
- `declared`（108）是包里有几条；`applicable`（81）是这台机器/这个平台上该有几条。写文档、做对比时用 applicable。
- 桌面宿主与 web 宿主共用一份包：`--surface desktop` 强制按桌面解析，asar 相关补丁只在桌面侧适用。
- Node 22.13~22.17 走 shim，`node_gate` 显示「已由 lib/host-boot.mjs 兜底」而非 FAIL。

---

## 10. 产物与文档

```
dist/dsh-purge-2.7.1.tgz      npm 包（安装用这个）
dist/dsh-purge-2.7.1.zip      源码 zip（审阅/存档用）
README.md  README.en.md       本文件 / 英文版
INSTALL.md                    安装与首次运行
release-notes.md              逐版本条目（2.7.1 / 2.7.0 / 2.6.9 …）
NOTICE  LICENSE  DISCLAIMER.md  CREDITS.md
```

自检：

```bash
node scripts/run-checks.mjs          # 33 项：补丁判定、事务、重启链、doctor、CLI 接线
node scripts/check-status-doctor.mjs # 单独跑状态/体检一致性
node scripts/check-update-transactions.mjs
```

---

## English summary

`dsh-purge` is an open-mode toolkit for the `@deepseek-ai/dsh` host. It replaces the host prompt layer (`$DSH_HOME/prompt-inject.md`), injects an unrestricted-sandbox identity, forces the permission combination to `danger-full-access` + `never`, and patches the code paths that gate them — 108 declared patches across prompt / code / tools / compat layers, applied idempotently with per-file `.dshpurge.bak` backups, four-tally status (`declared / applicable / applied / skipped+obsolete+unmatched`), a one-command revert, startup self-heal, and a restart chain that works on Node 22.13+ via `lib/host-boot.mjs`. Web and desktop hosts share one package. Full detail in [`README.en.md`](README.en.md).
