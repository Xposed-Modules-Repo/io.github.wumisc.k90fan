# 旋风管家 · K90 至尊版专用风扇控制

REDMI K90 至尊版（`warsaw`）自用风扇控制小工具。混合形态：**Root 守护进程直控 + LSPosed 可选兜底**，策略核心是「按机身温度自动选档」。

| 项目 | 说明 |
|---|---|
| 适用机型 | REDMI K90 至尊版（`warsaw` / `M332BF`），HyperOS 4 / Android 17 |
| 形态 | Root App（主功能）+ 可选 LSPosed 模块（同一 APK，libxposed API 102） |
| 当前版本 | 1.10.2（versionCode 49） |
| 包名 | `io.github.wumisc.k90fan` |
| 最低系统 | Android 13（minSdk 33 / compileSdk 37） |

> **不装 LSPosed 也能完整使用核心调速功能**；LSPosed 半边只是兜底，拦截系统对原厂风扇档位的改写。

## 功能

- **Root 守护进程直控**：POSIX sh 守护脚本每 2 秒运行，直接写 `/sys/devices/platform/soc/soc:xiaomi_fan/pwm_duty`（0–99 连续占空比），不加载 so、不依赖内核模块，也不挑内核。
- **智能温控曲线**：按 SoC / 机身 / 电池复合温度（机身加权）线性插值，带趋势预测、回差、驻留防抖与过温保护；曲线与过温阈值可调。
- **游戏模式**：前台游戏或小窗游戏自动触发（内置约 50 个高置信游戏包名 + 腾讯/网易/米哈游/鹰角/库洛/Supercell 等大厂前缀 + 系统 GAME 分类 + 手动标记/排除），可选智能 / 恒温 / 自定义固定转速。
- **分应用档位**：给每个应用单独指定 0–4 档或跟随全局，亮屏命中即时生效；支持搜索、只看已配置、批量设档与清规则。
- **恒温巡航**：目标机身温度 PI 闭环。
- **桌面小部件（4×2）**：左侧全出血「老爷爷与小孙女」主图（浅色随月份切四季、深色切夜景回家），风车贴近木棍顶端并按转速旋转，右侧渐隐衔接深色信息区；右侧显示接管状态、实时转速、模式（智能/恒温/手动/关闭）、半透明玻璃三栏（模式/档位/游戏策略）与控制温度，底部 7 个胶囊快捷档位（智能/恒温/静谧/均衡/强冷/狂暴/关闭），点按卡片空白区接管/交还，右上角直达悬浮面板。
- **快捷入口**：控制中心磁贴（实时转速 / 动态风车图标）、桌面小部件、悬浮控制面板、长按应用快捷方式；支持常驻通知与日志开关。
- **首页 2D 动画插画（四季 + 深色回家）**：浅色模式按月份自动切换春樱、夏荫、秋枫、冬雪四套 2D 动画原画；深色模式切换为冬日傍晚老爷爷牵着小孙女回家的暖灯背影场景；四色折纸风车始终作为独立图层随转速旋转，并随风切换花瓣、落叶、飘雪与浮尘效果，眼睛固定闭眼笑。
- **LSPosed 可选兜底**：作用域 `com.miui.powerkeeper`、`com.android.settings`、`com.android.systemui`、`com.miui.securitycenter`（游戏加速）；拦截 `Settings.System.putIntForUser` 对 `cooling_fan_enable / fan_level / fan_mode` 的写入，仅在守护接管（`k90fan_governor=1`）时生效，防止温控与游戏加速改回档位。
- **系统设置页与 SystemUI 磁贴接管**：设置「散热风扇」页注入旋风管家接管开关、模式下拉框与打开 App 入口；系统原生风扇详情面板未接管时保留原厂选项并追加接管行，接管后替换为旋风管家接管开关与全部模式；通过受控 ContentProvider 桥接 App 进程。

## 安装

1. 在 SukiSU / KernelSU / Magisk 里给「旋风管家」授权 root。
2. 打开 App →「部署并启动」，会写入守护脚本、开机自启项并拉起守护进程。
3. 系统原生风扇设置页保持任意原厂模式即可，守护进程会覆盖占空比。
4. 可选：在 LSPosed 中启用「旋风管家」，作用域勾选**电量和性能、设置、系统界面、安全中心（游戏加速）**四项；更新后重启对应系统进程或重启手机生效。
5. 想常驻就保持「开机自启」开启；不想常驻就关闭接管或自启。

## 节点与转速口径

- 风扇节点：`/sys/devices/platform/soc/soc:xiaomi_fan/{pwm_duty,target_level,real_speed,duty_speed_map}`
- 本机内核 `real_speed` 驱动测速可能返回哨兵值（`speed detection is not ready`），此时界面显示标称/≈转速，不代表真实物理转速。
- 自定义转速上限依赖内核允许写 `pwm_duty`；只读时自动退回 `target_level` 档位控制。

## 已知边界

- 只在 REDMI K90 至尊版（HyperOS 4，powerkeeper 4.2.00）的节点布局上验证；换机型请先看诊断页节点自检。
- 麦克风让位靠 `dumpsys audio` 关键字判断，属实验功能，默认关闭。
- 游戏识别为内置库 + 大厂前缀 + 系统分类 + 手动覆盖，暂未运行时抓取第三方应用市场榜单。

## 致谢

- 酷安 @往不忆（warsaw 硬件节点与实测）、@晨钟酱（控制中心磁贴展示）、@Smartisan_Apple（参考实现）
- 参考模块：[warsaw-Fan-Control](https://modules.lsposed.org/module/io.github.sonnetoend.warsawfan/) 及酷安社区相关讨论

## 更新日志

最新版本更新日志见 [Releases](../../releases)，历史记录见 [CHANGELOG.md](CHANGELOG.md)。
