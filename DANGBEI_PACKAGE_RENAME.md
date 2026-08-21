# 当贝设备包名兼容修改说明

## 背景

在当贝 H3 的实际测试中，系统会在返回桌面后主动清理部分第三方应用。固件的清理逻辑对 `com.dangs` 前缀的软件包存在排除处理，因此本分支将 Clash Meta for Android（CMFA）的默认包名改为：

```text
com.dangs.clashmeta
```

该修改的目标是避开这一特定固件的桌面清理规则，使 CMFA 的 VPN 前台服务在返回桌面或切换到其他应用后能够继续运行。

这是一项针对当贝固件行为的兼容修改，不是通用的 Android 后台保活方案。系统仍然可能在内存不足、用户强制停止、重启、升级固件或其他电源管理条件下终止应用。

## 修改内容

### 1. 修改默认 applicationId

根目录 `build.gradle.kts` 中的默认 `applicationId` 从：

```text
com.github.metacubex.clash
```

改为：

```text
com.dangs.clashmeta
```

这里只修改 Android 安装包标识。Kotlin/Java namespace 和源代码包路径仍然保持为 `com.github.kr328.clash`，避免进行没有必要的大规模源码重命名。

### 2. 默认移除 flavor 后缀

`remove.suffix` 的默认值改为 `true`。因此 Meta 和 Alpha flavor 默认都使用精确的 `com.dangs.clashmeta`，不会自动追加 `.meta` 或 `.alpha`。

仍可通过未纳入版本控制的 `local.properties` 覆盖这两个选项：

```properties
custom.application.id=com.example.clash
remove.suffix=false
```

### 3. 外部控制 Action 跟随 applicationId

`ExternalControlActivity` 原先使用写死的 Meta 包名。现在 Manifest 使用 `${applicationId}` 占位符生成 Action：

```text
com.dangs.clashmeta.action.START_CLASH
com.dangs.clashmeta.action.STOP_CLASH
com.dangs.clashmeta.action.TOGGLE_CLASH
```

这样即使通过 `local.properties` 再次覆盖包名，外部控制 Action 也会自动保持一致。

### 4. 忽略本地构建缓存

`.gradle-user/` 已加入 `.gitignore`，防止本地 Gradle 缓存被提交到仓库。

## 构建

准备 Android SDK、Java 21、Go、项目指定的 NDK/CMake，并初始化子模块：

```bash
git submodule update --init --recursive
```

在 `local.properties` 中配置 SDK；如需明确固定本分支的包名，可同时写入：

```properties
sdk.dir=/path/to/android-sdk
custom.application.id=com.dangs.clashmeta
remove.suffix=true
```

构建 Meta Release：

```bash
./gradlew app:assembleMetaRelease
```

APK 输出目录：

```text
app/build/outputs/apk/meta/release/
```

构建会生成 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 和 `universal` APK。当贝 H3 已确认支持 `arm64-v8a`。

如果没有提供 `signing.properties`，Release 构建会回退使用 Android Debug 证书。此类 APK 适合自用测试，不应作为正式分发签名。

## 验证

本分支已使用以下任务成功完成构建：

```bash
./gradlew app:assembleMetaRelease --no-daemon --console=plain
```

构建产物经 Android Build Tools 检查，确认：

- applicationId：`com.dangs.clashmeta`
- versionName：`2.11.33`
- versionCode：`211033`
- minSdk：21
- targetSdk：35
- APK Signature Scheme v1/v2 验证通过
- START、STOP、TOGGLE Action 均使用新的 applicationId

可使用以下命令复核任意产物：

```bash
aapt dump badging path/to/cmfa.apk | head
apksigner verify --verbose --print-certs path/to/cmfa.apk
```

## 安装与检查

安装 ARM64 产物：

```bash
adb install -r app/build/outputs/apk/meta/release/cmfa-2.11.33-meta-arm64-v8a-release.apk
```

检查包与进程：

```bash
adb shell pm path com.dangs.clashmeta
adb shell ps -A | grep com.dangs.clashmeta
```

外部启动、停止和切换服务：

```bash
adb shell am start \
  -n com.dangs.clashmeta/com.github.kr328.clash.ExternalControlActivity \
  -a com.dangs.clashmeta.action.START_CLASH

adb shell am start \
  -n com.dangs.clashmeta/com.github.kr328.clash.ExternalControlActivity \
  -a com.dangs.clashmeta.action.STOP_CLASH

adb shell am start \
  -n com.dangs.clashmeta/com.github.kr328.clash.ExternalControlActivity \
  -a com.dangs.clashmeta.action.TOGGLE_CLASH
```

新包名会被 Android 视为独立应用，不会自动继承官方 CMFA 包的配置和数据，也可以与原包并存。需要避免同时启动两个 VPN 客户端。

## 当贝 H3 实机结果

在当贝 H3 上安装 ARM64 版本后，已观察到以下结果：

- CMFA 主进程和 `:background` VPN 进程可以正常启动。
- Android ConnectivityService 将 CMFA 注册为已连接、已验证的 VPN。
- `tun0` 接口、VPN DNS 和 IPv4 路由正常建立。
- 返回桌面并打开其他应用后，CMFA 不再像原包名一样立即被当贝桌面清理。

这表明改名方案能够绕过当前固件中已确认的包清理路径，但不代表固件未来版本仍会保持相同规则。

## 回滚

卸载改名版本：

```bash
adb uninstall com.dangs.clashmeta
```

卸载只删除该包及其应用数据，不会修改电视系统文件，也不会删除使用其他包名安装的官方 CMFA。
