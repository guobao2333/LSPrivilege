# Android 7 兼容性改造计划

- 状态：实现已提交；构建验证与设备验证待完成
- 实现提交：`fea3fcc3052b732e1910d0181c655210fac2cb07`
- 日期：2026-12-02
- 基线分支：`main`
- 基线提交：`99514018f125fed15fa3c1c6b88d1900a32940b8`
- 工作分支：`compat/android7`

## 1. 目标

将应用最低系统版本从 API 31 降至 API 24（Android 7.0），同时保留 Android 11 及以上系统的现有行为。本批次只处理应用与 Android 平台的兼容性，不扩展或验证内核漏洞利用支持范围。

首轮仍只支持 arm64-v8a。Android 5/API 21 和仅有 32 位 ARM 的设备明确不在本批次范围内。

## 2. 当前限制

- `app/build.gradle.kts` 当前声明 `minSdk = 31`。
- Launcher 自适应图标原先位于无版本限定的 `mipmap-anydpi/`，而该资源类型要求 API 26。
- 应用直接调用了 API 30 的 `WindowInsetsController`。
- 应用直接调用了 API 29 的 `MediaStore.Downloads` 和 `MediaStore.MediaColumns.RELATIVE_PATH`。
- 芯片识别目前只读取 API 31 的 `ro.soc.manufacturer` / `ro.soc.model`，旧版 MediaTek 属性没有回退路径。
- `src/Makefile` 当前使用 Android API 35 构建 C++ 原生可执行程序。
- 根目录 `build.gradle.kts` 当前通过 `aarch64-linux-android34-clang` 链接 Rust Android 提取器。
- APK 当前只打包 `arm64-v8a`。
- Miuix 0.9.4 的 Android 最低版本为 API 24；Shizuku 的最低支持版本低于 API 24，因此它们本身不会阻止 Android 7 目标。

## 3. 改造方案

### 3.1 构建与运行最低版本

- 将 App 的 `minSdk` 从 31 改为 24。
- 保持 `compileSdk` 和 `targetSdk` 不变。
- 将 `src/Makefile` 的 C++ NDK target API 改为 24。
- 将 `compat/android7` 加入 Build workflow 的 push 触发分支，以便直接验证专用兼容分支；预发布任务仍仅允许在 `main` 上执行。
- 将根目录 `build.gradle.kts` 和 `.github/workflows/build.yml` 中 Rust 提取器使用的 NDK clang wrapper 均改为 API 24。
- 保持仅打包 arm64-v8a，不暗示支持仅有 32 位 ABI 的设备。

### 3.2 系统栏

- 将 `MainActivity.kt` 中直接调用的 `WindowInsetsController` 替换为 AndroidX `WindowCompat` / `WindowInsetsControllerCompat`。
- 将自适应图标移动至 `mipmap-anydpi-v26/`，并在 `mipmap-anydpi/` 提供由现有矢量前景和背景色组成的传统图标回退。
- 从未限定版本的基础主题中移除仅 API 26 引入的 `android:windowLightNavigationBar`；由兼容控制器在支持的系统版本上设置。
- 保留较新 Android 版本上的状态栏和导航栏明暗外观。

### 3.3 存储兼容

- 将 API 29 的 `MediaStore.Downloads` 调用隔离到 `MediaStoreCompat`，并仅在 `SDK_INT >= 29` 时调用。
- Android 10/API 29 及以上继续使用现有 MediaStore 实现。
- Android 7–9/API 24–28 将调试日志与 sidecar 文件写入应用专属外部文件目录。这样无需仅为可选诊断功能引入宽泛的旧式存储权限，同时仍能给原生程序提供真实文件系统路径。
- Android 7–9/API 24–28 将 profile 导出文件写入应用专属外部文件目录（外部存储不可用时写入内部文件目录），再通过 AndroidX `FileProvider` 暴露。API 29 及以上继续返回现有 MediaStore URI。
- 在 Manifest 中声明不可导出的 FileProvider，仅授予明确的临时读取权限，并限制可暴露的目录。

### 3.4 SoC 识别

- 优先使用 API 31 标准属性 `ro.soc.manufacturer` / `ro.soc.model`。
- 在标准属性缺失时，回退读取 `ro.hardware.chipname`、`ro.chipname`、`ro.vendor.mediatek.platform`、`ro.mediatek.platform`、`ro.board.platform` 和 `ro.product.board`；只将格式可确认的 MediaTek 平台编号格式化为 `MediaTek MTxxxx`，不把任意 board/hardware 代号当作芯片型号。

### 3.5 测试

- 增加纯单元测试覆盖标准属性优先级、旧式 MediaTek 属性、厂商属性命名空间和未知值。
- 增加 Robolectric 测试，覆盖 API 24 调试日志回退路径和 FileProvider 导出路径。
- 在当前 Robolectric 环境允许的范围内，增加或保留 API 29 以上 MediaStore 分支测试。
- 不修改原生漏洞利用实现和内核 profile。

## 4. 影响文件

预计实现范围：

1. `app/build.gradle.kts`
2. `src/Makefile`
3. `build.gradle.kts`
4. `app/src/main/kotlin/org/lsposed/lsprivilege/ui/MainActivity.kt`
5. `app/src/main/res/values/themes.xml`
6. `app/src/main/kotlin/org/lsposed/lsprivilege/data/DebugAttackLog.kt`
7. `app/src/main/kotlin/org/lsposed/lsprivilege/data/AndroidLSPrivilegeRepository.kt`
8. 新增 `app/src/main/kotlin/org/lsposed/lsprivilege/data/MediaStoreCompat.kt`
9. `.github/workflows/build.yml`
10. `app/src/main/AndroidManifest.xml`
11. 新增 `app/src/main/res/xml/file_paths.xml`
12. 新增 `app/src/main/kotlin/org/lsposed/lsprivilege/data/SocNameResolver.kt`
13. 新增测试文件，放在 `app/src/test/kotlin/org/lsposed/lsprivilege/data/`，包括 `SocNameResolverTest.kt`

完成验证后可以补充一条最低系统要求说明，但不会修改受支持内核/设备清单。

## 5. 数据流差异

### Android 10/API 29 及以上

- 调试日志和 sidecar 继续通过 MediaStore Downloads 创建。
- Profile 导出继续返回 MediaStore content URI。
- 保留现有共享存储路径和行为。

### Android 7–9/API 24–28

- 调试日志和 sidecar 写入应用专属外部文件目录。传给原生 dump 参数的仍是实际绝对路径，与当前传入 Downloads 路径的方式一致。
- Profile 导出写入应用专属存储，并返回带临时读取授权的 FileProvider content URI。
- 攻击执行进程、profile 字节、Shizuku 契约以及原生 stdin/stdout 协议均保持不变。

## 6. 兼容性、风险与回滚

- Miuix 的 API 24 最低版本与目标一致。若最终合并 Manifest 中出现更高最低版本的传递依赖，必须先定位并降级或替换，不能直接宣称兼容 API 24。
- 必须检查 API 24 编译的 C++ 与 Rust 二进制是否引用了 Android 7 不存在的动态符号；仅链接成功不足以证明兼容。
- 必须在 Android 7 模拟器/真机上验证 Shell/UserService 能否访问 API 24 的应用专属外部目录。若无法访问该路径，在解决前不得宣称 Shizuku 调试转储兼容。
- FileProvider 路径必须限制在导出目录内，不暴露宽泛的文件系统根目录。
- 回滚方式是在 `compat/android7` 上撤销兼容性提交；`main` 保持不变。

## 7. 验证矩阵

| 检查项 | 要求结果 |
|---|---|
| `./gradlew :app:assembleDebug` | 通过 |
| `./gradlew :app:assembleRelease` | 通过 |
| `./gradlew :app:testDebugUnitTest` | 通过，包含 API 24 回退测试 |
| `./gradlew exportKernelProfiles` | 通过，生成的 profile 内容不变 |
| GitHub Actions Android 提取器构建配置 | 使用 API 24 linker wrapper |
| `make -C src native-host-tests` | 通过 |
| API 24 的 `make -C src lsprivilege` | 通过，无新增告警 |
| API 24 的 `make -C src lint-tidy` | 零 findings |
| 合并 Manifest/APK 检查 | `minSdkVersion=24`，仅 arm64-v8a |
| Android 11 真机冒烟测试 | 安装、启动、直接执行、Shizuku 执行、profile 导出和日志 |
| Android 7/API 24 模拟器或真机 | 安装、启动、profile 导入/导出、调试日志回退、直接执行及 Shizuku 可用性/限制 |

只有完成 Android 7 设备门禁后，才能宣称完整支持 Android 7。若没有 API 24 模拟器/真机可用，结果只能表述为构建层面的兼容性。

## 9. 构建与设备发现记录

- 首次 GitHub Actions：`Build` 工作流运行 `46715103285`。
- `Test extractor` 与 `Build LSPrivilege binary` 均通过；APK 资源处理失败于 `:app:processReleaseResources`。
- 失败原因：`mipmap-anydpi/ic_launcher.xml` 在 API 24 最低版本下声明了 API 26 才支持的 `<adaptive-icon>`。
- 修正：自适应图标限定至 `mipmap-anydpi-v26/`，并为 API 24–25 添加传统图标回退。该问题属于资源限定符缺失，不涉及 Kotlin、NDK 或 native 代码。
- 设备反馈：Android 7 设备启动后 SoC 显示 `unknown`。排查发现当前实现只读 API 31 标准属性；新增旧式 MediaTek 属性回退，并用单元测试覆盖。

## 8. 明确保留（不在本批次修改）

- `src/core/` 下所有文件，尤其 waiter/race/payload/route/exec 代码。
- 所有内置内核 profile、profile 结构和 PRIV1 wire 契约。
- 现有 Shizuku AIDL/UserService 协议与漏洞利用 handoff 行为。
- Android 11 及以上系统的现有 MediaStore 存储行为。
- 现有 `targetSdk`、`compileSdk`、应用包名、版本号策略、签名和仅 arm64 ABI 策略。
- 内核/设备支持声明和 CVE 后端行为。
