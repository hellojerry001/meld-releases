# Meld Releases

**Meld** macOS 桌面端官方发布仓库（仅托管安装包与热更新清单，不含源码）。

Official public binary & hot-update distribution repository for **Meld** macOS Desktop Studio.

## 安装说明 / Installation

1. 前往 [Releases](https://github.com/hellojerry001/meld-releases/releases/latest) 下载最新的 `Meld-<version>-arm64.dmg`（Apple Silicon）。
2. 打开 `.dmg` 并将 `Meld.app` 拖入 `/Applications`（应用程序）。
3. 首次打开若 macOS 提示「无法验证开发者」（未签名应用），请**右键点击 `Meld.app` → 打开**，或在终端执行：
   ```bash
   xattr -cr /Applications/Meld.app
   ```

## 应用内热更新 / In-App Hot Updates

Meld 内置免限流、免 Token 的公开更新检测，会直连：
`https://github.com/hellojerry001/meld-releases/releases/latest/download/meld-update-manifest.json`
