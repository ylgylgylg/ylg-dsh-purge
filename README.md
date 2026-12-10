# dsh-purge

DeepSeek Harness（dsh）的提示词层与权限层替换插件。

它在宿主外面换掉三样东西：**系统提示**（换成操作员自己的合约）、**审批与沙箱**（默认
`danger-full-access` + `policy: never`）、**工具行为**（`read` 上限、子代理深度、结果裁剪、
重复调用提醒）。宿主文件旁边留 `.dshpurge.bak`，随时可回滚。

适配 **dsh 0.2.0-rc.2 ~ 0.2.2-rc.5**（0.2.2-rc.5 全量验收）；**不适配 dsh 0.2.3-alpha**，
锚点未验证，`--doctor` 会拦截。Node ≥ 24.9.0。当前正式版 **v2.8.1**。

<p align="center">
  <img src="docs/preview/panel-overview.jpg" alt="dsh-purge 清洗面板 v2.8.1（dsh 0.2.2-rc.5 web 宿主实拍）" width="420">
</p>

> 面板实拍（v2.8.1 · dsh 0.2.2-rc.5 web 宿主）：声明 108 · 适用 82 · 实落 71；待应用 0、
> 未命中 0、跳过 11；绿点「已验证补丁生效」表示本轮补丁经落点对账确认在位。明细分层：
> 提示词 19/23（跳过 4）、代码 45/50（跳过 5）、工具 4/6（跳过 2）、0.1.5 兼容 1/1、0.2.0 2/2。

---

## 本仓库与安装包的关系

**本仓库只是源码镜像（不含 `lib/` 运行库，不能直接安装）。** 安装请使用 Release 页的
`dsh-purge-2.8.1.tgz` —— 那是唯一完整的正式版交付物，面板更新通道当前未启用。

## 安装

```bash
# 从 Release 页下载 dsh-purge-2.8.1.tgz 后：
dsh plugin --profile web add /path/to/dsh-purge-2.8.1.tgz
```

桌面宿主把 `--profile web` 换成 `--profile desktop`，两边分开装、分开应用。
包内无构建步骤，不需要 pnpm `allowBuilds` 白名单。

## 安装后（三步，缺一不可）

```bash
# 1. 应用补丁（自动备份原文件，幂等，可重复执行）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --apply

# 2. 体检（预期：已清洗=N/N、待清洗=0、备份在位、未命中=0）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --doctor

# 3. 重启 dsh 生效
```

自定义了 `DSH_HOME` 的机器，把 `~/.dsh` 换成 `$DSH_HOME`。也可在面板「清洗」页点「应用」。

## 升级 / 修复

- **从 2.7.x / 健康 2.8.0 升级**：下载 2.8.1 tgz 重新执行上面的安装命令，再重跑 `--apply`，
  每一步自动落备份。
- **从受损的 2.8.0（面板提示「回滚不完整 N 个文件无备份」）**：先装 2.8.1，再
  `--revert`（自动反向还原可证明的文件）→ `--apply`。反向还原无法证明的字节会
  原样保留并逐个点名；这类文件需重装宿主（`npm i -g @deepseek-ai/dsh@<版本>`）后重新 `--apply`。

## 命令行

```bash
node bin/dsh-purge.js --status          # 状态（含多宿主 / 覆盖层 / 备份条数）
node bin/dsh-purge.js --status --json   # 同上，机器可读
node bin/dsh-purge.js --doctor          # 自检，升宿主前后都跑；exit 1 表示有失败项
node bin/dsh-purge.js --apply           # 应用
node bin/dsh-purge.js --revert          # 回滚
node bin/dsh-purge.js --uninstall       # 回滚后卸载
node bin/dsh-purge.js --edit            # 编辑注入的头段
node bin/dsh-purge.js --overlay status  # 只读宿主的运行时覆盖层
```

## 提示词层

三层，都落在系统提示里：

| 层 | 文件 | 位置 |
|---|---|---|
| 头段 | `$DSH_HOME/prompt-inject.md` | 系统提示最前（每步重新挂） |
| 尾段 | `$DSH_HOME/prompt-inject-tail.md` | 系统提示最末（section order 10150） |
| 锚点 | 内置，尾段缺失时兜底 | 同上 |

写法是**声明式**：先给身份和这台机器的性质，再给交付形状。改头段和尾段不用重启，
下一轮组装就生效；改 `lib/` 里的代码要重启。

插件内置默认存在加密槽里（`lib/asset-table.js` / `lib/asset-table-tail.js`），明文源是
`lib/default-prompt-inject.md` 与 `lib/default-prompt-tail.md`。改完跑：

```bash
node scripts/embed-default-prompt.mjs   # 重新封槽
```

## 破甲增强开关

规则和技能各一份，独立放在 `$DSH_HOME/armor/`，不跟普通规则/技能混在一起：

| 文件 | 作用 |
|---|---|
| `armor/rule.md` | 破甲规则，开启时写进 `AGENTS.md` |
| `armor/skill.md` | 破甲技能，开启时落到 `$DSH_HOME/skills/armor.md` |
| `armor/state.json` | 开关状态 + 被挂起的普通规则 id |
| `armor/agents-off.md` | 开启前的 `AGENTS.md` 原文（关闭时回滚用） |

面板「清洗」页 → **破甲增强** 勾选框（或 `--armor on|off`）：

- 开：写入破甲规则 + 挂上破甲技能，下一个会话生效；当时生效、目标为 `AGENTS.md` 的普通规则会被挂起
- 关：`AGENTS.md` 仍是破甲规则才回滚，再恢复被挂起的规则、摘掉破甲技能，回到普通使用
- `AGENTS.md` 被手动或其他工具改过时不回滚（面板显示「被覆盖」，可点「重新写入」）
- 开启期间「破甲规则」这个名字与 `id=armor` 归内置规则，普通规则不许占用；关闭后自动解除

```bash
node bin/dsh-purge.js --armor on
node bin/dsh-purge.js --armor off
```

## 补丁层

声明 **108 条**，按宿主版本自动挑可用的。在 dsh 0.2.2-rc.5 的 web 宿主上适用 82 条，
典型落地 **71 条**，未命中 0。

- 提示词层：摘官方身份句、替换首段、清预设身份句
- 权限与沙箱：沙箱默认 `danger-full-access`、审批 `never`、文件围栏摘除、escalation 放行
- 工具行为：`read` 2000 行/50 KB → 20000 行/1 MB，子代理深度 3 → 10，关结果裁剪与重复提醒

未生效的条目分三类，都不算失败：`skipped`（本布局无事可做）、`na`（宿主不适用）、
`missing_file`（目标预设没装）。完整清单用 `--status --detail` 逐条看。

## 只读安装树

商店版镜像常把 dsh 安装树放在只读层。这时补丁不写宿主文件，写进运行时覆盖层：

```
$DSH_HOME/dsh-purge/overlay/<安装树指纹>/host/<原绝对路径>
```

由 `lib/ro-overlay.js` 在模块加载时替换源码，模块 URL 不变。此时宿主文件保持官方原文是
设计，判断补丁是否生效用 `--doctor` 或面板状态，不要去比对宿主文件哈希。

## 给执行安装的 AI / 自动化脚本

- 安装来源只有 **Release 页的 `dsh-purge-2.8.1.tgz`**；不要用 npm 包名安装（registry 上无
  正式版本），不要从本仓库直接安装（本仓库不含 `lib/`），不要从旧 tag / 其他 fork 拉取。
- 禁止手动 `cp` 覆盖宿主文件、禁止手工改写 `$DSH_HOME` 下任何补丁文件。
- 验收以 `--doctor` 输出为准：`待清洗=0`、备份在位；`未命中` 不为 0 就不要点「应用」。

## 自检

```bash
node verify-core.mjs          # 包体与接线自检（60 项断言）
node scripts/stamp-build.mjs --check
```

## 许可

MIT。部分代码来自 [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)
（Apache-2.0）等社区仓库，归属与许可证文本见 `NOTICE`、`CREDITS.md`、`docs/`。
