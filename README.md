# 🥚 蛋仔派对 · 奇幻岛屿（iOS 12+ / iPad / iPhone 12~17 全端自适应 App）

由首席小朋友设计师主创定制的 3D 立体画风《蛋仔派对》App 源码仓库。

## ✨ 多设备兼容与自适应特性
- **最低系统支持 `iOS 12.0+`**：
  - 内置 `CanvasRenderingContext2D.prototype.roundRect` 完整 Polyfill（解决 iOS 12~15 Safari / WKWebView 画布白屏问题）。
  - 移除 `structuredClone`、`inset` 简写，补齐 `-webkit-backdrop-filter`、Flex 间距回退，并将触摸交互统一升级为 `touchstart / touchend + mouse` 双栈驱动（解决 iOS 12 无 PointerEvents 点不动问题）。
  - 首次触摸自动解锁 iOS WebAudio 静音锁。
- **全尺寸屏幕自适应（iPad 全系 + iPhone 12 ~ iPhone 17 横竖屏）**：
  - 支持 `viewport-fit=cover` 与 `env(safe-area-inset-*)`，完美避让 iPhone 12 刘海屏、iPhone 14 Pro ~ iPhone 17 灵动岛与底部 Home 指示条。
  - 针对 **iPad 大屏**、**iPhone 竖屏** 与 **iPhone 横屏全屏模式** 分别定制动态视口（`100dvh` / `-webkit-fill-available`）与按钮网格密度，确保游戏画布在任何屏幕比例下都不变形、不遮挡。

## 📱 安装到 iPad / iPhone 的两种方式

### 方式一：免签名直接添加到桌面成全屏 App（最简单，iOS 12 ~ 18 通用）
1. 开启本仓库的 **GitHub Pages**（推送后 `.github/workflows/ios-and-pages.yml` 会自动部署在线网址）。
2. 用 iPad 或 iPhone 的 **Safari** 打开部署好的网址。
3. 点击浏览器底部的 **分享按钮** -> 选择 **“添加到主屏幕 (Add to Home Screen)”**。
4. 桌面上会出现可爱的粉蛋 App 图标，点开即可无地址栏全屏畅玩！

### 方式二：原生 Xcode / IPA 安装包（最低编译目标 `iOS 12.0`，iPhone + iPad Universal）
- 仓库已内置 `project.yml`（XcodeGen 配置）与原生 `ios-xcode-shell/AppDelegate.swift`（纯 Swift `WKWebView` 壳，`IPHONEOS_DEPLOYMENT_TARGET = 12.0`）。
- 每次推送到 GitHub，GitHub Actions 会自动在云端 macOS 生成 `.xcodeproj` 工程与未签名 `.ipa` 产物（可在 Actions 页面直接下载，用 Xcode 真机连接签名安装或通过 AltStore / Sideloadly 安装到 iPad 与 iPhone 12~17）。
