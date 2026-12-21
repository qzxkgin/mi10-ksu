# 小米 10 (umi) 刷入 KernelSU Next 全流程

> 目标：在 HyperOS 1.0 / Android 13 的小米 10 上，用第三方面具内核 **N0Kernel（KSUNext + SUSFS）** 替换掉已失效的 Magisk，获得可用的 root 环境。
>
> 文档版本：2026-11-13　｜　适用机型代号：`umi`　｜　难度：中等（需 fastboot + recovery 操作）

---

## 一、设备现状与目标

### 实测设备信息

| 项目 | 值 |
|---|---|
| 机型 / 代号 | Xiaomi Mi 10 / `umi`（骁龙 865 / SM8250） |
| 系统 | HyperOS 1.0（`V816.0.7.0.TJBCNXM`） |
| Android | 13（SDK 33），安全补丁 2024-03-01 |
| 内核 | `4.19.157-perf`（**非 GKI**，GKI 从 5.10 起） |
| 分区方案 | A-only（单槽，无 A/B 回滚） |
| Bootloader | 已解锁 |
| 屏幕 | 1080×2340 @ 440dpi |

### 当前 root 状态：已失效

- `Magisk Alpha`（`io.github.vvb2060.magisk`，版本 c3db2e36-alpha / code 30400）已安装但未生效
- 进程表里 **`magiskd` 和 `zygiskd` 都不存在** → 守护进程未运行
- App 内显示：`Magisk 当前：无法获取` / `Zygisk：否` / `Ramdisk：是`
- 连带后果：LSPosed、Hide My Applist 等全部模块不工作

**失效原因优先级（推测）**

1. HyperOS OTA 更新覆盖了 boot 分区（最可能）
2. magiskd 被杀 / SELinux 拒绝（重启可恢复）
3. 误点了 Magisk 的「完全卸载」

> 好消息：既然 `magiskd` 已经不在了，说明 boot 分区里没有活跃的 Magisk 修补。此时切到 KSU 反而更干净，**不需要先卸载 Magisk 内核层**。

### 为什么不能直接刷官方 KernelSU

KernelSU 官方只提供 GKI（5.10+）机型的通用 boot 镜像。你的内核是 **4.19，属于非 GKI**，必须使用「内核源码 + KSU 补丁」自行编译，或使用社区现成的成品内核。

**本项目选后者。**

---

## 二、方案选型

| 方案 | 是否需编译内核 | 难度 | 适配情况 | 结论 |
|---|---|---|---|---|
| **N0Kernel v16.5.2 v3** | 否 | 中 | HyperOS 1.0 / A13 明确在支持列表 | ✅ **首选** |
| 自编内核 + KSU patch | 是 | 高 | 完全可控，但要完整工具链 | 备选 |
| APatch（patch boot.img） | 否 | 中 | 可行，但 N0Kernel 明确不支持 APatch | 二选一，不混用 |

### 为什么选 N0Kernel

- 作者 N0Kernel（Emanuel），专为 Mi 10 / Mi 10 Pro 维护
- 已内置 **KSUNext + SUSFS**（SUSFS 用于对抗 Momo / Native Detector 类检测）
- 标注兼容 **A12–A15 全部 ROM**，HyperOS 1.0（A13）在范围内
- **v16.5.2 v2 起自动识别 MIUI/HyperOS，不再需要手动替换 `dtbo.img`**
  - 早期版本在 HyperOS 1.0 上用 recovery 刷会报 `dtbo is not installed`，此版本已修复
- 最新版 **v16.5.2 v3（2026/06/17）** 额外修复：
  - 充电状态检查导致的 RCU stall（随机重启）
  - Windows 下的 USB 网络共享

**版本红线：必须用 v16.5.2 v2 或更高，不要用更早的版本。**

### 参考链接

- XDA 主帖：<https://xdaforums.com/t/kernel-aosp-miui-hos-ksunext-susfs-n0kernel-for-mi-10-umi-mi-10-pro-cmi-a12-a16-2026-06-17.4708910/>
- 镜像站：<https://mi.fiime.cn/kernel/683.html>
- 下载（SourceForge）：<https://sourceforge.net/projects/jh-mi10/files/umi-cmi/N0Kernel/>
- 内核源码：`kernel_xiaomi_sm8250_n0kernel`
- KSU Next Manager：<https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v1.1.1>
- SUSFS 模块：<https://github.com/sidex15/susfs4ksu-module/releases>
- 非 GKI 集成官方文档：<https://kernelsu-next.github.io/webpage/pages/how-to-integrate-for-non-gki.html>

---

## 三、总体流程

```
阶段 0  准备素材（固件提取 boot.img / vbmeta.img、下载内核 zip、TWRP、APK）
   ↓
阶段 1  清理 Magisk 残留（只卸 App）
   ↓
阶段 2  fastboot 刷 TWRP → recovery 刷 N0Kernel zip
   ↓
阶段 3  装 KSU Next Manager → 刷 SUSFS / task_profiles 模块
   ↓
阶段 4  用检测工具验证 root 与隐藏效果
   ↓
阶段 5  迁移 LSPosed 生态（ZygiskNext）
```

---

## 四、阶段 0：准备素材

### 4.1 建立工作目录

```
Mi10-KSU\
├─ firmware\        # 原厂固件（payload.bin）
├─ stock\           # 提取出的 boot.img / vbmeta.img（救砖命根子）
├─ kernel\          # N0Kernel zip
├─ tools\           # payload-dumper-go、adb、fastboot
└─ apk\             # KSU Manager、SUSFS、ZygiskNext、LSPosed
```

### 4.2 提取原厂 boot.img 与 vbmeta.img【最关键】

> ⚠️ 这是整个流程里**唯一不能省**的一步。Mi 10 是 A-only 单分区，没有 A/B 槽可以回滚，卡屏后唯一的恢复手段就是刷回原厂 boot.img。

**第一步：下载对应固件包**

- 来源：<https://xiaomifirmwareupdater.com/> 或 miuirom.org
- **必须精确匹配 `umi` + `V816.0.7.0.TJBCNXM`**
- 版本错了会导致 dtb / vendor 不匹配 → 黑屏、WiFi / 指纹 / 相机失效

**第二步：提取分区镜像**

下载 [`payload-dumper-go`](https://github.com/ssut/payload-dumper-go/releases)，解压固件包后执行：

```bash
payload-dumper-go -p boot,vbmeta -o ./stock payload.bin
```

预期得到：

```
stock/boot.img      # 原厂内核（救砖用）
stock/vbmeta.img    # AVB 校验元数据
```

**第三步：异地备份**

把 `stock/` 整个目录再复制一份到 U 盘 / 移动硬盘 / 云盘。**不要只留在同一台电脑上。**

### 4.3 下载内核与配套

| 文件 | 来源 | 说明 |
|---|---|---|
| N0Kernel v16.5.2 v3 zip | SourceForge `umi-cmi/N0Kernel/` | 文件名带 `KSUNextSUSFS` 前缀的那个 |
| KSU Next Manager v1.1.1 | GitHub KernelSU-Next | APK，装到手机 |
| SUSFS 模块 | sidex15/susfs4ksu-module | zip，在 Manager 里刷 |
| task_profiles 模块 | SourceForge `umi-cmi/N0Kernel/` | A11–A15 用这个版本，Uclamp 调度整合 |
| ZygiskNext | 如需跑 LSPosed | zip，在 Manager 里刷 |

### 4.4 准备 TWRP

umi 是 A-only 分区、recovery 分区独立，需要一份能用的 TWRP 3.7.x（umi 版）。

刷机只写 boot 分区，不碰 /data，**所以 TWRP 即使解不开 HyperOS 的 FBE 加密也不影响刷机**。

### 4.5 数据备份

虽然刷内核理论上不动 /data，但仍然建议：

- 微信 / QQ 聊天记录单独导出
- 照片视频备份到电脑
- 记下重要 App 的登录状态（换内核后可能触发部分 App 的重新验证）

---

## 五、阶段 1：清理 Magisk 残留

因为 `magiskd` 已经不在运行，**boot 分区里没有活跃的 Magisk 修补，无需卸载内核层**。

### 要做的事

- [ ] 去「设置 → 应用 → 应用管理」卸载 `Magisk Alpha`（`io.github.vvb2060.magisk`）
  - 留着只会一直弹「无法获取」，且可能干扰检测工具的判断

### 暂时不动的东西

- [ ] LSPosed（`org.lsposed.manager` 2.0.2）—— 保留，KSU 跑起来后重新配
- [ ] Hide My Applist（`com.tsng.hidemyapplist`）—— 保留
- [ ] MomoHack / Native Detector / TrustMeAlready —— 保留，后面用来验证隐藏效果
- [ ] Termux / AutoJS6 / Clash Meta —— 与 root 无关，不动

---

## 六、阶段 2：刷入 N0Kernel

### 6.1 进 fastboot

```bash
adb devices                 # 确认能看到设备序列号
adb reboot bootloader
fastboot devices            # 应该输出 序列号  fastboot
```

### 6.2 刷 TWRP

```bash
fastboot flash recovery twrp-umi.img
fastboot reboot recovery
```

或者手动：长按电源强制关机 → 按住 **音量上 + 电源** 进 recovery。

> **如果 TWRP 起不来**（卡 logo 或自动回到系统），说明 AVB 校验拦截。补一步再重试：
>
> ```bash
> fastboot --disable-verity --disable-verification flash vbmeta stock\vbmeta.img
> fastboot flash recovery twrp-umi.img
> fastboot reboot recovery
> ```

### 6.3 刷内核 zip

在 TWRP 里：

1. 点 **Install**
2. 选中 N0Kernel 的 zip（KSUNextSUSFS 前缀）
3. 滑动确认刷入
4. 观察输出：脚本会自动识别 HyperOS 并挑选对应 dtb，**不需要手动替换任何文件**
5. 刷完点 **Reboot System**

### 6.4 首次开机

- 预计耗时 **3–8 分钟**（内核变更会触发部分缓存重建）
- 这期间**不要断电、不要强制重启**
- 开机后先检查基础功能：WiFi、相机、指纹、通话、充电

### 6.5 卡屏了的处理

```bash
# 强制关机后按住 音量下 + 电源 进 fastboot
fastboot flash boot stock\boot.img
fastboot reboot
```

刷回原厂内核后系统应恢复正常，再排查原因。

---

## 七、阶段 3：装 Manager 与模块

### 7.1 安装 KSU Next Manager

```bash
adb install apk\KernelSU-Next-v1.1.1.apk
```

打开后应该看到：

- 状态显示「工作正常」或已授权
- 内核版本显示 `4.19.157-perf` ← **能看到这行说明内核集成成功**

如果显示「不支持」或「未安装」，说明内核没刷进去，回到阶段 2 重来。

### 7.2 刷 SUSFS 模块

Manager → **模块** → 从本地安装 → 选 SUSFS 的 zip → 重启

SUSFS 的作用是隐藏 root 痕迹，对抗 Momo / Native Detector 这类检测。

### 7.3 刷 task_profiles 模块

Manager → 模块 → 安装 SourceForge 里的 `task_profiles.zip`（A11–A15 版本）→ 重启

这是 Uclamp 调度的整合模块，不装的话性能和待机调度会比原厂差。

### 7.4 验证 root

Manager 首页给 Termux 授权，然后：

```bash
adb shell
su
id          # 应输出 uid=0(root)
```

---

## 八、阶段 4：验证与隐藏

用手机上已经装好的检测工具逐个跑：

| 工具 | 包名 | 观察重点 |
|---|---|---|
| Native Detector | `com.reveny.nativecheck` | 内核态特征是否暴露 |
| Momo | 如已安装 | root / 注入痕迹 |
| TrustMeAlready | `com.virb3.trustmealready` | 证书 / hook 检测 |
| Hide My Applist | `com.tsng.hidemyapplist` | 需在 LSPosed 里启用后配置 |

**SUSFS 生效后应该能挡掉大部分内核态特征。** 如果有残留：

- 打开 SUSFS 的配置界面，逐项开启对应的 hide 开关
- 必要时给检测 App 套 HMA 的隐藏规则

---

## 九、阶段 5：迁移 LSPosed 生态

KSU **没有内置 Zygisk**，所以要跑 LSPosed 必须先装 ZygiskNext。

```
KSU Next Manager
   └─ 模块：ZygiskNext  → 提供 Zygisk 环境
         └─ 模块：LSPosed → 加载 Xposed 模块
               ├─ Hide My Applist
               └─ 其他 Xposed 模块
```

### 步骤

1. Manager → 模块 → 安装 **ZygiskNext** 的 zip → 重启
2. 确认 ZygiskNext 状态为「已启用」
3. 安装 **LSPosed**（Zygisk 版本）→ 重启
4. LSPosed Manager 里重新启用 Hide My Applist 等模块
5. 逐个 App 重新配置作用域（旧配置不会自动迁移）

> 注意：LSPosed 的模块作用域配置在切换 root 方案后**不会保留**，需要重新勾选。

---

## 十、救砖预案

| 现象 | 处理方式 |
|---|---|
| 卡第一屏 / 无限重启 | `fastboot flash boot stock\boot.img` → `fastboot reboot` |
| 进不了系统也进不了 recovery | 长按电源 10 秒强制关机 → **音量下 + 电源** 进 fastboot |
| TWRP 刷完就回到系统 | `fastboot --disable-verity --disable-verification flash vbmeta stock\vbmeta.img` 后重刷 |
| 解锁状态被重置 | 重新 `fastboot flashing unlock`（**会清空数据**） |
| 相机 / WiFi / 指纹失效 | 内核 dtb 不匹配 → 刷回原厂 boot.img 确认系统正常，再换 N0Kernel 其他版本 |
| 完全变砖、fastboot 也进不去 | 9008 模式（EDL）刷机，需要授权或找维修点 |

### 关键提醒

- **Mi 10 是 A-only 单分区，没有 A/B 双槽可以回滚**
- 所以 `stock/boot.img` 是整个流程里最重要的文件
- fastboot 能进 = 基本都能救回来
- 9008 / EDL 是最后手段，普通用户拿不到授权，需要送修

---

## 十一、常见问题

**Q：刷完之后还能收到系统 OTA 吗？**
不能。第三方内核会覆盖 boot 分区，OTA 更新会失败或把内核冲掉。**建议在系统设置里关掉自动更新**——你这次 Magisk 失效，十有八九就是 OTA 干的。

**Q：HyperOS 的「安全检测」会报错吗？**
刷了非官方内核后，钱包、部分支付类 App 可能提示「设备异常」。SUSFS 能挡一部分，但不能保证 100% 通过。

**Q：KSU Next 和原版 KernelSU 有什么区别？**
KernelSU Next 是社区分支，对非 GKI 内核支持更好（已 backport 到 4.14 及更早），并且集成了 SUSFS 等增强功能。管理器和内核必须配对使用。

**Q：能不能 APatch 和 KSU 同时用？**
不能。N0Kernel 明确标注不支持 APatch。二者都是改内核层的 root 方案，只能选一个。

**Q：Manager 显示「不支持」怎么办？**
说明内核没刷进去，或者刷的是非 KSUNext 版本（N0Kernel 同时发布 KSU 版和非 KSU 版）。确认下载的是 `KSUNextSUSFS` 前缀的 zip，重刷。

**Q：刷完要不要清数据？**
不需要。刷内核只写 boot 分区，/data 不受影响。但换 root 方案后部分 App 可能要求重新登录。

---

## 十二、命令速查

```bash
# ---- 设备连接 ----
adb devices
adb reboot bootloader
fastboot devices

# ---- 提取原厂镜像 ----
payload-dumper-go -p boot,vbmeta -o ./stock payload.bin

# ---- 刷 TWRP ----
fastboot flash recovery twrp-umi.img
fastboot reboot recovery

# ---- AVB 校验拦截时 ----
fastboot --disable-verity --disable-verification flash vbmeta stock\vbmeta.img

# ---- 救砖：刷回原厂内核 ----
fastboot flash boot stock\boot.img
fastboot reboot

# ---- 安装 APK ----
adb install apk\KernelSU-Next-v1.1.1.apk

# ---- 验证 root ----
adb shell su -c id
```

---

## 十三、文件清单（下载后逐个核对）

```
[ ] boot.img                 原厂内核（V816.0.7.0.TJBCNXM）
[ ] vbmeta.img               原厂 AVB 元数据
[ ] N0Kernel-v16.5.2-v3.zip  KSUNextSUSFS 版本，不是非 KSU 版
[ ] twrp-umi.img             TWRP 3.7.x
[ ] KernelSU-Next-v1.1.1.apk
[ ] SUSFS-module.zip         sidex15 最新版
[ ] task_profiles.zip        A11–A15 版本
[ ] ZygiskNext.zip           需跑 LSPosed 才要
[ ] LSPosed-zygisk.zip       需跑 Xposed 模块才要
```

---

## 附：时间与风险预估

| 阶段 | 耗时 | 风险 |
|---|---|---|
| 阶段 0 准备 | 30–60 分钟（下载固件最慢） | 无 |
| 阶段 1 清理 | 2 分钟 | 无 |
| 阶段 2 刷内核 | 15 分钟（含首次开机） | **中**，卡屏可用原厂 boot.img 救回 |
| 阶段 3 装模块 | 20 分钟 | 低 |
| 阶段 4 验证 | 15 分钟 | 无 |
| 阶段 5 迁移生态 | 30 分钟 | 低 |

**总计约 2 小时**，建议留出完整的一段空闲时间，不要在赶时间的时候做。
