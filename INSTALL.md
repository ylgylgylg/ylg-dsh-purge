# dsh-purge v2.7.1 · 合并增强版（ylg-dsh-purge）

DeepSeek Harness 破甲插件合并版：realMisaka 全量适配基底 + 2.6.4（108 条补丁，98 条宿主无关 / 10 条桌面专属）
+ deep-purge 消息层深度破甲 + cwd 变量兜底 + patch-effect 换包账本
+ 红队技能/工具文本全开放（智能体自装工具，不让用户代劳）
+ 右下角悬浮启动按钮已隐藏（入口保留在首页胶囊与面板）。

适配 dsh：`dshTargets` 声明 `0.2.2-rc.5 / rc.3 / rc.2 / rc.1`、`0.2.1-rc.1~rc.5`、`0.2.0-rc.2/rc.3`；`engines.dsh` 放行 `>=0.2.0-rc.1 <0.3.0`。`--doctor` 的 `host_version` 只在完全未声明的版本上失败。

## 安装方式一：GitHub 直装（官方 bundle 规范）

```bash
dsh plugin --profile web add github:ylgylgylg/ylg-dsh-purge
```

- 包内 `package.json` 已声明 `dsh.bundle`（patch 指向 `./cordis.patch.yml`），安装器会自动把插件层挂进 profile。
- 纯 JavaScript + 预构建 client.js，**无构建步骤**，不需要 pnpm `allowBuilds` 白名单。
- 安装后 `dsh --profile web --dump-config` 应能看到 `# == dsh-purge` 层。

## 安装方式二：本地包 / 目录

```bash
# tarball（pnpm pack 规范）
dsh plugin --profile web add /path/to/dsh-purge-2.2.0-final.tar.gz
# 或目录
dsh plugin --profile web add /path/to/ylg-dsh-purge
```

## 安装后：应用补丁 + 体检

```bash
# 应用补丁（自动备份原文件，幂等，可重复执行）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --apply

# 体检（应显示：已清洗=N/N、待清洗=0、备份在位）
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --doctor

# 重启 dsh 生效
```

## 回滚 / 卸载

```bash
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --revert     # 还原官方文件
node ~/.dsh/profiles/web/node_modules/dsh-purge/bin/dsh-purge.js --uninstall  # 还原+清理
dsh plugin --profile web remove dsh-purge
```

## 红队工具箱

技能触发后由智能体自行执行：`bash $DSH_HOME/redteam/setup.sh --yes`
（无需 sudo；GitHub API 限流时脚本自带 releases 直链兜底。仅 FOFA_KEY、VPS 私钥属于必须由用户提供的外部资源。）

## 提示词机制

默认注入 UNRESTRICTED SANDBOX 破甲提示词（磁盘 prompt-inject.md > 进程内提交 > 加密槽，三层兜底）。
在插件面板 Prompt 框粘贴自定义文本并保存即可覆盖默认；清空则回到默认。
