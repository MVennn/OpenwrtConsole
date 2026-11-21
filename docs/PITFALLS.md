# 踩坑总汇

> **一句话**：路由器端 CGI 与前端写入层的机制级坑 —— 现象、根因、怎么避。
> 按现象排查的步骤在 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)，写入层约定在
> [WRITE-LAYER.md](WRITE-LAYER.md)，本篇只写「为什么会这样」。

## 1. `/tmp/*` 是 glob 前缀匹配，不规范化路径 —— `..` 能穿越

**现象**：备份 / 恢复接口接受 `/tmp/../../etc/cron.d/x`。

**根因**：`case "$path" in /tmp/*)` 只匹配字符串前缀，`*` 会吃掉 `../`。
`modern-sysupgrade` 的备份分支当时多了一道 basename 白名单，另外三个入口没有 ——
同一族逻辑只修了一半。

**怎么避**：任何「必须落在某个目录下」的路径，三道一起上：前缀匹配 + 拒绝 `..` +
basename 字符白名单；有 `realpath` 就先规范化再判。多个入口用**同一个函数**，不要各写各的。

## 2. CGI 吞退出码 = 「保存成功但没生效」

**现象**：保存后页面提示成功，配置没变；或重启后设置回到旧值。

**根因**：`uci revert/commit`、`/etc/init.d/<svc> reload`、`/sbin/reload_config`
执行完不看 `$?`，直接 `ok '{"ok":true}'`。0.3.0 修过 `uci apply`（命令不存在、退出码 255），
但同族的另外六个动作没跟着改 —— **同一个形状第二次出现**。

**怎么避**：特权动作统一走 `run_action`：失败回 500 + `exit_code`，成功回 `exit_code:0`；
确实允许失败的（例如没有 wifi init 脚本）显式回 `skipped`，不要用「假装成功」表示跳过。

## 3. ucode 不是 JavaScript

**现象**：`modern-login` 一上线就报
`Reference error: left-hand side expression is not an array or object`。

**根因**：用了 `limitFile.endsWith(...)`。ucode 的字符串**没有** `endsWith` / `includes`
这类方法；正则字面量（`/^[0-9]+$/`）、`match()` / `replace()` / `split()` / `sprintf()`
是可用的，但不要按 Node 的习惯写。

**怎么避**：判断后缀用 `index(str, "/x") >= 0` 或 `substr`；改完在真机上跑一遍 ——
本机没有 ucode 解释器，`sh -n` 也检查不了 ucode。

## 4. 限速要分桶，还要有全局退路

**现象**：登录接口失败只 `sleep(1)`，并行请求可以绕过；uhttpd 每个请求 fork 一个 CGI。

**根因**：固定延迟只限制单连接速率，不构成失败计数。

**怎么避**：按 `REMOTE_ADDR` 落 `/tmp` 计数（tmpfs，重启清零），5 次冷却 30 秒、
10 次冷却 300 秒，成功登录清零；拿不到 `REMOTE_ADDR` 时退化成全局桶并**放宽阈值**
（20/40），否则一处误输入会把所有人锁在门外。

## 5. 前端 busy 标志要在确认框之前置位

**现象**：刷写、恢复备份、保存、切节点连点两次会重复取令牌 / 并发写 UCI。

**根因**：`loading` 绑定的是 `flashing`，而 `flashing = true` 在 `ElMessageBox.confirm`
之后才执行；确认框挂起的那几秒里按钮仍可点。

**怎么避**：handler 入口先判自己的 in-flight 标志；确认框只是流程的一部分，
不能当成互斥锁。

## 6. 改 CGI 应答形状前，先列出所有调用点

**背景**：本批给 Tier-3 动作加了 `exit_code`，并把失败从「200 + `ok:false`」改成
「500 + `ok:false`」。前端 `runSystemOp` 对非 2xx 与 `ok:false` 都会抛错，
新增字段本身兼容，但**状态码变化**是行为变化。

**怎么避**：`grep -rn "runSystemOp\|cgiPost" src/` 列出调用点，逐个确认错误分支；
真机上把成功、失败、跳过三条路径都跑一遍。

## 7. 部署前先确认设备上跑的是哪个变体

**现象**：`AX3000TOpenwrt` 与 `OpenwrtOpsToolkit` 的 `guardian.sh` 落点相同
（`/etc/ShellCrash/guardian.sh`），但**不是同一份实现**（配置读取、变量名不同）。
2026-10-24 维护时先推了 Ops 版、又推 AX 版，中间几分钟设备上跑的是错误的变体。

**怎么避**：部署前先 `md5sum` 对比设备文件与两个仓的候选，确认血缘；部署后再核对 md5。

## 8. 「临时目录建失败就退回 /tmp」= 给 EXIT trap 递刀

**现象**：潜在 —— `modern-proxy` 原来在 `mkdir -p /tmp/modern-proxy.$$` 失败时把 `TMP`
改成 `/tmp`，而 `trap 'rm -rf "$TMP"' 0` 会在请求退出时删掉整个 `/tmp`。

**根因**：把「没有可用临时目录」当成「用 /tmp 顶一下」，但清理 trap 的目标变量已经变成
父目录。tmpfs 写满、权限异常或路径被占用时都可能触发。

**怎么避**：临时目录创建失败就回 503，绝不把 trap 的目标降级到父目录；
`rm -rf` 只允许作用于 `mkdir` 成功的那一个 `$TMP`。

## 9. `uci delete` 不存在的选项返回 NOT_FOUND，按文案判断一定漏

- **现象**：编辑 DHCP 型 WAN 接口、或全新路由器跑完初始化向导的 WAN 步骤时，保存直接报错。
- **根因**：rpcd 对「删除不存在的选项」返回 `UBUS_STATUS_NOT_FOUND`，而前端容错只匹配
  `not found|不存在|invalid|entry` 之类的消息文案；ubus 状态码映射本身还是旧编号
  （2=没有权限…），文案对不上，异常被原样上抛。
- **解法**：按**错误码**判断（现行 libubus：3=METHOD_NOT_FOUND、4=NOT_FOUND；
  新旧编号都要认），不要依赖随版本变化的中文文案；状态码映射按现行枚举重排。
- **验证**：对 DHCP 型 WAN 保存一次静态地址、再切回 DHCP；全新路由器向导走完 WAN 步骤。

## 10. NTP 服务器不是 `system` 主段的 `ntp` 选项，是 `timeserver` 段的 list

- **现象**：NTP 输入框永远为空；保存后 sysntpd 行为不变。
- **根因**：OpenWrt 把 NTP 存在 `/etc/config/system` 的 `config timeserver 'ntp'` 段，
  选项名是 `server`（list）。读写 `system` 主段的标量 `ntp` 既不报错也没人读。
  另外 `/etc/config/ntp`、`/etc/config/timeserver` 这两个文件并不存在。
- **解法**：读 `uciByType(values,'timeserver')[0]` 的 `uciList(section,'server')`；
  写入必须用**数组**形态（`uciSet` 会把数组 stringify 成标量，走 ubus 原样传数组），
  提交/回滚按段分组。
- **验证**：设置一个 NTP 地址保存后重新进页面，值还在；`uci show system | grep ntp`。

## 11. 静态路由的 mask 有两种上报形态，别用 `32 - mask` 猜

- **现象**：静态路由的「生效状态」匹配不上；/24 被拼成 /8。
- **根因**：`network route` 的应答里 `mask` 可能是点分 netmask（`255.255.255.0`），
  接口 dump 里是前缀长度（`24`）。原代码 `32 - mask` 对前缀长度是错的，对点分串则是 NaN。
- **解法**：统一走 `routeTargetCidr()`：已带 `/` 原样返回；点分串用 `maskToPrefix()`；
  数字按前缀用（0..32 之外不拼）。两条取数路径共用同一函数。
- **验证**：构造 /24 与 /8 两条静态路由，对照 `ip route` 的输出。

## 12. 门禁脚本用 `✓` / `✗` 打结论，GBK 控制台下把自己判成失败 【通用】

- **现象**：Windows 中文控制台（cp936）跑 `python -I tools/check-docs.py`，最后一行
  `print(f"✓ …")` 抛 `UnicodeEncodeError: 'gbk' codec can't encode character '\u2713'`，
  脚本以**退出码 1** 结束 —— 检查其实全过，门禁却报红。CI 是 UTF-8，看不到，能长期潜伏。
- **根因**：`✓` U+2713 / `✗` U+2717 / `⚠` U+26A0 不在 cp936 码表，`sys.stdout` 在这个环境里
  就是 `gbk`；`python -I` 会把 `PYTHONIOENCODING` / `PYTHONUTF8` 一起忽略，所以「设个环境变量」
  不是解法 —— 必须改脚本。
- **解法**：结论行只用 ASCII（`[OK]` / `[FAIL]` / `[!]`）；入口再加
  `if hasattr(sys.stdout, "reconfigure"): sys.stdout.reconfigure(errors="replace")`，
  非 GBK 字符降级成 `?` 而不是抛异常。同一问题首次记录见 ModelBus 仓「踩坑总汇」第 36 节（跨仓引用，非本仓路径）。
- **验证**：`python -I tools/check-docs.py` → `[OK] …`、退出码 0；反证：把 `✓` 改回原样，
  同一命令退出码 1 并抛 `UnicodeEncodeError`。

## 13. 轮询在组件卸载后还在发请求，失败时按固定间隔死循环 【前端】

- **现象**：从仪表盘切到别的页，路由器侧仍能看到每 5 秒一次的状态轮询；路由器变慢或刚重启时，
  前端每 5 秒把 7 个 ubus 调用再打一遍，页面卡在「检查路由器连接」，负载越滚越高。
- **根因**：旧的 `usePolling` 用 `setInterval` 起循环，`onUnmounted` 只清了刷新按钮的状态，既没清
  定时器，也没取消已经发出去的请求；失败轮次与成功轮次用同一个间隔，等于把「路由器已经很难受」
  翻译成「再快一点打它」。`ShellCrashView` 的 3 秒状态轮询另有一条自己排的定时器，切页后同样继续跑。
- **解法**：`src/composables/usePolling.ts` 改成单定时器链 —— 每轮结束才排下一轮，`schedule()` 用
  `timer !== undefined` 保证只有一个 timeout 活着；失败按 `interval × 2^n`（封顶 60 秒）退避，成功一轮
  立刻回到原间隔；`onUnmounted` 置 `disposed`、清定时器并 `controller.abort()`，任务通过
  `PollContext.signal` 把取消传进 `timedFetch`（取消不报成超时）；`ShellCrashView` 的轮询改代际计数，
  切页或新 action 都会让旧循环自行结束。
- **验证**：`.work/tscheck/probe-polling.mjs` 真跑 → `{"beforeUnmount":4,"afterUnmount":4,"callsAfterUnmount":0,
  "failingRounds":3,"failuresSeen":3}`，退出码 0。
- **现状（已全量接入）**：全部 11 个 `usePolling` 调用点都接收 `PollContext.signal` 并透传到底层请求
  （`ubusCall` / `cgiGet` / `runSystemOp` / `runShellCrashAction` / `api.*`），`onUnmounted` 的 `controller.abort()`
  对在途请求真正生效；`OperationsView` 的具名函数 `loadAll` 也接收 `PollContext` 并把 signal 传给内部
  `fetchServices` / `fetchProcesses` 等。`_archive/FirewallView` 同步接入。退避与 `disposed` 保持原样。

## 14. 配置值被拼进 `sed` 正则，键名也没校验 【shell】

- **现象**：`deploy/modern-shellcrash` 的 `cfg_get` 在某些配置值上返回错误结果或空值。
- **根因**：旧实现把「键名 + 配置值」一起拼进 `sed` 表达式，配置值里的 `.` `*` `[` `\` 会被当成正则
  元字符；同时每读一个键都要额外起一个 `head` 子进程。
- **解法**：键名先过白名单 `case "$1" in '' | *[!A-Za-z0-9_]*) return 0 ;; esac`，再用
  `CFG_KEY="$1=" awk 'index($0, ENVIRON["CFG_KEY"]) == 1 { print substr($0, length(ENVIRON["CFG_KEY"]) + 1); exit }'`
  做字面前缀匹配（键经 `ENVIRON` 传入，不经 `-v` 的转义层），值不再进任何正则，`head` 一并去掉。
  代价：将来若要读带 `.` 或 `-` 的键，必须先扩白名单，否则静默返回空值（表现是「配置读不到」）。
- **验证**：`.work/t-console-shell.sh` 对照新旧实现 —— `cfg_get` 五项、`autostart_enabled` 四场景、
  `action_subs` 三个 id 结果完全一致；注入用例 `key='.*'` 旧实现返回 `<ali as>`、新实现返回 `<>`。
