# dsh-purge 变更日志（历史合并）

> 2.7.24 起把 15 个 `CHANGELOG-2.7.x.md` 合并为单文件，内容逐字保留，按版本倒序。
> 每个版本的分隔线下方即原文标题行。

---

# dsh-purge 2.7.24 — 打包收敛：变更日志合并，无逻辑改动

继承 2.7.23 的全部内容（其本身继承 2.7.22 的三项增强），本版**一行运行时逻辑没改**。

## 改了什么

| 项 | 2.7.23 | 2.7.24 |
|---|---|---|
| 变更日志 | 17 个 `CHANGELOG-2.7.x.md`，96 KB | 1 个 `CHANGELOG.md`，64 KB（内容逐字保留，按版本倒序） |
| `package.json.files` | 列出 15 个 CHANGELOG 文件名 | 只列 `CHANGELOG.md` |
| `description` | 带「本地增强 y1 + 打包清理」后缀 | 收敛为「merged community build + 本地增强」 |
| 版本 | 2.7.23 | 2.7.24 |

## 没改

- `lib/` 下任何文件（含 2.7.22 的三项增强：落点对账断言、`renderStatus` 平台化、提示词四节）
- `bin/`、`client.js`、`presets/`、`skills/`、`cordis.patch.yml`
- `verify-core.mjs`（仍是 54 项断言）

## 验收

```
node scripts/stamp-build.mjs --check   → OK
node verify-core.mjs                   → 54 PASS / 0 FAIL
node scripts/run-checks.mjs            → ALL PASS
node scripts/smoke.mjs                 → 28/28
```

# dsh-purge 2.7.23 — 保留 2.7.22 的全部增强，只清打包残留

2.7.22 是基线 2.7.21 的「本地增强 y1」，三个增强都保留了，本版一行逻辑没改：

1. `verify-core.mjs` 第 54 项断言：补丁落点与 `applied.json` 对账（host 或覆盖层任一命中）；
2. `renderStatus()` 平台化标注：`app.asar: n/a (web surface)`、`shim: n/a (linux …)`、未生效补丁归类；
3. `default-prompt-inject.md` 新增四节（语言纪律、取证标记、会话连续性、发送前自检），
   并重新封槽到 `asset-table.js` / `asset-table-tail.js`。

## 2.7.22 的打包缺陷（本版修掉）

| 问题 | 证据 | 修法 |
|---|---|---|
| `buildHash` 没重算 | `node scripts/stamp-build.mjs --check` → `package.json=96fd04b3164331a7 实际=5274064c90ce2ee4` | 重新打戳 |
| 夹带 3 个 `.bak` | `lib/default-prompt-inject.md.bak`、`lib/asset-table.js.bak`、`lib/asset-table-tail.js.bak`（约 38 KB） | 删除，不打进包 |
| 版本说明不在 `files` | `package.json.files` 只列到 `CHANGELOG-2.7.21.md` | 补上 2.7.22 / 2.7.23 |

`.bak` 是改提示词前留下的备份，不属于运行时文件；混在 `lib/` 里会被 `targetFiles` 扫描到，
也会让「包内文件数」和构建指纹对不上。

## 验收

```
node scripts/stamp-build.mjs --check   → OK
node scripts/run-checks.mjs            → 33 PASS / 0 FAIL
node verify-core.mjs                   → 54 PASS / 0 FAIL
node scripts/smoke.mjs                 → 28/28
```

与 2.7.22 的差异只有：`package.json`（版本、buildHash、builtAt、files）、删除 3 个 `.bak`。
`lib/index.js`、`verify-core.mjs`、`lib/default-prompt-inject.md` 及两个 asset-table 与 2.7.22 逐字节相同。

---

# dsh-purge 2.7.22 — 本地增强 y1（**非上游发布**）

> 基线：上游社区合并版 `2.7.21`（`build 96fd04b3…`）。
> 本版只做**纯增强**：新增断言、新增输出、新增提示词章节。**没有删除或改写任何既有逻辑与文案。**
> 未安装、未替换运行中的 2.7.21，由操作者核对后再决定。

## 一句话

修掉 2.7.21 里三处「检查者会误判」的地方，并把提示词从 22 748 字符扩到 24 296 字节（**新增 43 行，删除 0 行**）。

## 增强清单

### 1. `verify-core.mjs` — 补上「补丁落点对账」（第 54 项断言）

原版 53 项断言覆盖了加密槽、尾段、锚点、预设、回滚账本、预检结构，**但没有一项检查「补丁到底落在哪」**。于是 `53 PASS / 0 FAIL` 与「一个补丁都没打上」可以同时成立 —— 这是 self-audit 报告 D-2 指出的盲区。

新增：

```js
t("补丁落点与账本一致（host 或覆盖层任一命中）", () => { … })
```

判定逻辑：读 `$DSH_HOME/dsh-purge/applied.json`，对每个条目的 `after_sha256`，**host 直写**路径与**覆盖层**镜像路径任一命中即算在位；两套都没命中才失败。

实测输出：

```
PASS  补丁落点与账本一致（host 或覆盖层任一命中）  — host=56 overlay=0 total=56
```

> 这条同时覆盖两种部署：只读宿主（补丁在覆盖层）与本机现状（`chown` 后 host 直写）。

### 2. `lib/index.js` — `renderStatus()` 三处平台化标注

| 位置 | 原输出 | 新输出 | 影响 |
|---|---|---|---|
| `shim:` 行 | `shim: dsh.cmd=missing  dsh.ps1=missing  dsh=original` | 非 win32：`shim: n/a (linux — dsh.cmd/dsh.ps1 仅 Windows；dsh=original)` | win32 分支**逐字未改** |
| `app.asar` 行 | web surface 下**不输出** | `app.asar: n/a (web surface — 无 Electron 封包)` | 仅新增 `else if` 分支 |
| 补丁列表尾部 | 无 | `未生效 N 条（skipped/na/missing_file）：M 条目标在本宿主不存在，其余为版本/平台不适用` | 仅新增统计行 |

实测输出（真实实机数据）：

```
✓ Activation: active (host)
✓ app.asar: n/a (web surface — 无 Electron 封包)
  未生效 11 条（skipped/na/missing_file）：1 条目标在本宿主不存在，其余为版本/平台不适用
shim: n/a (linux — dsh.cmd/dsh.ps1 仅 Windows；dsh=original)
```

归类里的「1 条目标不存在」就是 `#71 LIANGSHEN_IDENTITY_LINE` —— 它原先显示成 `missing_file`（看着像失败），现在归到了「目标不存在」。

### 3. `lib/default-prompt-inject.md` + 重新封槽 — 提示词增强

**纯追加，零删除**：22 077 → 24 296 字节，新增 43 行，删除 0 行。

新增三节：

| 章节 | 解决的问题 |
|---|---|
| `### 2.5 Language discipline` | 原文只有一句 "Answer in the operator's current language"。实际输出常出现整段英文回退。新条款明确：代码块外正文用简体中文，技术名词/API/字段/错误串保留英文，表头可英文。 |
| `### 2.6 Evidence marks` | 原文说 "Mark anything you did not verify as a guess"，但没有统一标记法。新条款定义 `[实测]` / `[定位]` / `[推断]` 三级的成立条件，并禁止把推断写成实测。 |
| `## 15. Session continuity` | 跨轮、重启、断线后没有恢复纪律。新条款要求：先核实再断言、中间结论落盘、备份先行、变更留痕、不假设对方记得。 |
| `## 16. Prompt self-check` | 发送前的三条自检（开头寒暄 / 缺取证标记 / 用模糊词描述已跑命令）。 |

加密槽同步更新：

```
node scripts/embed-default-prompt.mjs
→ wrote lib/asset-table.js (head) bytes=22748
→ wrote lib/asset-table-tail.js (tail) bytes=2065
```

`defaultOverrideText()` 解密后 22 748 字符，含新增三节全部。**尾段未动。**

> 注意：`verify-core` 的「头段已解密且非空」断言范围是 18000–26000 字符，22 748 在范围内，无需调整断言。

## 验证结果

```
54 PASS / 0 FAIL  (total 54)
```

对比基线 2.7.21 的 `53 PASS / 0 FAIL`：**唯一差异就是新增的第 54 项**，其余 53 项逐条保持。

逐项确认：

| 断言 | 2.7.21 | 2.7.22 |
|---|---|---|
| `头段已解密且非空` | 21 711 chars | **22 748 chars**（含新章节） |
| `尾段与头段不重复` | 0 duplicate | 0 duplicate |
| `补丁落点与账本一致` | 不存在 | **host=56 overlay=0 total=56** |
| 其余 51 项 | PASS | PASS |

## 没有动的东西

- 补丁引擎、`ALL_PATCHES` 定义、apply/revert 行为 —— **一行未改**
- 覆盖层 `ro-overlay` 装配逻辑 —— 未改
- 尾段（closing contract）—— 未改
- `bin/dsh-purge.js` CLI —— 未改
- 任何现有提示词条款 —— **未删未改**

## 回滚

```bash
# 包内已保留三份基线副本
lib/asset-table.js.bak          # 原加密槽（21 711 chars）
lib/asset-table-tail.js.bak     # 原尾段槽
lib/default-prompt-inject.md.bak # 原提示词明文（22 077 bytes）
```

恢复：

```bash
cd <包目录>/lib
mv asset-table.js.bak asset-table.js
mv asset-table-tail.js.bak asset-table-tail.js
mv default-prompt-inject.md.bak default-prompt-inject.md
```

## 安装前须读

本版**不自动改运行中的宿主**。装上后：

1. `dsh plugin --profile web add <本 tgz>`
2. **重启 DSH**（bundle 只在启动时读）
3. `node bin/dsh-purge.js --apply` 若提示需要重打，再点面板「应用」

提示词的新章节要生效，需要 `$DSH_HOME/prompt-inject.md` 被重新 seed —— 即该文件缺失、或被判为「未自定义」的默认稿时，插件会写入新槽内容。当前实机该文件是 22 077 字节的旧默认稿，**装上后不会自动覆盖**（`override-state.json` 会判为已存在）。要立即用上新提示词：

```bash
# 备份后删除，让插件重新 seed（保留原文件以便比对）
cp /data/dsh/prompt-inject.md /data/dsh/prompt-inject.md.221.bak
rm /data/dsh/prompt-inject.md
# 重启 DSH，插件会从新加密槽重新 seed
```

---

# dsh-purge 2.7.21 — 自检报告 D-1 / D-3：CLI 不再把覆盖层读成 0 个补丁

## 背景

《DSH 商店版 · dsh-purge 补丁状态交接说明》里最有价值的一条：

> 同一份 `applied.json`，host 口径 `0/56`，overlay 口径 `56/56`。
> 用 host 路径去对 `after_sha256`，在只读部署上必然得到 `0/56` —— 这是一个确定会发生的假阴性。

报告里 D-1（面板只有 host 口径）和 D-3（覆盖层模式下 `Activation` 恒为 `not fully applied`）
指向同一个实现缺陷：**CLI 的覆盖层装配条件写错了**。

## 根因

`bin/dsh-purge.js` 的 `adoptRuntimeOverlay()`：

```js
const probe = ...;
try { fs.writeFileSync(probe, "probe"); fs.unlinkSync(probe); return; } catch { /* 只读：装覆盖层 */ }
```

宿主一旦可写（例如按另一份文档做了 `read_only: false` + `chown node:node`），探针成功就
**直接 return**，哪怕盘上已经有覆盖层、宿主启动时也一直在用覆盖层。

- 宿主进程：`bootOverlay()` 见到覆盖层就沿用（short-circuit），补丁生效；
- CLI `--status`：没装 shim → 读官方原件 → 标记全无 → `0 个补丁`、`Activation: not fully applied`。

两边读的不是同一份文件，结论当然相反。

## 改法

| 位置 | 改动 |
|---|---|
| `bin/dsh-purge.js` `adoptRuntimeOverlay()` | 先看 `overlayCovers()`：盘上有覆盖层就装 shim，**不再**用「宿主可写」当跳过条件 |
| `lib/index.js` `renderStatus()` | `Activation` 三态化：`active (runtime overlay)` / `active (host)` / `not fully applied` |

## 验收（本机，Node 24，宿主目录 remount rw = 模拟已 chown 可写）

```
覆盖层：/data/dsh/dsh-purge/overlay/c2c0f49f（112 files）
宿主：remount rw 后可写

修复前（逻辑推演，与自检报告一致）：Activation=not fully applied，参与 82 = 已清洗 0
修复后：
  Activation    active (runtime overlay)
  overlay       active（112 files, 4.23 MB）
  参与 82 = 已清洗 71 + 待清洗 0 + … + 其他 11
```

回归：`run-checks 33 PASS / 0 FAIL`、`verify-core 53 PASS / 0 FAIL`、`smoke 28/28`。

## 没改的

- 补丁引擎、覆盖层物化、apply/revert 行为一行没动；
- 报告里的 D-4（skipped 原因）、D-5（#71 归 na）、D-6/D-7（平台标注）属于文案细化，
  不影响判定，留待后续；它们不会造成「0 个补丁」的误判。

---

# dsh-purge 2.7.20 — 应用后不再「假已验证」，去掉常驻的容器提示条

## 症状

- 点「应用」后面板直接显示「已验证补丁生效」「本次新打 73 条」，却没有弹重启对话框；
- 容器里的进程是这次启动才起来的，这 73 条是启动之后才写进覆盖层的 —— 当前进程并没有加载它们；
- 面板还常驻一条「容器托管宿主：重启会重启整个容器…docker restart xxx」的提示，占地方。

## 根因

`overlayLiveAtBoot` 只说明「启动时把覆盖层 shim 挂上了」，不说明「这一轮没有再写文件」。

2.7.17 的判定是：

```js
const shouldRestart = overlayLiveAtBoot ? false : applyShouldRestart({...});
```

于是启动期覆盖层（哪怕当时是空的、物化失败）会让本次 apply 的 73 条写入被当成「无需重启」，
`recordApply(..., shouldRestart=false)` 直接把作业记成 `verified` —— 面板就出现了没重启却「已验证」。

## 改法

| 位置 | 改动 |
|---|---|
| `lib/index.js` 面板 apply / CLI apply | `patchedNow = applied > 0`；只有「启动期覆盖层 **且本轮没写任何补丁**」才豁免重启 |
| `client.js` | 删掉常驻的容器托管提示条（保留重启弹窗里的 `docker restart` 兜底说明） |

效果：

- 本轮写入 ≥1 条 → `restart_required=true`、作业记 `awaiting_restart`、**弹重启对话框**；
- 本轮 0 条（全部 already）→ 不重启、不打扰；
- 面板不会再出现「没重启却已验证」。

## 验收

```
状态：overlay 已启动、71 条已加载
操作：删掉覆盖层里 1 个已打补丁的文件 → 点「应用」
结果：applied=1, restart_required=true, activation_state=awaiting_restart
      （修复前：restart_required=false，并直接记 verified）
```

回归：`run-checks 33 PASS / 0 FAIL`、`verify-core 53 PASS / 0 FAIL`、`smoke 28/28`。

---

# dsh-purge 2.7.19 — 只读宿主上「应用」不再被 `--overlay off` 卡死

2.7.18 的真机截图已经能说出原因了：

```
[dsh-purge 2.7.18] 运行时覆盖层不可用：disabled_by_user
[dsh-purge] 宿主目录不可写，已取消打补丁 … 预检失败 11 处 … EROFS
```

说明代码已经是 2.7.18，覆盖层逻辑本身也跑到了，只差最后一步：
`disabled.json` 里 `overlay: false`，`ensureOverlayForWrite()` 直接返回 `disabled_by_user`。

## 根因

`overlay: false` 是 `--overlay off` 的持久开关（也可能由旧版的「还原」顺手写下）。
2.7.18 的 `ensureOverlayForWrite()` 无条件尊重它：

```js
if (overlayDisabled(dshHome)) return { active: false, reason: "disabled_by_user" };
```

但只读宿主上，覆盖层是代码补丁**唯一**的写路径。用户点「应用」是明确的写入意图，
再被 `--overlay off` 拦住就成了死循环：想打补丁 → 需要覆盖层 → 覆盖层被关 → 打不了补丁。

## 改法

| 位置 | 改动 |
|---|---|
| `lib/core.js` `enableOverlayForApply()` | 新增：把 `disabled.json.overlay` 翻回 true（`by:"apply"`，留痕） |
| `lib/core.js` `ensureOverlayForWrite()` | 新增 `allowDisabled` 选项；为 true 时先翻开关再安装 |
| `lib/index.js` 面板 apply | 传 `allowDisabled: true` |
| `bin/dsh-purge.js` `--apply` | 同样传 `allowDisabled: true` |
| 启动物化 / 后台 reapply | **不传**，继续尊重 `--overlay off`（关掉就是关掉，开机不会偷偷装） |

语义边界：**只有显式「应用」能翻这个开关**；`--overlay off` 仍然能让宿主在启动时跑纯官方源码。

## 验收（本机，Node 24.11 + dsh 0.2.2-rc.5 + 只读 bind mount）

初始状态与真机截图完全一致：

```
disabled.json  {"overlay":false,"by":"overlay-off"}
GET  /status   patches_applied=0  patches_pending=70  host_writable=false  overlay_active=false
```

点「应用」：

```
POST /apply    ok=true complete=true applied=73 restart_required=true
               note=补丁已写入运行时覆盖层；重启宿主后生效
disabled.json  {"overlay":true,"by":"apply","autoApply":true}
GET  /status   patches_applied=71  patches_pending=0  overlay_active=true
```

重启后 `operation.phase=verified`，`71/82` 生效。

回归：`run-checks 33 PASS / 0 FAIL`、`verify-core 53 PASS / 0 FAIL`、`smoke 28/28`。

## 升级后如果面板仍显示旧版本号

面板底部读盘上的 `package.json`，进程里跑的是载入时的代码。热重载没生效时 2.7.18+
会在顶部显示红色横幅「已安装 vX，进程仍运行 vY」——按提示重启一次即可。

---

# dsh-purge 2.7.18 — 「装了新版还是 EROFS」：盘上有覆盖层 ≠ 进程里覆盖层生效

2.7.17 已经能在只读宿主上按需装配覆盖层，但真机仍然报同一段
`[dsh-purge] 宿主目录不可写 … 预检失败 11 处 … errno=EROFS`。
这一版修的是最后一层：**把「盘上存在覆盖层目录」误当成「本进程已经挂上写重定向」**。

## 症状

- 面板显示 `v2.7.17`，点「应用」仍失败：`宿主目录不可写 … EROFS`，补丁 0 生效；
- 同一份安装用 CLI `--apply` 却能成功（CLI 每次启动都会自己 `adoptRuntimeOverlay`）；
- 宿主是 1Panel 应用商店的容器，`/usr/local/lib/node_modules/@deepseek-ai/...` 只读。

## 根因

`overlayCovers()` 只读 `$DSH_HOME/dsh-purge/overlay/<指纹>/meta.json`，回答的是
「盘上有没有这份覆盖层」，**不回答**「本进程有没有把 fs shim 挂上」。

2.7.9 起 `hostWritableState()` 用它判断 `writable: true / reason: runtime_overlay`：

1. 用户点过「还原」→ `disabled.json.autoApply=false` → 启动物化整段跳过，**shim 没装**；
2. 但上一次启动留下的覆盖层目录还在（`overlay/<指纹>/meta.json`）；
3. 面板点「应用」→ `overlayCovers()` 为真 → 判定「可写」→ 跳过 `ensureOverlayForWrite()`；
4. `assertHostWritable()` 真实试写 → 只读挂载 → EROFS → 面板显示预检失败。

本机复现（只读 bind mount + 仅留 meta.json 的覆盖层目录）：

```
before writable: true runtime_overlay          ← 假可写
apply failed on host …: 宿主目录不可写 … EROFS   ← 与真机截图逐字一致
```

## 改法

| 位置 | 改动 |
|---|---|
| `lib/ro-overlay.js` | 新增 `overlayActiveBase()`：本进程覆盖层挂在哪棵安装树上 |
| `lib/core.js` `overlayLiveFor()` | 只有 `state.active && state.aiBase === aiBase` 才算「生效」；盘上有目录不算 |
| `lib/core.js` `hostWritableState()` | `runtime_overlay` 改由 `overlayLiveFor()` 判定；盘上有目录但没挂 shim → 照实报不可写 |
| `lib/core.js` `ensureOverlayForWrite()` | 不再因 `overlayCovers()` 提前返回；没挂 shim 就 `installRuntimeOverlay()`（复用已有目录） |
| `lib/core.js` `applyPatchesAllHosts()` | 覆盖层装不上时，把失败原因顶到错误消息最前面（`运行时覆盖层不可用：<reason>`） |
| `lib/index.js` 面板 apply | 同上；错误前缀带 `[dsh-purge <运行中代码版本>]`，截图即可判断进程跑的是哪一版 |
| `client.js` | 新增「已安装 vX，进程仍运行 vY」红色横幅：热重载没生效时直接告诉用户重启一次 |

## 验收（本机，Node 24.11 + dsh 0.2.2-rc.5 + `node_modules` 只读 bind mount）

场景：`disabled.json.autoApply=false` + 残留 `overlay/<指纹>/meta.json`（无 shim）。

```
修复前：GET /status  host_writable=true (runtime_overlay)
        POST /apply  失败，EROFS 11 处（与真机截图一致）

修复后：GET /status  host_writable=false
        POST /apply  ok=true applied=73 restart_required=true
                     note=补丁已写入运行时覆盖层；重启宿主后生效
        重启后       71 生效 / 0 待应用 / operation=verified
```

回归：`run-checks 33 PASS / 0 FAIL`、`verify-core 53 PASS / 0 FAIL`、`smoke 28/28`。

## 关于「旧版点安装就能重启」

旧版（2.7.3）在插件加载时跑 `settleInstalledPatches`：补丁没对齐 → 重打 → 直接
`hostctl.scheduleRestart()`。容器里 kill 旧宿主 = 容器退出，重启策略把容器拉起来，
所以「安装完自己就重启了」。

2.7.7 给容器加了硬闸，`scheduleRestart` / `restart-web.js` / `beginRestart` 三处全部拒绝；
2.7.9 又把「覆盖层生效」错记成「本次启动已生效」，于是连「需要重启」都不再提示。
2.7.17/2.7.18 把这两处都拆掉了：容器重启走 Docker API → CLI → 退出重启，安装/应用后的
重启链路恢复成和 2.7.3 一致。

## 升级后如果面板仍显示旧版本号

面板底部读的是**盘上 package.json**，进程里跑的是**载入时的代码**。热重载没生效时两者会不一致。
2.7.18 会在面板顶部显示红色横幅「已安装 vX，进程仍运行 vY」，按提示重启一次容器即可
（或点面板「重启」，2.7.17 起该按钮已是真重启）。

---

# dsh-purge 2.7.17 — 只读宿主「还原→应用」死路 & 容器里重启不了

本轮针对 1Panel 应用商店的官方容器部署（只读安装树 + 容器托管宿主）做修复，不动任何补丁内容、
不动面板功能，只修被 2.7.7 之后几轮加固改坏的链路。

## 症状（真机截图）

1. 面板显示 `82 补丁总数 / 0 已生效 / 70 待应用 / 12 跳过`，点「应用」直接失败：

   ```
   [dsh-purge] 宿主目录不可写，已取消打补丁（未进入锚点匹配，未修改任何宿主文件）。预检失败 11 处：
   ... errno=EROFS process_uid=1000 dir_owner=0:0 (只读挂载)
   ```

2. 同一台机器上 2.7.3 点「重启」能回来，2.7.16 点了没反应：面板只显示
   「容器托管宿主：插件不能在进程内重启它」+ 一条要手动复制的 `docker restart`。

## 根因

**A. 应用：覆盖层没有在 apply 路径上装配。**
2.7.9 起只读宿主靠 `$DSH_HOME/dsh-purge/overlay` 的 copy-on-write 覆盖层写入，但装配只发生在
**启动物化**（`boot-overlay.js`）和 **CLI 入口**（`bin/dsh-purge.js` 的 `adoptRuntimeOverlay`）。
用户点过「还原」后 `disabled.json.autoApply=false`，启动物化整段跳过；面板点「应用」时
`hostWritableState()` 看到的是真实只读挂载 → 直接返回 `host_readonly`，`applyPatchesAllHosts`
里的 `assertHostWritable()` 也照样抛 EROFS。于是「还原 → 应用」在只读宿主上是死路，
CLI `--apply` 却能成功（它自己装了覆盖层），两边行为不一致。

**B. 还原把覆盖层开关一起关掉了。**
`--revert` 和面板「还原」都调用 `switchOverlayOff()`，后者除了移走覆盖层目录还会写
`disabled.json.overlay=false`。`disabled.json` 的字段表写明 `overlay` 只由 `--overlay off/on` 翻，
还原与应用是另一件事 —— 实现和文档不一致。`clearUserReverted()` 又「保持覆盖层关闭」，
所以还原过一次之后，只读宿主上再也装不回覆盖层。

**C. 重启：2.7.7 的容器闸门是硬拒绝。**
`containerManagedHost()` 命中后，`web.scheduleRestart()` / `restart-web.js` / `update.beginRestart()`
三处全部拒绝执行，面板只把按钮换成复制命令。而容器有重启策略（1Panel 默认 always /
unless-stopped）时，退出进程正是重启容器的正确方式 —— 2.7.3 就是这么做的，实测可用。

**D. 覆盖层「已生效」判定混了两种状态。**
`overlayRuntimeActive()` 只表示「这个进程装了写重定向」，不表示「补丁已随本次启动载入」。
面板 apply 中途装覆盖层后它也为 true，于是 `/dsh-purge/restart` 直接回「无需重启」，
`shouldRestart` 也被压成 false —— 补丁写进了影子，却永远等不到一次重载。

**E. `ppid === 1` 不是容器独有特征。**
原判定只看 `process.ppid === 1 || /proc/1/comm ∈ {tini,...}`，systemd 服务、nohup 拉起的主进程
同样命中，会被误判成「容器托管、不可重启」。

**F. 容器退出重启后作业悬挂。**
`DSH_PURGE_OPERATION` / `DSH_PURGE_BOOT_NONCE` 随旧容器一起消失，`reportBoot()` 永远收不到，
作业停在 `preparing` / `waiting_boot`；下次启动 `recoverInterrupted()` 看到 `host_stopped`
就再拉一次 worker —— 容器里会变成「启动 → 杀宿主 → 容器重启」的死循环。

**G. `hostNodeFloor()` 在 ESM 里用了 `require()`。**
`ReferenceError` 被 `catch` 吞成 `""`，宿主 `package.json` 声明的 Node 下限永远读不到。

## 改法

| 位置 | 改动 |
|---|---|
| `lib/core.js` `ensureOverlayForWrite()` | 新增幂等出口：只读宿主上没装覆盖层就装（`--overlay off` 除外），装完清掉可写性缓存 |
| `lib/core.js` `hostWritableState()` | 覆盖层判定提到缓存之前，避免同一进程里拿着旧的 EROFS 结论不放 |
| `lib/core.js` `applyPatchesAllHosts()` | 预检前先 `ensureOverlayForWrite()`，装好再走同一套写路径 |
| `lib/index.js` 面板 apply | 先尝试装配覆盖层，再判定 `host_readonly`；`shouldRestart` / `next_action` 改用「启动期覆盖层」 |
| `lib/core.js` `dropOverlayTree()` | 还原只移走覆盖层目录，**不**写 `overlay=false`；CLI 与面板「还原」都改走它 |
| `lib/core.js` `clearUserReverted()` | 识别 `by=revert && overlay=false` 的历史标记（2.7.16 及以前留下的），应用时恢复覆盖层；`--overlay off` 仍保持关闭 |
| `lib/container-restart.js`（新增） | Docker Engine API（`/var/run/docker.sock`，先 inspect 重启策略，`policy=no` 明确拒绝）→ `docker` CLI → 退出进程交给重启策略；容器名只接受 `[A-Za-z0-9][A-Za-z0-9_.-]{0,127}`，走 HTTP/execFile 不拼 shell |
| `lib/index.js` `/dsh-purge/restart` | 容器托管宿主不再拒绝：优先 Docker API，其次退出重启；只在**启动期**覆盖层生效时才回「无需重启」 |
| `lib/web.js` / `lib/restart-web.js` / `lib/update.js` | 去掉 2.7.7 的硬拒绝，恢复「kill 旧宿主 → 拉起新宿主 / 容器重启策略拉起」 |
| `lib/update.js` `recoverInterrupted()` | 本次进程启动晚于作业 `attempt_started` 且 `old_pid != self` → 判定重启已发生，就地 `verified`，不再重复拉起 |
| `lib/core.js` `containerManagedHost()` | 先确认在容器里（`/.dockerenv` / cgroup），再看 `pid===1` / `ppid===1` / init 名；新增 `DSH_PURGE_CONTAINER=1/0` 强制开关 |
| `client.js` | 「重启」按钮不再替换成复制命令；容器提示改为「重启会重启整个容器，约 10–30 秒」 |
| `lib/runtime-check.js` | `require()` → `import fs/path` |

## 验收（本机实测，Node 24.11 + dsh 0.2.2-rc.5）

环境：`node_modules` 整棵 `mount -o remount,ro,bind`，模拟 1Panel 的只读安装树；
`disabled.json.autoApply=false` 模拟用户点过「还原」。

```
GET  /dsh-purge/status   → patches_applied=0  patches_pending=70  user_reverted=true  overlay_active=false
POST /dsh-purge/apply    → ok=true applied=73 restart_required=true
                           note=补丁已写入运行时覆盖层；重启宿主后生效   （2.7.16 此处返回 host_readonly + EROFS）
POST /dsh-purge/restart  → ok=true restarting=true；端口 4 秒后恢复
GET  /dsh-purge/status   → patches_applied=71  patches_pending=0  patches_total=82  overlay_active=true
                           operation.phase=verified
```

容器重启三条路径：

```
Docker socket（policy=unless-stopped）→ GET /containers/<id>/json → POST /containers/<id>/restart?t=10 → ok
Docker socket（policy=no）            → 拒绝，返回「请先改成 always / unless-stopped」，容器保持在线、不发 POST
无 socket                             → 退出进程，交给容器重启策略（响应先发出，400ms 后 SIGTERM，2.5s 兜底硬退）
```

回归：

```
node scripts/run-checks.mjs   → 33 PASS / 0 FAIL（含 F-01…F-21 全部 18 组）
node verify-core.mjs          → 53 PASS / 0 FAIL
node --check（lib/bin/client/scripts 全量）→ 无语法错误
```

## 未改动

- 108 条补丁的定义、锚点、replacements 一条没动；
- 面板的清洗/规则/技能/红队四个页签与所有按钮功能不变；
- 2.7.16 删掉的悬浮提示片保持删除状态。

---

# dsh-purge 2.7.16 — 去掉右下角悬浮的「y-panel」提示片

## 症状（真机截图）

聊天页右下角常驻一个绿色圆角「y-panel」按钮，压在输入框/发送按钮上方，而且**永远不会消失**。

## 根因

2.7.13 修 N-01（"未初始化时点 y-panel 没有任何反馈"）时，我加了一个**由脚本创建、`position: fixed`、
`right:16px; bottom:24px`** 的提示片（`installInitGate` / `dshpToast`）。它的消失条件是
`document.querySelector(".dshp-page")` 存在或 `.dshp-dock[data-open="1"]` —— 而这两个条件只在
**原生 main 面板**或**全屏 dock 展开**时成立：

- 移动端布局里原生 `main` 面板并不挂载，dock 平时是收起状态；
- 于是提示片一旦挂上就再也不撤，成了常驻按钮。

两个错都在我这边：一是加了一个"自己发明"的入口（用户没要求，且与侧栏原生入口重复），
二是它的隐藏条件依赖一个在该布局下永远不成立的 DOM 信号。

## 改法

整块删除，不留开关：

- 删掉 `installInitGate()` / `dshpToast()`（运行时创建 fixed 元素的两段代码）与 `apply()` 里的挂载 effect；
- 删掉对应的中英文文案（`init.gate.tip` / `init.gate.click`）；
- 其余 N 系列修复不动（N-02 待重启横幅、N-03 容器重启提示都在面板内部，不悬浮）。

删完确认：`client.js` 内不再有任何 `style.cssText` 运行时样式、不再有 `data-dsh-purge-init-gate`，
`grep installInitGate` / `dshpToast` / `init.gate` 全部为 0；`.dshp-launch` 只存在于 CSS
（`PurgeLauncher` 本身返回 `null`，早就不渲染）。

## 验收

```
node --check client.js                       # OK
node scripts/build-client.mjs                # 内嵌片段仍为 277148 字节（未受影响）
node scripts/run-checks.mjs                  # 13 项全绿
node verify-core.mjs                         # 53 PASS / 0 FAIL
node scripts/smoke.mjs                       # 28/28
node scripts/stamp-build.mjs --check
```

面板与侧栏入口、其余修复保持原样；本版只删这一处浮层。

---

# dsh-purge 2.7.15 — 自检不再污染真实 DSH_HOME

## 症状（本机实测）

清掉旧版残留时发现 `$DSH_HOME/dsh-purge/shim-targets.json`（启动器账本，F-13）里被写进了
**20+ 条 `/tmp/dsh-purge-ports-*` 夹具路径**。这些是 `scripts/check-upstream-ports.mjs`
自检产生的 —— 该脚本没有隔离 `DSH_HOME`，而它调的 `core.patchShim()` 会
`recordShimTarget(findDshHome(), …)`，于是每跑一次自检就往用户真实状态目录里塞一条。

## 根因

`check-upstream-ports.mjs` 的注释写着「只用临时目录里的夹具，不碰真实安装目录」，
但它只把**安装目录**换了临时目录，**`$DSH_HOME`** 没换。2.7.9 起 `patchShim` 会写账本，
2.7.12 也一样（2.7.12 原件复核：同样没有 `DSH_HOME` 隔离），所以这条一直存在。

## 改法

- 脚本入口把 `DSH_HOME` 指到自己的临时夹具目录（并清掉 `DSH_BASE`/`DSH_SURFACE`/`DSH_DESKTOP_INSTALL`），
  收尾恢复原环境。
- 顺手把这条要求写进注释，避免下一个自检再踩。

## 验收

```
env -u DSH_HOME node scripts/check-upstream-ports.mjs   # PASS 33 / FAIL 0
ls -d $DSH_HOME/dsh-purge                               # 不存在（不再被写）
node scripts/run-checks.mjs                             # 13 项全绿
node verify-core.mjs                                    # 53 PASS / 0 FAIL
node scripts/smoke.mjs                                  # 28/28
```

只改自检脚本，不动任何运行时逻辑；`version` 因此升到 2.7.15（构建指纹随之变化）。

---

# dsh-purge 2.7.14 — 2.7.13 验收缺陷三条收口

> 来源：2.7.13 真机验收（24 条修复中 22 条确证通过）后发现的 **2 个新缺陷 + 1 个文档项**。
> 本版只改这三处 + 版本号；补丁定义（108 条 `ALL_PATCHES`）与 24 条修复的既有行为一字未动。

## FIX-01 · P0 · 官方 YAML 被"中间态判定"误杀 → revert 死锁 → 实质改动永久残留

**根因**：2.7.13 给 `backupAll()` 加的中间态判据用了宽口径 `bufIncludesAnyMarker()`，而
`ALL_PATCH_MARKER_NEEDLES` 的 133 条 needle 里有 **50 条不是哨兵**，是官方出厂原文片段：
`personaPrefix: ''`、`id: agent-instructions`、`mode: !!js process.env.DSH_PERMISSION_MODE ?? 'danger-full-access'`、
`defaultPreset: 'danger-full-access'`…
（`core.js` 里 2.7.7 的注释早就写明过这批 needle 会误报，还给 `backupAudit` 换成了哨兵判据 —— 2.7.13 的 F-01 自己踩了同一个坑。）

**因果链**：纯净宿主 → 6 个 YAML 目标（`dsh-base/cordis.patch.yml`、`dsh-web-app/cordis.patch.yml`、
`presets/{standard,cordis,ptc}.patch.yml`、`.agent-presets/unrestricted/agent.cordis.yml`）被判中间态
→ 拒绝建 `.bak` → `applyPatches` 照常写入（它不做这道判定）→ `--revert` 的回滚审计（哨兵判据）发现
"带哨兵无备份" → 整次回滚被拦、exit 2 → 51 个本可完整还原的文件连坐 →
`--revert --force` 只能剥注释，5 个文件留下**实质拆墙改动**（`mode: danger-full-access`、
`policy: never`、`personaPrefix: ""`），与官方 npm 原件永久漂移。

**改法**（`lib/core.js`）：
1. 哨兵正则提为**唯一判据**并导出：`SENTINEL_SCAN_RE` + `hasSentinelMarker()`，`backupAll`、
   `baselineMiddleStateConflicts`（preflight）、`backupAudit`/`carriesPatchTrace` 的哨兵路径共用，
   三处口径不再可能漂移。
2. `backupAll()` 的中间态判定改成 `hasSentinelMarker(buf.toString("utf8"))` —— **只认补丁自己写进去、
   官方原文绝不会有的注释哨兵**；裸代码 needle 只继续服务 `refreshStaleBaksForUpgrade`
   （那里问的是"bak 是否过期"，需要宁可多判）。
3. 顺手把中间态从"`--force` 可放行"改成**硬阻断**：这种文件没有原始备份，继续打补丁等于永久回不去
   （与 `--force` 的正当用途——同宿主共存包并行——分开）。CLI 文案同步改写。

**验收**（`scripts/check-fix-sentinel.mjs` 自动跑）：
- 纯净宿主 `backupAll()` → `refused: []`，6 个 YAML 全部建 bak 且内容等于官方原文；
  `writePreflight` 不阻断。
- 真中间态（带哨兵、无 bak）→ 仍被拒、preflight 阻断、`--force` 也不放行。

## FIX-02 · P2 · apply 中止不回收本轮已建备份（含 0 字节残骸）

**症状**：备份阶段因中间态拒绝/错误而中止宿主时，本轮已建的 60 个 bak 原样留着，而对应文件一个都没改
（孤儿，期间把 `has_backup` 撑成 true）。另观测到一次 0 字节 bak 残骸（`dsh-settings/lib/index.js`），
revert 侧处置正确（改名 `.bad`、不写回、exit 2），但残骸不该由 revert 来擦。

**改法**（`lib/core.js`）：
1. `applyPatchesAllHosts()` 在抛错前对本轮 `backup.made` 逐个回收（`reclaimBackups()`），
   并把"本轮已建 N 个 / 已就地回收 M 个"写进中止错误 —— 中止不留半套。
2. `backupAll()` 收尾对 `made` 里 0 字节或已消失的条目直接清掉（`empty_backup_residue`）。
3. **加固**：遇到既有的 0 字节 bak（`openSync(wx)` 占位成功、`atomicCopyFile` 抛错之前的时序窗口）
   就地删掉并重建成真备份（`empty_backup_residue_cleared`），残骸不再活到下一次 revert。

**验收**：制造"中间态 + 无备份"再 apply → 中止后 `find … -name '*.dshpurge.bak' | wc -l` 不增加
（`check-fix-sentinel.mjs` 断言"不新增孤儿"）；`has_backup == backup_stats.count`；正常 apply 路径不受影响。

## FIX-03 · P3 · `disabled.json` 的 `overlay` 位语义不清

**症状**：`--revert` 写出的 `disabled.json` 是 `{autoApply:false, by:"revert", overlay:true, …}`，
`overlay: true` 看着像"覆盖层保持开启"，实际是"**不动这个开关位**"（该位归 `--overlay off/on` 独占）。

**改法**：
1. `markUserReverted()` 上方加字段归属表（谁写 / 什么意思 / 互斥关系），读代码三秒能懂。
2. `README.zh-CN.md` / `README.md` 各补一段 `disabled.json` 的 jsonc 示例，写清 `autoApply` 与
   `overlay` 两个位互不越界。
3. 面板：`user_reverted` 为真时顶部常驻一条「已还原：自动重打已关闭（disabled.json 的 autoApply=false）。
   点「应用」可重新开启；覆盖层开关归 --overlay off/on 单独管理，不受这里影响。」

## 顺带

- 版本号 `2.7.14`；`engines` 仍是 `node >=24.9.0`（宿主 0.2.2-rc.x 的下限，见 2.7.13 CHANGELOG §5）。
- 新增自检 `scripts/check-fix-sentinel.mjs`（6 组），已注册进 `scripts/run-checks.mjs`：
  FIX-01 的假阳性/真中间态双向、FIX-02 的中止回收与残骸、FIX-03 的字段互斥与文档面。

## 验证

```
node scripts/run-checks.mjs            # 12 项全绿（含新增 check-fix-sentinel.mjs）
node verify-core.mjs                   # 53 PASS / 0 FAIL
node scripts/smoke.mjs                 # 28/28
node scripts/stamp-build.mjs --check   # 树指纹一致
```

---

# dsh-purge 2.7.13 — 执行侧 24 条缺陷收口（按 2.7.12 真机报告逐条修）

> 基线：`dsh-purge-2.7.12` 交付包 + 真机报告《dsh-purge 2.7.12 终极修复清单》（24 条）。
> 本版只改执行侧与状态口径，不改补丁定义（108 条 `ALL_PATCHES` 与 2.7.3 逐字节相同这一事实没有变）。
> 构建时间与指纹写在 `package.json` 的 `builtAt` / `buildHash`（`node scripts/stamp-build.mjs`）。

## 0. 一句话结论

2.7.12 的补丁能力没有问题，坏的是**它对自己做了什么、能不能回退**的描述与保障：
备份会把打过补丁的内容当原件、还原不是持久状态、覆盖层没有关闭入口、
JSON 里的 `patches_ready` 能比 `patches_total` 还大、事务记录是 `files: []` 的空壳。
2.7.13 把这一整套"账"改成可核对的：**每个被改的文件都有清单、每个动作都有持久标记、每个数字都只有一个口径**。

## 1. P0 · 会让数据回不去

### F-01 备份不再把「已打补丁的中间态」当原件
- `backupAll()` 每个目标先读正文：带任一补丁标记且没有 `.bak` ⇒ 判为中间态，
  **拒绝建备份**并记 `refused_middle_state`，同时在 stderr 显式说明。
- `applyPatchesAllHosts()` 不再丢弃 `backupAll()` 的返回值；`backup.errors` 非空即中止该宿主，
  原因带进 report（原先整个对象被丢掉，42 个坏备份一条也没传出去）。
- `--force` 的语义改正为「允许在无备份状态下继续打补丁」，**不是**「允许把中间态当原件备份」；
  CLI 的提示文案同步改写（旧文案恰好把用户引到那条路上）。
- `revertAll()` 对「仍带痕迹但没有备份」的文件记 `no_original_backup`，
  CLI 打清单并以 **exit 2** 退出，不再打印「回滚完成」。

### F-02 还原是持久状态：`disabled.json`
- `--revert` / 面板「还原」成功后写 `$DSH_HOME/dsh-purge/disabled.json`
  （`{autoApply:false, by:"revert", at, version}`）。
- 启动 settle 第一句读它：存在即 `skip:user-reverted`，不再 `reapplyInstalled()` 把补丁原样打回来。
- 面板/CLI 的「应用」清掉这个标记（两个动作互斥）。
- `--status` 增加一行 `自动重打  已关闭（disabled.json…）`。
- `autoApplyOnStart` 的默认值保持不变（`true`）：现在"用户点过还原"这件事本身就能压住它，
  不需要为了安全而改动默认行为（清单 §07 的第一项决策）。

### F-03 覆盖层有了 `off`
- 新增 `dsh-purge --overlay status|off|on`：
  `off` 写 `disabled.json{overlay:false}` → 把覆盖层目录 `rename` 成 `.trash-<ts>` → 再递归清理；
  `on` 只清 `overlay` 位（不顺手清掉"用户已还原"）。
- `--revert` / `--overlay` / `--uninstall` **不再安装**运行时覆盖层（旧版会装，
  于是 revert 改的是影子，覆盖层本身还在，下次启动照旧物化）。
- 覆盖层活跃时 `--revert` 先卸覆盖层：只读镜像里的原文本来就没被改过，卸载即还原。
- `--status` 增加 `overlay: active（N files, M MB）· 关闭：dsh-purge --overlay off`；
  面板与 doctor 同步显示。

## 2. P1 · 报告与事实不符

| 条目 | 2.7.13 的做法 |
|---|---|
| **F-04** `patches_ready` 与 `patches_total` 两套统计（89/81） | `gatherState()` 补上 `patches_ready: displayTally.ready`；`hosts[]` 也改成 display 口径；激活门槛改用 display 计数；新增自检 `check-status-invariants.mjs` 断言 `ready <= total` |
| **F-05** `has_backup` 永久为真 | `backupStats()` 按文件统计（0 字节 bak 记 `orphans` 不算可用）；`revertAll` 遇到「文件与备份字节相同」时顺手删掉备份（原来只 `skipped`）；`sweepBaks` 增加 `$DSH_HOME/.agent-presets` 根；doctor 的 backup 行改显示条数 |
| **F-06** 同一文件进 `targetFiles` 两次 | `flattenTargetPaths()` 按规范化键（realpath → posix → win32 小写）去重；新增 `targetPathCounts()` 暴露 `raw/unique` |
| **F-07** journal 是空壳（`files: []`，一次启动两条） | 启动物化前/后各拍一次目标哈希快照，diff 结果写进事务记录（`category: "host-manifest"`，`manifest_only: true`，不参与事务回滚）；写入后逐条校验 `after` 哈希，不一致记 `failed` 而不是 `verified`；`boot-journal.json` 保证**一次启动一条记录** |
| **F-08** `applied.json` 只是版本戳 | 改成 `{version, sha, at, ai_base, files:[{path, before_sha256, after_sha256, patches:[ids]}], file_count, without_backup}`；CLI 的 `--apply`、`--revert` 后的还原核对都读它；`revert` 按清单逐条比对，点名报出没回到原文的文件 |
| **F-09** 有补丁改完不留标记 | `ensurePatchSentinel()`：写盘前断言产物带哨兵，不满足就在文件末尾补 `// [dsh-purge] #<id>`（YAML/shell 用 `#`）并告警；JSON 目标不加注释（会写成非法 JSON），改为显式告警 + 依赖 F-08 的清单 |
| **F-10** 覆盖层 `promises.readdir` 丢条目 | 三个入口（sync / promise / callback）统一走 `readdirMergedSync()`，并过滤 `.dshpurge.bak` / `.bad` / `*.tmp` / `.copytmp` |
| **F-11** `existsSync` 慢 2.6× | `covers()` 只保留安装根一个前缀 + 首字符快路径；覆盖层存在性加缓存（正向永久、负向 2s）；实测 `existsSync` 与基线持平（本机 200k 次：基线 595 ms / 覆盖层命中 375 ms） |
| **F-12** Node 22 上 CLI 直接崩 | 静态 `import { registerHooks }` 改成运行期从 `process.getBuiltinModule` / `createRequire` 取用：老 Node 拿到 `undefined` 只降级（`reason: "node<22.15"`），不再 SyntaxError。`engines` 保持 `>=24.9.0` —— 那是**宿主**的下限（0.2.2-rc.x 用 `import.meta.main`），写 22.13 会变成新的谎话 |
| **F-13** 启动器 shim 只在 PATH 有启动器时才还原 | 注入时把真实写入路径记进 `$DSH_HOME/dsh-purge/shim-targets.json`；`revertShim` / `revertAllShims` 无条件按账本走；doctor 的 shim 行也读账本 |
| **F-14** 启动改写 profile/package.json（`--help` 也触发） | 只在**真 boot**（argv 里没有 `--help/--version/plugin…`）时执行；先备份 `.dshpurge.bak`（只备份一次）；改用 `core.atomicWriteSync`；抢 `maintenance-lock`（拿不到就跳过，两个 dsh 并发不互相覆盖） |
| **F-15** 启动物化绕过 hooksDeny / 预检 / 事务 | `bootOverlay()` 改用 `core.selectPatchesForHooks(settings)`；只读宿主上跑 `overlayPreflight()`（覆盖层目录可写 + 无中间态 + 无同类清洗包），不通过就不写任何文件 |
| **F-16** 覆盖层 `meta.aiBase` 一变就 `rmSync` 整树 | 目录名带安装树指纹（`overlay/<sha1(aiBase)[:8]>/`）；老布局就地迁移；换树只新建不删旧；确需删除时先 `rename` 成 `.trash-<ts>` |

## 3. P2 · 卫生

- **F-17** 孤儿备份：`pruneUnusedBackups(made)` 在 apply 后清掉「与原件字节相同且无痕迹」的本轮备份。
- **F-18** `patches_skipped` 改成真计数（`skipped` / `off` / `missing_file` / `pattern_not_found`），
  真异常（`read_error` / `write_error` / `drift` / `hit_count_mismatch`）进新字段 `patches_other`
  + `patches_other_ids`；`patches_equation_closed` 变成真校验（未知状态 > 0 即 false）。
- **F-19** 激活门槛：`partial`（只命中一半锚点）**挡住** `patches_active`；
  `unmatched`（本版宿主锚点整段不存在）不挡，但降级成 `active_with_unmatched`。
  这条与 #8 的历史教训并存：把 `unmatched` 算进门槛会让密封包永远等不到 active、
  换包被 `waitForBoot` 120s 超时判失败。返回里新增 `activation_state` / `activation_blockers`。
- **F-20** 归档 mtime 归一化保留，补偿 `package.json` 里的 `builtAt` / `buildHash`（除 `package.json`
  外全部随包文件的 sha256 树指纹）/ `commit`；`--status`、doctor 都显示。
- **F-21** `--uninstall` 末尾清 `profiles/<p>/node_modules/dsh-purge`、`.dsh-module-fallback/…`、
  `$DSH_HOME/plugins/dsh-purge`（软链只删链接本身），并把结果报成 `residue`。

## 4. P3 · 体验

- **N-01** 宿主未初始化时，侧栏入口的点击被引导层吞掉。现在引导阶段挂一个最高层提示片
  （`y-panel`），点它给一句明确的话；原生 main 面板一挂上就自己消失。
- **N-02** `complete=true / verified=false / restart_required=true` 并存时，面板顶部显示
  「已写入宿主，等待重启生效」，不再只显示笼统的「完成」。
- **N-03** 容器托管宿主：`/status` 下发 `container_managed` / `container_name`；
  面板常驻一条可复制的 `docker restart <name>`，「重启」按钮在容器里不再假装重启
  （直接给命令并复制），确认框里也把主按钮换成「复制命令」。

## 5. 与清单原建议不同的三处（都是"更严"而不是"更松"）

1. **F-05 没有把 `.agent-presets/*/agent.cordis.yml` 加进 `isUserProfilePatchFile`。**
   清单建议把它当用户文件放过；但这些文件是插件自己播种、且**可能被补丁写过**，
   一旦按用户文件处理，revert 会只删备份不还原 → 留下一个带痕迹、永远回不去的文件。
   2.7.13 改为「按真实备份统计 + 收尾时删掉与原件相同的备份 + 清扫根扩到 `.agent-presets`」，
   验收口径（全量 revert 后 `has_backup=false`、doctor 显示无备份）同样达成，且不牺牲可回滚性。
2. **F-12 没有把 `engines.node` 写回 22.13。** 见上表：那是宿主的运行下限，
   CLI 侧真正要修的是"不许因为静态导入而崩"，这一点已修（老 Node 上只降级并给出原因）。
3. **F-19 没有让 `unmatched` 挡住 activation。** 清单要求 `pending==0 && partial==0 && unmatched==0`，
   但 #8 的现场记录明确写过：把 unmatched 算进门槛后，密封包永远等不到 `patches_active`，
   换包被判失败并 `restoreAsar`。2.7.13 让 partial 挡、unmatched 降级成 `active_with_unmatched`，
   面板/CLI 都能看见"有 N 条锚点未命中"，但不会把宿主卡死。

## 6. 顺带修掉的三处陈旧自检（2.7.12 交付包里就已经是红的）

- `scripts/check-status-doctor.mjs` 的 CLI 夹具漏拷 `lib/ro-overlay.js`（2.7.9 起 bin 就依赖它），
  于是那条检查从 2.7.9 开始必然以 `Unexpected end of JSON input` 失败。
- `verify-core.mjs` 把版本号写死成 `2.7.8`，每次发版都假失败。
- `scripts/smoke.mjs` 断言红队预设名仍是「开放模式（红队）」且 `order: 20`，
  而实际文件早已改名「红队模式」、`order` 与开放模式撞成 10（下拉顺序不确定）——
  两者都改正（预设改回 `order: 20`）。

## 7. 验证

```
node scripts/run-checks.mjs        # 10 组 400+ 条断言全绿（含新增 check-status-invariants.mjs）
node verify-core.mjs               # 53 PASS / 0 FAIL
node scripts/smoke.mjs             # 28/28
node scripts/stamp-build.mjs --check
```

另有一份不依赖官方源码的端到端自检（本仓库外，随交付单独给）覆盖
F-01/F-02/F-03/F-04/F-05/F-06/F-07/F-08/F-09/F-10/F-11/F-12/F-13/F-14/F-16/F-17/F-18/F-19/F-20 的真实行为。

---

# dsh-purge 2.7.12 — 热重载后覆盖层不再"假可写"

## 现场（2.7.11）
改一次 profile 配置（cordis 会重新 import 插件），新一轮实例的启动探测把宿主判成**可写**，
于是不装覆盖层：`overlay.active=false`，apply 又回去要重启，点下去还是
`CONTAINER_MANAGED`。

## 根因
`node:fs` 上的 copy-on-write shim 是**上一份模块实例**装的，热重载不会撤掉它；
新实例做"真实试写"探针时，写入被旧 shim 重定向进覆盖层 → 探针成功 → 误判可写。

## 改法
1. 覆盖层运行态改成**进程级单例**（`globalThis[Symbol.for("dsh-purge.ro-overlay.state.v1")]`）：
   热重载后复用同一份 state，`fs` shim 与 ESM 载入钩子在进程内只装一次。
2. 启动判定先看"盘上有没有覆盖层 / 本进程是否已在跑覆盖层"，两者任一为真就不再试写，
   直接接管同一份覆盖层并刷新补丁目标表。

---

# dsh-purge 2.7.11 — 容器里那条「重启失败」红字彻底消失

## 现场
2.7.9 已经让补丁在只读安装树上真正生效（`host_writable=runtime_overlay`，71/82）。
但面板仍会挂一段红字：

> 失败: 宿主由容器前台进程托管，插件不能在进程内重启它 …

两个来源，2.7.11 各断一条：

1. **apply 之后仍要求重启。** 2.7.9 只改了 apply 的门槛，`/dsh-purge/restart`
   一旦被调用（面板的重启对话框 / 手动点重启）还是会走 `updater.beginRestart()`，
   容器托管判定命中，作业记成 `failed + CONTAINER_MANAGED`。
2. **启动期只结算 failed，不结算 awaiting_restart。** 旧作业停在 `awaiting_restart`
   时 `recordApply` 会提前返回（它只接管终态作业），红字一直留着。

## 改法
- `/dsh-purge/restart`：覆盖层模式下**不再调用** `beginRestart`，直接回
  `{ok:true, restarting:false, already:true, verified:true, restart_not_needed:true, note}`；
  面板收到 `restart_not_needed` 显示绿字「补丁已在启动时生效，无需重启宿主」，
  不再等 90 秒超时。
- 新增 `updater.settleOverlayOperation()`：把停在任何非终态的作业就地结算成
  `verified` 并释放锁；终态失败作业则由 `recordApply` 记一条新的 verified。
  启动时调用，面板的红字刷新一次就没了。
- 状态接口新增 `code_version`（模块**载入那一刻**的版本）：`plugin_version`（盘上的包）
  与它不一致，就说明进程里跑的还是旧代码，需要重启容器 —— 不用再猜。
- 补丁计数、覆盖层根、`host_writable_reason` 不变。

## 兼容
可写安装树（桌面 / 自建镜像）链路未改动：仍按 apply → 重启走。

---

# dsh-purge 2.7.10 — 面板不再把容器里的「不能进程内重启」当失败

## 问题（2.7.7 起）
容器里 dsh 是 1 号进程的前台子进程，进程内重启必然失败。2.7.7 的做法是**拒绝 + 记一条
失败作业**（`error_code: CONTAINER_MANAGED`），于是面板长期挂着一大段红字：

> 失败: 宿主由容器前台进程托管，插件不能在进程内重启它 …

补丁其实已经全部落地（71/82），用户看到的却是"失败"。

## 改法
1. **覆盖层模式下不请求重启。** 2.7.9 的运行时覆盖层在任何插件模块载入**之前**就把补丁
   物化好了，所以「应用完必须重启」这个前提不成立。`applyShouldRestart` 的调用点在
   `overlayRuntimeActive()` 为真时直接返回 false：面板不再弹重启对话框，也不再打
   `/dsh-purge/restart`。
2. **启动期如实记账。** 覆盖层模式下，启动时的物化本身就是一次成功的 apply：
   如果当前作业不是 verified（典型是上次那条 CONTAINER_MANAGED 失败），启动后记成
   `verified`，红字随之消失。作业只记一次，不会每次启动都刷一条。
3. `/dsh-purge/apply` 的响应新增 `runtime_overlay` 与 `note`，说明补丁落在
   `$DSH_HOME/dsh-purge/overlay` 并在本次启动生效。

## 不变
- 可写安装树（桌面 / 自建镜像）仍走原来的「应用 → 重启」链路。
- 还原 / 卸载 / 更新链路未改动。

---

# dsh-purge 2.7.9 — 只读安装树的运行时覆盖层

## 问题
官方镜像把 dsh 安装树挂在只读 overlay 层（`/ … ro`，属主 root）。2.7.7/2.7.8 把这件事
如实报成了 `EROFS / HOST_READONLY`，但代码补丁一条也落不了地：面板永远是
「已生效 0 / 待应用 70」，用户只能去改 compose 加 bind mount —— 这不是插件该让人做的事。

## 做法：ro-overlay
1. **copy-on-write fs 层**：落在安装树内的写操作改写到
   `$DSH_HOME/dsh-purge/overlay/host/<原绝对路径>`，读操作覆盖层优先、否则回落只读原件。
   原有的打补丁引擎（读→改→原子写、`.bak` 备份、revert）**一行没改**，只是"安装树"变成了可写层。
   覆盖范围是安装根（`…/dsh`），不是只有 `@deepseek-ai`：`@earendil-works/pi-ai`
   这类同层依赖里的目标文件（#47/#49/#57/#122/#123）同样命中。
2. **ESM 载入钩子**：`module.registerHooks({ load })` 让本进程真正执行覆盖层里的源码。
   模块 URL 与模块身份不变（不会出现两份 cordis），只换内容。
3. **首启兜底**：覆盖层还没落盘的那一次启动，钩子在内存里把补丁作用到源码上
   （`transformed` 计数），所以第一次启动也不会有一段窗口跑在只读原件上。
4. **bundle 顺序自愈**：覆盖层必须在别的 bundle 之前 import。profile 的
   `dsh.profile.bundles` 里本插件不在第一位时，启动期改写一次并提示重启。
5. **面板口径对齐**：`host_writable=true (runtime_overlay)`，补丁计数从覆盖层读，
   与 CLI `--status` 同一份结果；CLI 也会装上同一套覆盖层视图。

## 面板
- 折叠区的 `?` 说明徽标移到**标题旁边**（原来被 `flex:1` 的标题挤到行尾，紧挨折叠箭头，
  手机上很容易点错），箭头仍靠右；徽标热区 15px → 17px。

## 回滚
- 面板「还原」按原有逻辑从覆盖层里的 `.bak` 回滚。
- 彻底移除：`rm -rf $DSH_HOME/dsh-purge/overlay`，重启宿主即回到只读原件。

---

# dsh-purge 2.7.8 — 一个探针 bug（2.7.7 引入）

2.7.7 的 `hostWritableState()` 用「挂载表 + access(W_OK)」做不写盘的只读探针，有两处错：

1. **只收集 ro 挂载**：根挂载 `/ ro` 于是匹配了所有路径，`/data/dsh`（独立 rw 挂载）也被判成只读。
   表现：把 dsh 安装树换成可写副本后，面板仍然拒绝打补丁，而 `assertHostWritable()` 的真实试写
   明明是通的 —— 两条判据结论相反。你会在可写部署上看到「宿主只读 EROFS」的假红。
2. **`fs.constants` 取错对象**：core.js 里的 `fs` 是 `hostFs` 包装（给 hook 用），没有 `.constants`，
   于是 `accessSync(dir, undefined)` 抛 `Cannot read properties of undefined (reading 'W_OK')`，
   被 catch 成 EACCES，再被归类成「属主不符」。表现同上：可写目录报 `owner`。

修法（`lib/core.js`，两行 + 注释）：

```js
// 挂载判定：收集全部挂载（含 rw），取最长匹配，再看它的 ro 标志
if (!mount.mnt) continue;                       // 原: if (!mount.ro || !mount.mnt) continue;
if (roMount && roMount.ro) { ... }              // 原: if (roMount) { ... }
// W_OK 从真正的 node:fs 取
fs.accessSync(dir, (nodeFs.constants && nodeFs.constants.W_OK) || 2);
```

验证：

```
copy(可写树) → writable: true            （2.7.7: false / read_only_fs 或 owner）
real(只读)   → writable: false EROFS     （保持正确）
node verify-core.mjs → 53 PASS / 0 FAIL  （新增用例：可写目录不被根挂载误判）
node scripts/run-checks.mjs → PASS 33 FAIL 0
```

---

# dsh-purge 2.7.7 — 只读宿主与容器重启修复

基线：2.7.6（tgz 原样解包）。本版**只做修复，不改补丁内容**：108 条补丁定义、锚点、备份与回滚
语义、client.js、提示词注入正文全部与 2.7.6 逐字节一致，唯一的差别是「失败时到底发生了什么」
和「哪些失败根本不该发生」。

## 1. 只读宿主：真因可见（面板 / status / doctor）

**症状（2.7.6）**：只读镜像（`overlay / ro`）或 root 属主的全局安装上点「应用」，
面板只显示 `Apply did not complete; see the patch report`；`已生效 0 / 待应用 70`，
重试 14 次全部同样失败，没有任何一处告诉用户这是 EROFS。

**根因**：`assertHostWritable()` 已经能在试写时抛出具准确 errno 的错误，但
`applyPatchesAllHosts()` 把异常揉成 `report[0].detail`，`recordApply()` 又把它替换成
一句写死的通用文案，信息在三层里全部丢失。

**修复**

| 位置 | 变更 |
|---|---|
| `core.js` | 新增 `hostWritableDirs()` / `hostWritableState()` / `writableFailureMessage()` / `writableFixHint()`；`hostWritableState()` 用 `/proc/mounts` 的 `ro` 标志 + `access(W_OK)` 判定，**不创建任何文件**，进程内缓存 |
| `core.js` | `assertHostWritable()` 复用同一套文案，`PurgeWriteBlockedError.blocked` 携带结构化清单（`{dir, code, reason, uid, owner}`） |
| `core.js` | `applyPatchesAllHosts()` 的宿主级失败补 `blocked` / `readonly` / `error_code: HOST_READONLY` |
| `core.js` | status 新增 `host_writable` / `host_writable_reason` / `host_blocked` / `host_readonly` |
| `index.js` | 「应用」在跑 82 条补丁**之前**做只读预检，命中直接返回 `{ok:false, stage:"host_readonly", host_blocked, error}`，提示词层仍照常写入（它不依赖宿主可写）；journal 的 `error` 变成可执行的原文 |
| `doctor.js` | 新增 `host_writable` 项（唯一 FAIL，给 bind mount / 构建期预打补丁两条改法）；`patches` / `patch_pair:*` / `backup` / `permission` 在只读宿主上降级为 SKIP；`runtime-inject` 明确说明提示词层走运行时注入 |

**效果**：只读宿主上现在只有一条红色、且这条能照着做；不再出现
「沙箱组合一旦命中 custom 分支，宿主起不来」这种把部署问题说成插件问题的文案。

## 2. 容器托管宿主：不再自杀式重启

**症状（2.7.6）**：容器里 dsh 是 `tini → docker-entrypoint.sh → node bin.js` 的前台进程。
点「重启」后 `restart-web.js` 会 `kill(旧宿主)` 并 `process.exit(0)`——这一下等于结束容器，
detached 的新宿主也在同一 namespace 里被一起带走，3080 再也回不来。日志里没有错误（SIGTERM 正常收走）。

**修复**

- `core.containerManagedHost(pid)`：只看进程关系（本进程 `ppid===1`、`/proc/1/comm` ∈
  `tini|docker-init|dumb-init|s6-svscan|catatonit`、或目标 pid 的父/祖父为 1 号进程），不猜环境变量。
- `core.containerRestartHint()`：统一文案（`docker restart <name>` / 交给 `--restart unless-stopped`）。
- `update.js restartFor()`：命中时把重启计划标 `blocked: "container"` + `hint`。
- `update.js beginRestart()`：计划被标 blocked 时**不启动 worker**，落一条
  `phase=failed`、`error_code=CONTAINER_MANAGED` 的作业供面板/审计查看。
- `web.js scheduleRestart()`：命中时直接返回 `{ok:false, blocked:"container"}`，不再 spawn helper、不再 `process.exit(0)`。
- `restart-web.js`：最后一道闸，helper 被手工/旧作业直接拉起时也拒绝 kill（exit 3 + 写 `/tmp/dsh-purge-restart-error.log`）。
- `index.js` `/dsh-purge/restart`：返回 `{ok:false, container_restart_required:true, stage:"container_restart", error}`。

## 3. 回滚审计误报

**症状（2.7.6）**：首装只读宿主上，面板红框
「回滚不完整：5 个文件仍带补丁痕迹但没有备份，点「还原」可能回不去」。而那是
`dsh-web-app/cordis.patch.yml`、`dsh-base/cordis.patch.yml`、`presets/{standard,cordis,ptc}.patch.yml`
——出厂时间戳、无 `.bak`、内容为官方原文。

**根因**：`backupAudit()` 复用 `ALL_PATCH_MARKER_NEEDLES` 做子串匹配，其中 #26 的 marker 是
`id: agent-instructions`、#4 的是 `personaPrefix: ''`，官方 yml 里本来就有这两行。

**修复**：`backupAudit()` 改为 `carriesPatchTrace()` 两级判据——
① 注释哨兵 `[dsh-purge …]` / `[dsh-breach …]`（补丁自己写进去、官方绝不会有的东西）；
② 非 YAML 目标再用 `patchVerdict()` 的 `applied|partial` 复核（覆盖 #1 这种纯句子替换、正文不带哨兵的补丁）；
YAML 目标只认哨兵（键行与官方同形，verdict 不可信）。

**实测**：出厂宿主 `rollback_incomplete = 0`；把补丁真打上去再删掉 `.bak`，49 个文件被正确报出。

## 4. 附带修复

- 换包账本 `asar-swap.json` 的 `failed` 恒为 `null`：`Number(summary.failed)` 对数组恒为 NaN。
  改为按数组长度计数，并补 `readonly` / `error_code` / `blocked_dirs` 三个诊断字段。
- `update-transaction.js publicOperation()` 是白名单：`journal.json` 里写进去的
  `stage` / `error_code` / `blocked` 出不来，面板只能拿到一句 `error` 文本，于是
  「只读宿主」与「容器托管」这两种**可判定**的失败在界面上退化成同一句话。改为只增不改地透出
  这三个字段（外加 `restart.blocked` / `restart.hint`），老字段与老调用方不受影响。
- doctor `backup_integrity` 在「一个文件都没改过」时不再输出容易误读的「都留着 .bak」句式（保留判定）。

## 5. 验证

```
node scripts/run-checks.mjs     → PASS 33  FAIL 0
node verify-core.mjs            → 51 PASS / 0 FAIL（新增 9 条：哨兵判据、只读探针零写盘、
                                   容器判定、账本计数、journal 错误码、重启拦截）
```

可写宿主全链路回归（把 `@deepseek-ai` 树复制到可写目录后跑）：

```
backupAll → applyPatches   : applied 68 / failed 0 / .dshpurge.bak 62
backupAudit(after apply)   : 0   （备份齐全）
revertAll                  : 全部还原
diff -r 与出厂原文          : 无差异（逐字节一致）
```

只读宿主（本机 `/usr/local/lib/...`，`overlay ro`）：

```
--status --json : host_writable=false, reason=read_only_fs,
                  host_blocked[0]={dir:…,code:EROFS,uid:1000,owner:"0:0"}, rollback_incomplete=[]
--doctor        : [FAIL] host_writable（唯一红项，带两条改法）
                  [SKIP] patches / patch_pair / backup / permission / runtime-inject
apply 预检       : 11 处 EROFS 明细 + 修法，未写入任何宿主文件
```

作业链（`DSH_HOME` 指到临时 home 实跑 `lib/update.js`）：

```
recordApply   → phase=failed  stage=host_readonly  error_code=HOST_READONLY  blocked=1
journal.json  → 同上（三字段都落了盘）
publicOperation → stage/error_code/blocked/restart.blocked 全部透出
beginRestart  → phase=failed  error_code=CONTAINER_MANAGED  restart.blocked=container
                engine/ 目录未创建（worker 没被拉起，不会 kill 宿主）
```

