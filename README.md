# DeepSeekFloat

> 把 DeepSeek 的余额和用量，放在macOS桌面上一直看得见。
>
> 输入 API Key 看余额；再补一个平台令牌，就能看到 token 用量、缓存命中率和分模型明细。

![macOS](https://img.shields.io/badge/macOS-14%2B-blue?style=flat-square)
![Apple Silicon](https://img.shields.io/badge/arch-arm64-lightgrey?style=flat-square)
![Swift](https://img.shields.io/badge/Swift-6.1-orange?style=flat-square)
[![CI](https://github.com/CasomTheseus/deepseek-float/actions/workflows/ci.yml/badge.svg)](https://github.com/CasomTheseus/deepseek-float/actions/workflows/ci.yml)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

DeepSeekFloat 由两块组成：一个无边框悬浮面板，显示余额、缓存命中和用量趋势；一个菜单栏图标，
常驻余额并收纳显隐、刷新、设置、置顶、开机自启。全部是原生 Swift，约 6000 行，
不需要完整 Xcode，Xcode Command Line Tools 就能编译。

[安装](#安装与平台状态) · [配置](#配置) · [常见问题](#常见问题) · [命令行](#命令行与调试) · [视觉细节清单](docs/视觉细节候选清单.md)

## 你可以做什么

| 能力 | 内容 |
| --- | --- |
| 余额 | 总额、充值 / 赠送拆分、可用状态、按当前速率估算的可用天数 |
| 峰谷时段 | 按北京时间判定，带切换倒计时；收起态在余额右边显示红「峰」绿「谷」 |
| 余额走势 | 24 小时余额曲线，末端一个呼吸光点；采样跨度直接标在标签上 |
| 缓存命中 | 双同心环（外环命中率、内环输出占比）、三段构成条、请求次数、分级徽章 |
| 用量趋势 | 今日 / 24 小时 / 7 天 / 30 天 / 本月 / 90 天，柱状悬停十字线、峰值日期与热力图 |
| 分模型 | 每个模型的 token、费用，以及每百万 token 平均费用 |
| 闲置淡出 | 仅收起态：指针离开一段时间后变淡并鼠标穿透，点左上角波浪图标恢复 |
| 低余额提醒 | 面板呼吸红边加一声提示音，不走系统通知（原因见常见问题） |
| 菜单栏 | 常驻余额；点开可显隐、刷新、设置、置顶、开机自启、退出 |

用量和费用有两个来源，口径不一样：平台接口是账户全量、带真实金额；本机 DSH 日志只覆盖这台机器
发出的请求、没有金额。哪个都能用，但数字不能混着看，所以做成了显式选择。消耗速率是余额随时间的
下滑采样，跨重启保留最近 24 小时，属于估算，不是账单。

## 快速开始

需要 macOS 14 以上、Apple Silicon，以及 Xcode Command Line Tools。

```sh
git clone https://github.com/CasomTheseus/deepseek-float.git
cd deepseek-float
./build.sh install
```

1. 装完会自动启动，面板出现在屏幕右上角，菜单栏同时多一个余额。
2. 点面板右上角齿轮，第 ① 栏粘贴 `sk-` API Key，点「保存并测试」。
3. 想要用量数据，第 ② 栏选一个来源（默认「平台令牌」），按下面「配置」填。

`install` 会编译、装到 `/Applications`、然后启动。其它子命令：

```sh
./build.sh run          # 从 build/ 直接跑，不安装
./build.sh status       # 安装、运行、开机自启、凭据状态
./build.sh uninstall    # 卸载；加 --purge 连凭据和偏好一起删
./build.sh test         # 174 项断言
```

必须装到 `/Applications`。开机自启走 `SMAppService`，只认登记过的 bundle，
从 `build/` 里跑会报「系统找不到该 App」。

> 凭据存在 `~/Library/Application Support/DeepSeekFloat/credentials.json`，目录 0700、文件 0600。
> 没有任何遥测，只连 `api.deepseek.com` 和 `platform.deepseek.com`，外加可选的本机 DSH 日志。

## 安装与平台状态

| 项目 | 状态 |
| --- | --- |
| macOS 14 及以上 | 支持，本机 macOS 26.3 实测 |
| macOS 13 及更早 | 不支持。用了 `contentTransition(.numericText())`、`KeyframeAnimator` 这些 14 才有的动效 API |
| Apple Silicon | 支持 |
| Intel | 不支持。改 `build.sh` 里的 `SDK_TARGET` 为 `x86_64-apple-macos14.0` 可自行编译，我没测过 |
| macOS 26 的 Liquid Glass | 用不了。CommandLineTools 带的 SDK 是 15.5，没有相关符号，要装完整 Xcode 26 |
| CI 与打包 | GitHub Actions 自动构建、测试并上传 ZIP；推送 `v*` 标签可创建 Release |
| 签名分发 | 仍是 ad-hoc 签名，尚未配置 Developer ID、公证或 Homebrew |
| 系统通知 | 拿不到权限，见常见问题 |
| 开机自启 | 支持，前提是装到 `/Applications` |

## 配置

### API Key

在 platform.deepseek.com 建一个 `sk-` Key，设置页第 ① 栏粘贴，点「保存并测试」。

不想手输的话，「从 DSH 导入」会读本机 `~/.dsh/.credentials.yaml` 里已有的 Key，只读不写回。

### 用量来源

设置页第 ② 栏，三选一：

| 来源 | 范围 | 金额 | 需要令牌 |
| --- | --- | --- | --- |
| 平台令牌 | 账户全量，官方账单口径 | 有 | 要 `userToken` |
| DSH 本地日志 | 本机 DSH 全部会话，不按 Key 过滤 | 无 | 不要 |
| 不显示 | 只看余额 | — | 不要 |

当前来源会标在缓存卡和分模型卡右上角，比如「本机 DSH 全会话 · 今日」，底栏徽章也会跟着变成「日志」。

**平台令牌**：登录 platform.deepseek.com/usage，F12 控制台执行
`JSON.parse(localStorage.getItem('userToken')).value`，把结果粘过来。
整串 `{"value":"…","expireAt":…}` 直接粘也行，会自动剥壳并保存到期时间。
设置页会显示预计到期时间；到期后暂停平台用量请求，提示重新获取。

它是网页登录态，等价于账户读权限，别在公用电脑上用。

另外它是**账户**作用域。如果你用的 Key 是别人给的、自己登录的是另一个账户，这个来源给出的用量
跟那把 Key 没关系。这种就用下面那个。

**DSH 本地日志**：读 `~/.dsh/sessions` 下的全部会话日志，按请求统计本机 DSH 的用量。
不需要令牌，也不上传。需要 `brew install zstd`（系统不带 zstd，SDK 里也没有 libzstd）。

只覆盖 DSH 的流量。同一把 Key 在手机或其他客户端的调用不在这份日志里。
日志没有可靠的 Key 标识，因此不按 API Key 过滤；本机历史上换过 Key 时，旧 Key 的会话也会计入。

字段含义是验出来的，不是猜的。对全部真实记录跑

```
totalTokens == inputTokens + cacheReadTokens + outputTokens
```

都成立，所以 `cacheReadTokens` 是命中、`inputTokens` 是未命中、`outputTokens` 是输出。
压缩摘要这类调用没有模型归属，单独显示成「压缩摘要」。这条恒等式也写进了断言，
DSH 的日志格式将来变了会立刻暴露。

## 截图

截图来自 `--demo` 的示例数据（「本地日志来源」那张用 `--localsrc`），面板里的余额、用量、模型
都是合成的，没有使用真实凭据或真实账单。设置页那张是实时抓帧而不是离屏渲染，因为
`ImageRenderer` 画不出 AppKit 控件，Picker 和输入框会被画成 🚫。

| 展开态 | 收起态 |
| --- | --- |
| ![展开](docs/screenshot-overview.png) | ![收起](docs/screenshot-compact.png) |

| 设置页 | 没配置凭据时 |
| --- | --- |
| ![设置](docs/screenshot-settings.png) | ![引导](docs/screenshot-onboarding.png) |

| 高峰时段 | 空闲时段 |
| --- | --- |
| ![峰](docs/tag-peak.png) | ![谷](docs/tag-offpeak.png) |

用「DSH 本地日志」做来源时，消耗那一栏是「不提供」，模型里会多一条「压缩摘要」：

![本地日志来源](docs/screenshot-local-source.png)

## 常见问题

### 为什么 API Key 查不到缓存命中和用量？

不是配置问题，是接口设计。余额接口认 `sk-` Key，用量接口认网页登录态 `userToken`，
拿 Key 去调用量接口稳定返回 `40003 invalid token`。

另外两个同生态的实现（[dsh-usage](https://github.com/Huasecc/dsh-usage)、
[dsh-deepseek-usage](https://github.com/AzureHalcyon/dsh-deepseek-usage)）踩的是同一个坑，
结论一样。

这个接口没公开，DeepSeek 随时可能改。解析器是按语义递归抓的，配了夹具测试，
形状微调不会直接把面板打空；但路径和字段名一起大改还是得跟着改。

### 为什么「消耗」显示「不提供」？

因为当前来源是「DSH 本地日志」，那份日志里只有 token 数，没有金额。

本来可以按官方价目乘一下算出来，但价目会变，而且按峰谷分档算出来的数字会显得比实际精确。
「命中率 + token 数」是日志里的一手事实，不需要任何假设，所以这里不给估值。
要看真实金额就切到「平台令牌」。

### 缓存命中率怎么算？还有哪些容易算错的地方？

- 命中率 = 命中 ÷ (命中 + 未命中)，只算输入侧。DeepSeek 的命中价和未命中价差一个数量级，
  这个比例比总 token 更能说明钱花得值不值
- 月度接口里 `total` 是全月总账、`days` 是同一批数据按天切的明细，相加会翻倍
- 费用接口的 `usage` 数组里混着 `REQUEST`（次数），算金额时得排除
- 平台按 UTC 切日，所以「今日」走带 `start/end/tz` 的窗口接口，
  否则 GMT+8 的 0 点到 8 点会被算进昨天
- 每百万 token 平均费用 = 实际费用 ÷ 实际 token × 100 万，从账单反推，不假设单价

### 为什么系统通知拿不到权限？

ad-hoc 签名的限制，不是配置问题。几个证据：

- App 内自报「通知权限：被拒绝」，但 `add()` 不报错，属于静默失败
- 本 App 的 bundle id 在 `com.apple.ncprefs.plist` 里根本没有记录，
  所以「系统设置 → 通知」里不会列出来，手动也打不开
- 换一个全新的 bundle id 重新 ad-hoc 签名安装，一样被拒

要真修好只能给 App 一个 Apple 签发的证书，本机自用不值得。

所以低余额提醒改成了不需要权限的通道：面板呼吸红边（琥珀色偏低，红色耗尽）加一声提示音。
窗口本来就常驻可见，比一条容易被错过的横幅可靠。

### 关掉「窗口永远置顶」之后窗口找不到了？

这是「不置顶」的定义，不是 bug。它会掉到别的窗口后面，包括全屏应用。

找回来：菜单栏 →「设置…」，或者点两次「显示 / 隐藏悬浮窗」。

切换时是主动 `orderBack` 把窗口送下去的。不这么做的话，这个 accessory app 的非激活面板
在别的 App 激活时并不会自动落到后面，`level = normal` 时它依旧压在整屏 Safari 上面，
等于开关没效果。这点专门测过。

### 窗口为什么自己变淡了？还点不到？

指针离开面板、闲置满设定时间后，面板会淡到设定的透明度，同时开启鼠标穿透，点击直接落到底下的窗口。

恢复办法只有一个：**点左上角的波浪图标**。淡出期间只有那一小块还接得住鼠标，其余位置全部穿透；
指针扫过面板也不会把它唤醒。

这是有意这么做的。最早一版是「指针移回面板就恢复」，结果是为了点下面的窗口，指针必须先经过面板，
可一经过就恢复，点击又被面板抢走，穿透等于没做。

**只在小窗（收起）形态生效**。展开、设置页打开、低余额告警期间都不会淡出——展开意味着你在看细节，
这时候淡掉只会把字弄糊。

设置页「外观与刷新」里可以关掉，或改等待时间和淡出透明度。

### 消耗速率和「可用天数」是怎么来的？

来自余额随时间的下滑采样，不是账单。App 每次刷新记一个采样点，只保留最近 24 小时，
存在 `~/Library/Application Support/DeepSeekFloat/balance-history.json`（0600），
所以重启之后不用重新积累。

采样跨度不足 30 分钟时只当参考，界面会标「样本偏少」；连两个点都还没有时显示「采样中…」，
而不是硬给一个数字。速率始终使用完整的 24 小时原始采样，累加每段实际下降金额；
充值跳升不计消耗，也不会抹掉同一窗口内充值前后的消耗。
只有曲线绘图会抽样到最多 500 点，每桶保留首尾、最高和最低点，避免尖峰或充值被抹掉。
曲线横轴按真实时间间隔布局，刷新不均匀的时段不会被拉成等距。

### 为什么不用钥匙串存凭据？

因为 ad-hoc 签名每次重新编译 cdhash 都会变，钥匙串 ACL 会把新构建当成陌生程序，
反复弹窗甚至拒绝读取。凭据改成 0600 的普通文件，设置页有清除按钮。

### 峰谷时段什么时候会看错？

峰谷按官方定义判定：北京时间周一到周五 9:00–12:00、14:00–18:00 是高峰，其余时段空闲，
空闲价是高峰价的一半。跟本机时区无关。

已知的近似是中国法定节假日。离线没法可靠判断，所以节假日当天会被显示成高峰。
错得偏保守，不会让你误以为便宜。

### 有哪些没做的？

- 只读不写，没有预算硬闸，也不会自动充值
- 同时只允许一个实例，重复启动会自己退出
- 没有 Developer ID 签名、公证和 Homebrew；Release 工作流生成的是 ad-hoc 签名包

## 命令行与调试

```sh
APP=build/DeepSeekFloat.app/Contents/MacOS/DeepSeekFloat

DSF_API_KEY=sk-xxx $APP --selftest    # 联网自检两条通路，不打印密钥
$APP --parsetest                      # 174 项断言
$APP --logtest                        # 读真实 DSH 日志打汇总

$APP --render out.png [--settings] [--collapsed] [--empty] [--daily]
                      [--bars|--heat] [--low] [--peak|--offpeak] [--localsrc]

kill -HUP $(pgrep -x DeepSeekFloat)    # 触发一次刷新
kill -USR1 $(pgrep -x DeepSeekFloat)   # 抓动画 0.10 / 0.45 / 1.10 秒三帧
kill -USR2 $(pgrep -x DeepSeekFloat)   # 让 App 自己发一条测试通知
kill -WINCH $(pgrep -x DeepSeekFloat)  # 切一次置顶，结果写 /tmp/dsf-top-report.txt
```

`--demo` 用示例数据跑界面，不联网也不读真实凭据。加 `--bars` / `--heat` 可指定图表；
加 `--peak` 或 `--offpeak` 能强制显示另一种价签，不然红「峰」得等到工作日 9 点。

环境变量也能给凭据：`DEEPSEEK_API_KEY` / `DSF_API_KEY`，`DEEPSEEK_USER_TOKEN` / `DSF_USER_TOKEN`。
界面保存的值优先。

这些信号入口是为了绕开两个问题。一是余额气泡只活 1.9 秒，真实扣费又是分钟级的，干等等不到。
二是本机没有屏幕录制权限，`screencapture` 直接报 `could not create image from display`，
`ImageRenderer` 只能出静态首帧。所以 `LiveCapture` 直接渲染自己的视图层级，不需要任何授权。

## 参考与致谢

没 fork 任何仓库。接口约定是从这几个实现里交叉验出来的：

- [KAPAIJUN/deepseek-usage-monitor](https://github.com/KAPAIJUN/deepseek-usage-monitor) —
  同样是 Swift + CommandLineTools 的菜单栏挂件，验证了工具链可行
- [Huasecc/dsh-usage](https://github.com/Huasecc/dsh-usage) —
  `usage/by_api_key/*` 的窗口接口和 WAF 请求头
- [AzureHalcyon/dsh-deepseek-usage](https://github.com/AzureHalcyon/dsh-deepseek-usage) —
  `total`/`days` 和 `REQUEST` 的处理，还有 `usage/export` 的 CSV 列名

想要菜单栏版或者网页内面板，上面几个可以直接用。

## 开发

```
DeepSeekFloat/
├── build.sh                         编译 / 运行 / 安装 / 打包 / 图标 / 测试
├── Resources/Info.plist             LSUIElement=true
├── Resources/AppIcon.icns           ./build.sh icon 生成
├── Sources/
│   ├── AppMain.swift                入口和各个 -- 子命令
│   ├── AppDelegate.swift            装配、信号入口
│   ├── AppModel.swift               状态、刷新调度、速率估算
│   ├── DeepSeekAPI.swift            两个域名、两条通路
│   ├── JSONValue.swift              容错解析
│   ├── DSHLogSource.swift           DSH 会话日志，用量来源之一
│   ├── CredentialStore.swift        0600 凭据文件
│   ├── FloatingPanelController.swift  面板、自适应高度、拖拽热区
│   ├── StatusItemController.swift   菜单栏
│   ├── Notifier.swift / LaunchAtLogin.swift
│   ├── Models.swift                 数据模型
│   ├── PeakSchedule.swift           峰谷判定
│   ├── BalanceTrend.swift           余额采样：留存、速率、曲线点映射
│   ├── VisualEffects.swift          噪点、余额气泡、对勾
│   ├── ParserTests.swift            夹具测试
│   ├── SelfTest.swift               联网自检
│   └── Views/
├── Tools/IconGen.swift              纯代码画图标
├── Tools/WindowProbe.swift          窗口几何探针
├── Tools/CropImage.swift            裁剪抓帧
├── Tools/CursorProbe.swift          查询 / 移动指针，验收位置相关交互
└── docs/
```

几个实现上的坑：

- 内容高度通过 `reportHeight` 上报给 `NSPanel`，窗口自适应时保持顶边不动
- `ImageRenderer` 画不了 `ScrollView` 和 `NSViewRepresentable`，会成 🚫，
  所以视图里有个 `\.snapshotMode` 开关走等价路径
- 预览和渲染模式不写 `UserDefaults`，否则 `--render --collapsed` 会把真实配置改成收起

界面里那些微交互（气泡、数字滚动、双环、热力图）列在
[docs/视觉细节候选清单.md](docs/视觉细节候选清单.md)，里面还有没做的 13 条。

## License

MIT

## 更新日志

### v1.6.1 · 2026-11-10

统计口径与离线测试更新：

- DSH 本地日志明确标注为「本机 DSH 全会话」，不再声称只统计当前 Key；设置页说明换 Key 后也会累计旧会话
- 速率计算始终使用完整原始采样，只有绘图抽样；抽样按桶保留首尾与最高 / 最低点
- `DeepSeekAPI` 支持注入测试 `URLSession`，新增伪 URL 离线测试，覆盖请求头、路径回退、40003、WAF、429、5xx、超时和取消

断言 154 → 174。未改动签名、公证和分发配置。

### v1.6.0 · 2026-11-07

稳定性与数据可信度更新：

- 余额与用量并行刷新；来源、范围或凭据变化会取消旧任务，并用 generation 阻止旧响应覆盖新数据
- 429 读取 `Retry-After`，网络错误、WAF 与 5xx 采用带随机抖动的指数退避，最长 5 分钟
- 24 小时余额历史超限时改为全窗口均匀抽样；充值不再抹掉消耗估算，曲线横轴使用真实时间戳
- DSH 日志改为异步逐行读取，不再把整个解压文件载入内存；文件缓存限制为 25 万条记录
- 保存并显示平台令牌到期时间，到期后停止无效请求
- 柱状图增加悬停十字线与明细浮层，趋势图峰值带日期，刷新支持 `⌘R`
- 新增 GitHub Actions 构建、测试、ZIP 产物和标签 Release 工作流

断言 125 → 154，新增退避、令牌解析、24 小时抽样、充值分段、非均匀时间轴，
以及旧请求延迟成功 / 失败时不得覆盖新来源的异步回归测试。

### v1.5.1 · 2026-11-02

修复：闲置淡出只在小窗（收起）形态生效。

之前不分形态，展开着看详情时也会到点淡掉，等于读到一半把字弄糊。展开态是「我要看细节」的
明确信号，不该被当成「闲置」。现在展开、设置页打开、低余额告警三种情况都不淡出；
已经淡出的会被拉回来。

断言 122 → 125，新增「展开态 → 不淡出」「展开态 + 闲置很久 → 仍不淡出」
「已淡出 + 切到展开 → 恢复」。

### v1.5 · 2026-11-02

余额采样持久化，并在余额卡底下画出 24 小时走势。

之前采样只存在内存里，重启即清零。结果是刚启动三分钟就会用一个极小的样本算出
「消耗速率」和「可用天数」，界面上却看不出样本有多小 —— 这两个数字在重启后是不可信的。
现在：

- 采样存到 `balance-history.json`（0600），启动时读回并按 24 小时 / 500 点裁剪
- 余额卡底部一条曲线，Catmull-Rom 平滑 + 渐变填充，末端一个呼吸光点
- 曲线纵轴按实际 min/max 自适应，但设了噪声下限：差价低于均值的 0.4% 时按比例压向中线。
  否则两分钟里 ¥0.03 的抖动会被放大成一条悬崖，看上去像余额在暴跌
- 采样跨度直接写在标签里（如「采样 6.0 小时」）；不足 30 分钟标「样本偏少」；
  连两个点都没有时显示「采样中…」，不再空着一块让人猜
- 走势计算抽成 `BalanceTrend` 纯函数，18 条断言覆盖裁剪、排序、速率、可靠性阈值、
  曲线点映射的边界（单点、等值序列、空数组、噪声压平），以及落盘编解码往返

预览和渲染模式不写盘，避免示例数据污染真实历史。

### v1.4 · 2026-10-24

闲置淡出：指针离开面板、闲置满设定时间后，窗口淡到设定的透明度，同时打开
`ignoresMouseEvents`，点击直接落到底下的窗口。

恢复入口只有一个：**点左上角的波浪图标**。淡出期间只有那一小块接得住鼠标，其余位置全部穿透，
指针扫过面板也不会把它唤醒。

这个「只有图标能唤醒」是被逼出来的。最初写的是「指针移回面板就恢复」，结果为了点下面的窗口，
指针必须先经过面板 —— 一经过就恢复，恢复后的面板又把点击抢走，穿透等于没做。所以：

- 波浪图标从拖拽热区里挪出来独立成按钮。原来它在 `WindowDragHandle` 的 ZStack 里面，
  点击会被拖拽视图吃掉
- 窗口是否收鼠标事件，只取决于指针在不在图标矩形内。图标矩形由 SwiftUI 用
  `GeometryReader` + `PreferenceKey` 上报实际布局位置，不写死坐标；拿不到时兜底到左上角一小块
- 恢复靠轮询 `NSEvent.mouseLocation`（全局属性，不需要任何权限）。没有用 tracking area——
  淡出后窗口收不到 `mouseEntered`，那条路走不通
- 只在收起形态生效。展开时说明你在看细节，这时候淡掉只会把字弄糊

判定是 `IdleFadePhase` / `IdleFadeAction` 状态机，配 15 条断言。其中一条专门锁住上面那个 bug：
已淡出 + 指针扫过面板 → 必须 stay，不能 restore。

设置页开着或低余额告警期间不淡出：前者会看不清，后者等于把唯一的提醒通道关掉。
等待时间、淡出透明度、总开关都在「外观与刷新」里。

验收：淡出后把指针移到面板中心，报告零新增记录；移到图标矩形才出现放行记录且
`ignoresMouse=false`。报告里还记了图标那一点命中的 NSView 类名，确认是 `NSHostingView`
而不是 `HandleView`，说明拖拽热区确实让开了。

另外本来想用合成点击验证穿透，但终端没有辅助功能授权（`AXIsProcessTrusted = false`），
事件投递不出去。改用 `NSWindow.windowNumber(at:belowWindowWithWindowNumber:)` 问窗口服务器
「这个点上最上层可接收鼠标事件的窗口是谁」：淡出时返回别的窗口，不需要任何授权就能判定。

### v1.3 · 2026-10-21

用量来源改成三选一：平台令牌 / DSH 本地日志 / 不显示。

平台用量接口认的是网页登录态，属于账户作用域。别人给的 Key 配上你自己的账户，
那个接口返回的数字跟这把 Key 没关系，但两块数字并排摆着，看着像一套。
加本地日志源之后，这种情况可以直接读 `~/.dsh/sessions`，不需要账户级凭据。

日志字段的含义是对全部真实记录验出来的，也写进了断言。日志里没有金额，所以不做估算。

顺带修的：

- 分桶没补空桶，稀疏数据会让平均步长失真，热力图据此判断小时 / 天会判错。现在按日历铺满
- 示例数据的来源赋值顺序错了，`usageSource` 的 didSet 会清空 `usage`，放在造数据之后会把数据清掉
- 压缩摘要带 usage 但没有模型归属，单独标成「压缩摘要」而不是「未知模型」

新增 `--logtest`、`--localsrc`、`--settings`。

### v1.2 · 2026-10-21

柱状图加了逐根生长：切时间范围或首次显示时，每根柱子错开 18ms 从 0 长到目标高度，
90 天那种 84 根的把延迟封顶在 0.45 秒。

构成条流光其实 v1.0 就写进 `CompositionBar` 了，但一直没验收也没从待办里划掉，这次补了抓帧验证。

修了 demo 实例强制 `chartMode = .heat` 的问题，它一覆盖，示例数据就进不去柱状图。
新增 `Tools/CropImage.swift` 和 `kill -INFO` 柱状图探针。

### v1.1 · 2026-10-21

收起态余额右边加了峰谷单字价签，红「峰」绿「谷」，字号和金额一样大。
展开态「时段」那一项也改成同一套颜色。

修了重装后开机自启失效的问题：ad-hoc 签名每次编译 cdhash 都会变，
`SMAppService` 的注册会掉，现在 `install` 会记住原状态并在装完恢复。

### v1.0 · 2026-10-07

第一版。余额、缓存命中、趋势、分模型，两条凭据通路，无边框面板，菜单栏常驻，
开机自启，76 项断言起步。
