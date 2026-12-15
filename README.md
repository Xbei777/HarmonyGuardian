# 守护助手 · HarmonyGuardian

> 一款基于 **HarmonyOS / ArkTS / ArkUI** 的「手机安全 + 隐私守护」工具类应用。
> 项目源自学鸿蒙的课程实战项目（星河守护 / 守护助手），我在原工程基础上做了**跑通、调试与二次改造**，并把学习过程沉淀在这里。

![HarmonyOS](https://img.shields.io/badge/HarmonyOS-5.0.0%20(API%2012)-3A7AFE)
![ArkTS](https://img.shields.io/badge/ArkTS-ArkUI-1F6FEB)
![Device](https://img.shields.io/badge/Device-Phone-4CAF50)
![Type](https://img.shields.io/badge/Type-课程项目%20%C2%B7%20二次改造-orange)

---

## 这个 App 能做什么

### 🏠 首页
- 「立即优化」一键体检式入口（存储 / 电池状态概览）
- 常用功能宫格：手机瘦身、隐私空间、通讯录备份、日历清理、电池管家、硬件信息、照片压缩、摄像头检测等
- 快捷入口 + 实用工具区

### 🛡 守护中心
| 能力 | 说明 |
| --- | --- |
| 夜路守护 | 通过 WebSocket 与亲友**实时共享位置 / 行程**，地图相机跟随移动 |
| 行程分享 | 生成分享链接，对方在网页端（`mapShare.html`）即可查看实时轨迹 |
| 室内守护 | 手机防移动（加速度传感器检测位移）、摄像头检测 |
| 虚拟警报器 | 倒计时触发 + 震动 / 响铃，拉响「脱身」警报 |
| 伪装来电 / 伪装声音 | 模拟来电界面与背景音，用于脱身场景 |
| 紧急联系人 / 附近派出所 | 紧急联系人与周边警务信息 |

### 🔒 隐私空间
- 图案锁解锁 + 密保问题 + 忘记密码找回流程
- 隐私笔记、隐私相册（新增 / 预览 / 相册分组）、隐私录音
- 支持生物识别（`UserAuthenticationKit`：锁屏密码 / 人脸 / 指纹）

### 🧰 小工具
- **电池管家**：电量、预计可用时长、耗电排行
- **手机瘦身**：冗余文件清理，照片批量压缩（缩放 + 质量重编码）
- **日历清理**：过期日程、诈骗日程识别、日历搜索
- **通讯录**：备份 / 恢复、备份历史、合并重复联系人、异常号码识别
- **其他**：硬件信息、骚扰拦截、网络测速 / 流量监控（部分入口为占位）

### 👤 我的
- 设备型号 / 系统版本 / 电池与存储占用信息
- 登录信息、主题与权限设置

---

## 技术要点

**分层结构**：`pages`（页面）· `manager`（能力管理器）· `common`（组件 / 常量 / 工具）· `database`（本地库）· `api`（接口封装）

| 方向 | 使用的能力 |
| --- | --- |
| 语言 / UI | ArkTS、ArkUI 声明式开发，`@Component` / `@Builder` / `@StorageLink` 状态共享 |
| 路由 | `@ohos.router` 页面路由 + 组件化 Tab（首页 / 守护中心 / 我的） |
| 数据存储 | `relationalStore`（隐私笔记、录音）、`preferences`（登录态、设置项）、应用沙箱文件 |
| 网络 | `@ohos/axios` 封装的 `api/*` 接口层、`@kit.NetworkKit` 的 WebSocket（夜路守护实时行程） |
| 定位与地图 | `@kit.LocationKit` 定位、`@kit.MapKit` 地图与相机跟随 |
| 媒体 | `AVSession` + `AVPlayer`（音频播放、后台播放）、`AudioCapturer`（录音）、`@kit.MediaLibraryKit`（相册） |
| 安全 | `@kit.UserAuthenticationKit` 生物识别、自绘图案锁、`crypto-js`（MD5 等） |
| 系统能力 | `ContactsKit` 通讯录、`CalendarKit` 日历、`CameraKit` 相机、`SensorServiceKit` 传感器、`TelephonyKit`、`BackgroundTasksKit` 长时任务、`CoreFileKit` 存储统计 |
| 三方库 | `dayjs`（日期）、`@wolfx/lodash`（工具函数）、`@ohos/crypto-js`、`@ohos/axios` |
| 工程 | DevEco Studio 5.x、hvigor 构建、`compatibleSdkVersion 5.0.0(12)` |

**权限设计**：`manager/PermissionManager.ets` 统一收敛授权逻辑，`module.json5` 中为 `user_grant` 权限补齐了 `reason` 与 `usedScene` 声明（日历、通讯录、相册、麦克风、相机、位置、电话状态等）。

---

## 目录结构

```
src
├── entryability
│   └── EntryAbility.ets
├── api                        // 接口层（axios 封装：登录、验证码、紧急联系人、守护、通讯录…）
├── database                   // 本地数据库（隐私笔记、隐私录音）
├── common                     // 公共封装
│   ├── builders               // 自定义 builder
│   ├── components             // 自定义组件
│   ├── constants              // 自定义常量
│   ├── dev                    // 开发中功能的统一提示
│   ├── dialog                 // 自定义对话框
│   ├── images                 // 图像资源
│   ├── uploads                // 测试的图像资源
│   └── utils                  // 通用工具函数（MD5 加密、格式化等）
├── manager                    // 管理器模块
│   ├── AVPlayerManager.ets          // 音频播放
│   ├── AudioCapturerManager.ets     // 录音采集
│   ├── BackgroundRunningManager.ets // 后台长时任务
│   ├── CleanerManager.ets           // 清理 / 压缩
│   ├── LocationManager.ets          // 定位
│   ├── PermissionManager.ets        // 用户权限管理器
│   ├── ThemeManager.ets             // 主题管理器
│   ├── UserAuthManager.ets          // 生物识别 / 锁屏认证
│   ├── UserCalendarManager.ets      // 日历读写
│   └── index.ets                    // 管理器模块入口
└── pages                      // 项目页面
    ├── Index.ets                   // 应用主页
    ├── Tabs
    │   ├── HomeTabsComp.ets        // 首页
    │   ├── GuardTabsComp.ets       // 守护中心
    │   └── MyTabsComp.ets          // 我的
    ├── Battery  // 电池管家
    │   └── BatteryIndexPage.ets
    ├── Calendar // 日历清理
    │   ├── CalendarIndexPage.ets
    │   ├── CalendarFraudPge.ets    // 诈骗日历
    │   ├── CalendarOverduePage.ets // 过期日历
    │   └── CalendarSearchPage.ets  // 搜索日历
    ├── Cleaner  // 手机瘦身
    │   ├── CleanerIndexPage.ets
    │   ├── CleanerSelectPage.ets
    │   └── Compress/CompressPhotoPage.ets  // 照片压缩
    ├── Contact  // 通讯录
    │   ├── ContactIndexPage.ets            // 备份主页
    │   ├── ContactHistoryDetailPage.ets    // 备份历史详情
    │   ├── ContactHistoryPage.ets          // 备份历史
    │   ├── ContactMergePage.ets            // 合并联系人
    │   ├── ContactOptimizePage.ets         // 优化联系人
    │   ├── ContactSettingsPage.ets         // 通讯录设置
    │   └── ContactUnknownPage.ets          // 异常联系人
    ├── Guard   // 守护中心
    │   ├── EmergencyContactPage.ets        // 紧急联系人
    │   ├── Indoor/...                      // 手机防移动、摄像头检测、室内守护
    │   ├── Alarm/...                       // 倒计时、虚拟警报器
    │   ├── Fake/...                        // 伪装来电、伪装声音
    │   └── Outdoor/...                     // 夜路守护、附近派出所、mapShare.html
    ├── Hardware/HardwareIndexPage.ets      // 硬件信息
    ├── Privacy // 隐私空间
    │   ├── PrivacyIndexPage.ets / PrivacySettingsPage.ets
    │   ├── Auth/...                        // 图案锁、密保、忘记密码
    │   ├── Note/...                        // 隐私笔记
    │   ├── Photo/...                       // 隐私相册
    │   └── Recorder/...                    // 隐私录音
    ├── Settings/...                        // 设置、权限管理
    ├── Test/...                            // 各 Kit 的能力验证页（调试用）
    └── User/UserLoginPage.ets              // 登录页
```

---

## 本地运行

1. **环境**：DevEco Studio 5.x + **HarmonyOS SDK 5.0.0 (API 12)**，并登录华为开发者账号。
2. **打开工程**：选择本目录（不是 `entry`）。
3. **签名**：仓库里的 `build-profile.json5` 已把 `signingConfigs` 留空（证书路径与密钥库口令不随仓库分发），首次打开后到 `File > Project Structure > Signing Configs` 勾选「Automatically generate signature」，由本机自动生成即可。**提交代码前请勿把 `signingConfigs` 这一段带进 git。**
4. **包名**：`AppScope/app.json5` 的 `bundleName`（`com.itheima.hm_guardian_jiehaosu`）请改成你自己的唯一包名，否则可能与其他应用冲突。
5. **地图 client_id**：`entry/src/main/module.json5` 的 `metadata.client_id` 需替换为你在 AGC（AppGallery Connect）创建的应用的 client_id，否则 Map Kit 相关能力不可用。
6. **运行**：连接真机或启动模拟器（通讯录、日历、定位、传感器等能力建议用真机验证）。

---

## 我做了哪些改造

- **环境适配**：重新生成签名配置，修正原工程里指向他人机器的证书 / SDK 路径，让工程能在本机直接构建安装。
- **录音链路修复**：`AudioCapturerManager` 的 `writeData` 回调改为同步 `stop()` / `release()`，去掉与回调签名不匹配的 `async`，避免文件读完后资源释放异常。
- **设备信息页完善**：`MyTabsComp` 补充电池 / 设备信息相关调用与注释，便于阅读和继续扩展。
- **依赖与构建**：同步更新 `oh-package-lock.json5`、`build-profile.json5`（模型 / SDK 版本对齐）。
- **签名信息清理**：`build-profile.json5` 里的 `signingConfigs` 已清空，并重写了提交历史，把证书路径与密钥库口令字段从仓库中彻底移除（原先这些字段在公开仓库里被 GitGuardian 判为「密钥库密码泄露」）。

> 待办：视频压缩、流量监控、网络测速等入口目前仍是占位（统一走 `common/dev` 的「开发中」提示）。

---

## 说明

- 本项目为**课程学习项目 + 个人改造**，代码结构、部分 UI 与业务来自课程实战，仅供学习交流。
- 守护相关的实时行程 / 验证码服务为课程演示服务（`wss://guardian-api.itheima.net`），随时可能失效，请勿用于生产环境。
- 未做生产级安全加固：本地密码采用 MD5 校验、签名证书仅用于调试，正式产品需替换为加盐哈希与正式发布证书。

如果这个项目对你有帮助，欢迎点个 ⭐ Star。
