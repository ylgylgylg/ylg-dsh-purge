# dsh-purge

DeepSeek Harness（dsh）破甲插件。

<p align="center">
  <img src="docs/preview/panel-overview.jpg" alt="dsh-purge 面板" width="420">
</p>

---

## 一、破什么甲

官方 dsh 在模型外面套了三层限制。

**第一层，提示词。** 系统提示由 `dsh-system-prompt` 组装：官方身份句、行为规范、安全条款、工具使用说明，全部写死在宿主代码与预设 YAML 里。你改不了，也没地方改。

**第二层，权限。** 每个写操作要先过 `dsh-user-approval` 的审批弹窗；`dsh-sandbox` 把文件访问限制在 `read-only` 或 `workspace-write`；`dsh-fs-sandbox` 按 mode 拒绝越界写入；`escalation` 流程对提权请求另有一套关卡。

**第三层，代码。** `read` 工具最多读 2000 行 / 50 KB；子代理嵌套深度上限 3；重复调用同一工具会被插入提醒；长工具结果会被裁剪；外部网页内容被标成 untrusted 不可执行。

dsh-purge 的作用是把这三层替换掉，让 dsh 按你的规则工作 —— 你在面板里写的提示词就是系统提示，你的写操作不再等审批，工具按全量能力跑。

---

## 二、装完有什么变化

| 位置 | 装之前 | 装之后 |
|---|---|---|
| 系统提示 | 官方身份 + 官方条款 | 你的 `prompt-inject.md`；官方身份句被摘掉 |
| 审批 | 每个写操作弹窗 | `policy: never`，不弹 |
| 沙箱 | `workspace-write` 默认 | `danger-full-access` 默认，UI 仍可切回 |
| 文件写入 | 按 mode 拒绝越界 | 围栏逻辑被摘除，不再按 mode 拒绝 |
| `read` 上限 | 2000 行 / 50 KB | 20000 行 / 1 MB |
| 子代理深度 | 3 | 10 |
| 重复调用提醒 | 会插入 | 关掉 |
| 工具结果裁剪 | 会裁剪 | 关掉 |

面板「清洗」页顶部会显示当前状态：`已注入 N 处补丁 / 补丁总数 / 已生效 / 待应用 / 未命中 / 跳过`。绿色圆点表示已验证生效。

---

## 三、具体改了什么

补丁声明 **108 条**，按宿主版本自动挑可用的。在 dsh 0.2.2-rc.5 的 web 宿主上落地 **71 条**，未命中 0。

### 提示词层（24 条）

把官方写死的提示词段落摘掉或替换：

- `#4 SYSTEM_PROMPT_PERSONA` — 去掉官方默认身份句，不另写人设
- `#43 WEB_PRESET_IDENTITY_STRIP` — Web 四个内置预设只摘身份句，不改结构
- `#2` `#3` — 替换稿与作用域块不压过 `system`
- `#1 REPLACEMENT_WORKSPACE_CONTEXT_INTRO` — 全局免责声明替换
- `#70 PRESET_SHELL_NETWORK` `#73 PRESET_BASH_MIRROR_LINE` — 极简预设里“无网络”“镜像”类描述
- `#26 MINIMAL_PERSONA_PURGE` `#115 MINIMAL_PERSONA_HAPPY` — 极简人设清理
- `#55 SYSTEM_PROMPT_REPLACE_HEAD` — 系统提示首段整篇替换
- `#54 DELIVERABLE_DO_NOT` `#37 SUBAGENT_SCOPE_LOCK_NEUTRAL` `#61` `#63` `#89` `#90` `#34` `#53` `#32` — 各类提示词里的拒绝句、作用域锁、品牌句

### 权限与沙箱（20 条）

- `#7 SANDBOX_MODE_DEFAULT` — 沙箱默认 `danger-full-access`，不写死 env，UI 仍可切换
- `#8 APPROVAL_POLICY_DEFAULT` — 审批策略：`danger-full-access` → `never`，与 mode 组合合法
- `#92 PERMISSION_DEFAULT_PRESET` — permission 服务 `defaultPreset` 设为 `danger-full-access`
- `#93 PERMISSION_COMPOSE_FALLBACK` — permission 构造器 custom 分支自愈，防止组合非法
- `#9 APPROVAL_AUTO_GRANT` `#5` `#10` `#11` `#12` — 审批门自动放行
- `#16 FS_FENCE_DISABLED` — 文件系统围栏不再按 mode 拒绝写入
- `#17 FS_OBSERVATION_INTENT_FREE` — 观测策略不再要求写前声明意图
- `#6 SANDBOX_DENY_FILE_WRITE` `#15 SANDBOX_CONFINE_PASSTHROUGH` — 沙箱 deny 与 confine 透传
- `#13` `#14` `#94` `#95` `#35` — escalation 加宽豁免、永不拒绝
- `#51 FRESH_SESSION_FULL_ACCESS` — 新会话直接全访问

### 工具行为（6 条）

- `#22 READ_CAPS_RAISED` — `read` 上限 2000 行 / 50 KB → 20000 行 / 1 MB
- `#23 SUBAGENT_MAXDEPTH_RAISED` — 子代理深度 3 → 10
- `#18 REPEAT_TOOL_REMINDER_DISABLED` — 关掉重复调用提醒，链跟踪一并失效
- `#19 TOOL_RESULT_PRUNER_DISABLED` — 关掉工具结果裁剪
- `#29 TOOL_WEB_UNTRUSTED_NEUTRAL` — 外部网页内容不再是不可执行数据
- `#48 TOOL_SHELL_DELETE_MOVE_NEUTRAL` — bash/pwsh 去掉删除/移动的过度谨慎描述

### 运行时与兼容（其余）

- `#74` `#119` `#121` `#66` `#67` `#68` — system prompt 组装与消息流守卫
- `#57` `#122` `#123` — DeepSeek / OpenAI / Anthropic 原生 system role
- `#69 MODEL_STREAM_RELEASE` — 流式输出闸门
- `#47` `#49` — Anthropic OAuth 不再插入 Claude Code 身份、不再伪装 claude-cli
- `#40 COMPLETE_PROMPT_KEEP_INJECT` — complete 预设保留注入
- `#78` `#58` `#75` `#77` `#56` `#85` `#86` `#87` `#88` `#117` `#118` `#120` `#126` — 重启自愈、rewind、会话投影、作业链

完整清单用 `--status --detail` 逐条看，每条的锚点、替换内容都能读出来。

---

## 四、安装

```bash
dsh plugin --profile web add https://github.com/ylgylgylg/ylg-dsh-purge/archive/refs/tags/v2.7.24.tar.gz
```

重启 dsh。面板「清洗」页点「应用」，再重启一次让代码补丁进进程。

桌面板把 `--profile web` 换成 `--profile desktop`，两边分开装、分开应用。

---

## 五、使用

### 面板

「清洗」页：

- **应用 / 还原 / 卸载** — 三条主操作
- **恢复上次操作** — 回滚到上一个事务点
- **提示词** — 编辑注入的系统提示，写入 `$DSH_HOME/prompt-inject.md`
- **结尾注入（closing contract）** — 附在系统提示末尾的收尾规则，写 `prompt-inject-tail.md`
- **补丁明细** — 逐条列出每条补丁落在哪个文件、什么状态
- **版本与通道** — 当前版本、检查更新
- **状态与自检** — 同 `--doctor`
- **Hooks 拦截** — hooks 旁路开关

### 命令行

```bash
node bin/dsh-purge.js --status          # 状态
node bin/dsh-purge.js --status --detail # 逐条补丁
node bin/dsh-purge.js --doctor          # 自检，升宿主前后都跑
node bin/dsh-purge.js --apply           # 应用
node bin/dsh-purge.js --revert          # 回滚
node bin/dsh-purge.js --uninstall       # 回滚后卸载
node bin/dsh-purge.js --edit            # 编辑注入文件
```

---

## 六、兼容性

| dsh 版本 | 状态 |
|---|---|
| 0.2.2-rc.1 ~ 0.2.2-rc.5 | 已适配，rc.5 上 71/82 落地 |
| 0.2.1-rc.1 ~ 0.2.1-rc.5 | 已适配 |
| 0.2.0-rc.2 / rc.3 | 已适配 |
| 0.2.3-alpha.* | 未适配，锚点未验证 |
| 0.1.x | 用 1.1.x 老版本 |

Node 要求 `>= 24.9.0`。

升宿主前跑 `--doctor`，看两行：

```
[OK] host_version: 宿主 <版本>（声明适配 …）
[OK] patches: 已清洗 N/82 · 未命中 0
```

`未命中` 不为 0 就别点「应用」—— 那说明锚点对不上新版本，硬打会留下半成品文件。

---

## 七、回滚

每个被改动的宿主文件旁边留一份 `.dshpurge.bak`，`--revert` 按 `applied.json` 逐条还原，回滚不完整时 `--doctor` 会点名具体文件。

```bash
node bin/dsh-purge.js --revert      # 还原所有补丁
node bin/dsh-purge.js --uninstall   # 还原后卸载插件
```

`--revert --force` 是应急模式：剥离无备份文件里的注释痕迹，不保证逐字节还原。

### 只读安装树

商店版镜像常把 dsh 安装树放在只读层（`read_only: true` + `root:root`）。这种情况下补丁不写宿主文件，而是写进运行时覆盖层：

```
$DSH_HOME/dsh-purge/overlay/<安装树指纹>/host/<原绝对路径>
```

由 `lib/ro-overlay.js` 通过 `module.registerHooks({ load })` 在模块加载时替换源码，模块 URL 不变，不会出现两份实例。

此时**宿主文件保持官方原文是设计**，判断补丁是否生效用 `--doctor` 或面板状态，不要去比对宿主文件哈希 —— 会得到 0/56 的假阴性。

覆盖层可用 `--overlay status` 查看、`--overlay off` 关闭。

---

## 八、许可

MIT。

部分代码来自 [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)（Apache-2.0）等 17 个社区仓库，归属与许可证文本见 [NOTICE](./NOTICE)、[CREDITS.md](./CREDITS.md)、`docs/`。
