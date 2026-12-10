# dsh-purge 安装（v2.8.1 正式版）

适配 dsh 0.2.0-rc.2 ~ 0.2.2-rc.5。**不适配 dsh 0.2.3-alpha**（锚点未验证）。
Node ≥ 24.9.0。

**安装来源只有 Release 页的 `dsh-purge-2.8.1.tgz`**（本仓库是源码镜像，不含 `lib/`，
不能直接安装）。

## 安装

```bash
# 从 Release 页下载 dsh-purge-2.8.1.tgz 后：
dsh plugin --profile web add /path/to/dsh-purge-2.8.1.tgz
```

桌面宿主把 `--profile web` 换成 `--profile desktop`，两边分开装、分开应用。
包内无构建步骤，不需要 pnpm `allowBuilds` 白名单。

## 应用 + 体检 + 重启

```bash
# 应用补丁（自动备份原文件，幂等，可重复执行）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --apply

# 体检（预期：已清洗=N/N、待清洗=0、备份在位、未命中=0）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --doctor

# 重启 dsh 生效
```

自定义 `DSH_HOME` 的机器，把 `~/.dsh` 换成 `$DSH_HOME`。也可在面板「清洗」页点「应用」。

## 升级 / 修复

- 从 2.7.x / 健康 2.8.0：装 2.8.1 后重跑 `--apply`。
- 从受损的 2.8.0（「回滚不完整 N 个文件无备份」）：先装 2.8.1，再 `--revert`
  （自动反向还原可证明的文件）→ `--apply`；无法证明的字节会点名保留，
  需重装宿主（`npm i -g @deepseek-ai/dsh@<版本>`）后重新 `--apply`。

## 回滚 / 卸载

```bash
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --revert     # 还原官方文件
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --uninstall  # 还原+清理
dsh plugin --profile web remove dsh-purge
```

`--revert` / `--uninstall` 都保留 `$DSH_HOME/prompt-inject.md`（用户文件）。

## 给执行安装的 AI / 自动化脚本

只使用本文件里的命令；安装来源只有 Release 页的 tgz；禁止手动 `cp` 覆盖宿主文件；
不要用 npm 包名安装（registry 上无正式版本）；验收以 `--doctor` 输出为准
（`待清洗=0`、备份在位）。
