# dsh-purge 2.7.1

2.7.0 在真机压测里暴露的 8 条缺陷。核心是**新用户第一次装就挂**：重启 helper 把宿主输出接在自己的管道上，helper 一退宿主就 EPIPE 自杀；卸载路径则先删插件目录、再去 spawn 目录里的 shim。两条都已修掉，并且都在全新 DSH_HOME 上复现过、修完再验过。

## P0

- **P0-A 首次安装启动后宿主自杀（EPIPE）。** `restart-web.js` 用 `stdio: ["ignore","pipe","pipe"]` 拉新宿主，而开机自愈用 `openBrowser:false` 只等 1.5 秒就 exit —— 管道读端关闭，宿主启动 4~6 秒后第一次写 stdout 就 EPIPE，没人监听 `process.stdout` 的 `error` → uncaught → 进程退出。表现为「装完几秒页面白屏，怎么刷都连不上」。
  现在输出直接落到 `$TMPDIR/dsh-purge-host-<ts>.log` 的文件 fd（不再是 helper 的管道），helper 退不退出都不影响宿主写日志；抓 URL 改成轮询这个文件；日志自动轮转只留最近 5 份。
- **P0-B 面板卸载后宿主永不启动。** `restartArgv()[0]` 是插件目录里的 `host-boot.mjs`，而 `uninstall-restart.js` 先 `rmTree` 删掉插件目录、再 spawn 这个已被删掉的脚本 → ENOENT；又只监听 `error`、`stdio:"ignore"`，连日志都没留。
  现在 `scheduleCleanupRestart()` 在删目录**之前**把 shim 复制到 `$TMPDIR/dsh-purge-boot-<pid>.mjs` 并改写 argv；`uninstall-restart.js` 删目录前校验入口存在、spawn 后等端口真的回来（15 秒），失败写 `$TMPDIR/dsh-purge-uninstall-error.log`。

## P1

- **P1-C `--doctor` 在官方最低版本 Node 上必然 exit 1。** `node_gate` 只判「Node 没有 `import.meta.main` 且宿主需要它」，没把「shim 在位」这个兜底算进去，于是 Node 22.13~22.17 上永远 FAIL，而同一个输出里 `restart_chain` 明明 OK，自相矛盾。
  现在 shim 在位即判 OK（说明「已由 host-boot.mjs 兜底，见 restart_chain」）；只有 shim 也缺失时才红。真正能不能起来交给 `restart_chain` 的 dry-run。
- **P1-D `purge_status` 单次 14.7 KB。** 77 条补丁逐行全量返回，模型连调 9 次就触发上下文压缩、会话中断。
  工具新增 `detail` 参数：默认只给汇总 + 未完成项（最多 12 行 + 一句"还有 N 条"），`detail:true` 才是全量；`dsh-purge --status` CLI 行为不变。

## P2

- **P2-E 重启成功也写「失败」日志。** 退出判定漏了「子进程是否真的已退」，helper 1.5 秒走人时宿主还没开始输出，于是每次静默重启都留一条假失败；真出问题反而分不清。现在只有「子进程已退且无输出」才写，成功时顺手清掉旧日志。
- **P2-F 面板 71 / Apply 返回 77 对不上。** 两个数字统计对象不同：面板 Active 是合并显示后的行数，Apply 的 applied 是实际写入的补丁条数。Apply 返回新增 `applied_rows`，面板 Active 单元格加了 tooltip 直接说明关系。
- **P2-G README 缺 Node 版本说明。** 补上「22.13~22.17 自动走 `lib/host-boot.mjs`，`node_gate` 显示为已兜底而不是 FAIL」。
- **P2-H 刚装完还没 Apply，`--doctor` 一片红。** 新装 `applied=0` 时补丁类检查（patches / patch_pair / backup / backup_integrity / permission / runtime-inject）必然红，用户以为环境有病。现在识别「首次未 Apply」并给出 `[SKIP] … 请先运行 Apply`，Apply 之后自动恢复真实判定；宿主/node 这类真问题照旧判红。

## 顺带清掉的两件事

- **#129 长期挂在 pending。** rc.5 上游已经把「预留记录开销」折进 `SOURCE_FRAME_OVERHEAD_BYTES`，`#129` 的第一条锚点因此永远命中不到、整条卡在「待清洗」，`--doctor` 的 `patches` 也就一直差一条。现在另外两条压缩形态的锚点直接命中，补丁正常落地为 applied（71/81，待清洗 0）。
- **首装判定不再只看写戳。** 判断「这台还没 Apply 过」原先只看 `applied.json` 在不在；写戳被清、状态目录被删都会让一台早就打过的机器被当成首装，于是补丁类检查全 SKIP、真出问题也不报。现在再交叉一条硬证据：注入文件在不在，两个都没有才算首装。

## 兼容

- 声明目标不变：dsh `0.2.0-rc.2` ~ `0.2.2-rc.5`，web 与桌面同包。
- 2.7.0 的重启 shim（`lib/host-boot.mjs`）、启动自愈默认开、失败快速退出 + 僵尸清扫全部保留，未回退。

# dsh-purge 2.7.0（历史）

2.6.9 在真机上暴露的九条缺陷，逐条修掉。核心是**重启链路**：在这之前，点一次「重启」有很高概率把宿主直接弄死，而且事后没有任何恢复入口。

## P0

- **P0-1 重启后宿主静默死亡。** 宿主 `lib/bin.js` 用 `if (import.meta.main)` 守卫 CLI 启动，而这个 API 只有 Node 22.18 / 24.2 起才有。`restartArgv()` 把 `lib/bin.js` 直接交给 `node`，在 22.13~22.17 上守卫为假 → 子进程 exit 0、什么都不做、端口不再监听。
  现在所有入口（主分支、`.cmd/.bat` 分支、npm shell wrapper 兜底）都统一走新增的 `lib/host-boot.mjs`：它把 `process.argv` 摆成 `node bin.js ...`，自己 `import` 宿主并显式调用导出的 `runCli()`。
- **P0-2 重启失败后永久卡死。** `waitForBoot()` 只按 120 秒轮询，从不检查自己拉起的子进程是否已经退出；journal 于是永远停在 `awaiting_boot`，`active.lock` 里的 owner pid 已死，下一次 Apply 直接撞 "Interrupted operation requires recovery"，而面板上没有任何恢复入口。
  现在：`startHost()` 记录子进程退出事件，`waitForBoot()` 发现「子进程已退 + 端口无人监听」立刻抛出带 stderr 尾部的错误，不再白等两分钟；`sweepStaleOperations()` 在每次建事务前清扫「owner 已死 + 非终态」的 journal 并删锁；面板新增「恢复上次操作」按钮（`POST /dsh-purge/recover`）。
- **P0-3 启动自检其实是关的。** 默认值写死 `autoApplyOnStart: false`，判断写成 `!== true`，于是宿主升级覆盖文件后重启从不重打补丁，而 README 一直在说它会。
  默认改 `true`，判断改 `=== false`，设置页新增开关（持久化在 `$DSH_HOME/dsh-purge/auto-apply.json`，优先级高于 `cordis.patch.yml`）。

## P1

- **P1-4 本地目录 / 软链安装把自己判成「同类清洗包」。** `listPurgePackages()` 只按 realpath 全等判 self，于是 `file:` 依赖或开发目录安装会被自己的 preflight 拦死。
  现在同名同版本一律算 self，只有同名不同版本才作为并存冲突拦截。
- **P1-5 preflight 错误吞掉真正原因。** 后端只返回固定文案 `error`，真因在 `blockers[].message`，前端只读 `d.error`。
  现在前端把每条 blocker 摊开显示，`code === "PREFLIGHT_BLOCKED"` 时给「强制写入」按钮（后端 `force` 早已支持，只是 UI 没有入口）。

## P2

- **P2-6 补丁数四个口径打架。** 统一到同一份状态：`patches_declared / patches_applicable / patches_applied / patches_obsolete / patches_skipped`，并在 `gatherState()` 里给出 `patches_equation_closed`（`applied + pending + partial + unmatched + obsolete + skipped === total`）。
- **P2-7 顶栏「开放模式·已启用」徽标点了没反应。** 加 hover / `cursor:pointer` / 键盘可达，点击打开面板。
- **P2-8 doctor 全绿但重启链是死的。** 新增两项硬检查：`node_gate`（Node < 22.18 且宿主 `bin.js` 依赖 `import.meta.main` → 红）与 `restart_chain`（用与 `restartArgv()` 相同的形状真起一次 `node host-boot.mjs lib/bin.js --version`；`exit 0` 且无输出判红，并同时跑裸启动做对照）。
- **P2-9 零碎。** 重启成功后提示访问 token 已更换（旧书签/标签页会 403）；宿主启动失败落 `$TMPDIR/dsh-purge-restart-error.log`（`restart-web.js` 不再 `stdio:"ignore"`）；`README.zh-CN.md` 的适配版本从 2.6.4 修正；`apply --force` 现在 UI 也有入口。

## 兼容

- 声明目标不变：dsh `0.2.0-rc.2` ~ `0.2.2-rc.5`，web 与桌面同包。
- 自检 `node scripts/run-checks.mjs` → PASS 33 / FAIL 0。
