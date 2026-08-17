# 等等日历 (iOS 网页应用工程)

本工程由 WebToIPA 生成，使用 XcodeGen + GitHub Actions 在云端(macOS)自动编译出 IPA。
你不需要 Mac，只需要一个免费的 GitHub 账号。

## 使用步骤

1. 登录 https://github.com 新建一个仓库（公开或私有均可），**不要**勾选任何初始化选项。
2. 把本文件夹所有内容上传/推送到该仓库。
   - 命令行方式（已安装 git）:
     ```
     git init
     git add .
     git commit -m "init"
     git branch -M main
     git remote add origin https://github.com/你的用户名/你的仓库.git
     git push -u origin main
     ```
   - 或者网页方式: 直接把本文件夹内容拖拽上传到仓库页面。
3. 进入仓库 → Actions 标签页，会看到 "Build IPA" 工作流自动开始运行（约 3-5 分钟）。
4. 运行完成后，点击最新一次运行记录 → 底部 Artifacts → 下载 `MyWebApp-ipa`。
5. 解压得到 `MyWebApp.ipa`，然后用 Sideloadly / AltStore 安装到 iPhone/iPad（见下方说明）。

## 修改网页内容

- 在线网页模式: 改 `project.yml` 里的 `WebAppURL` 后重新 push。
- 本地网页模式: 直接替换 `www` 文件夹里的内容后重新 push。
- 也可以到仓库 Actions 页面点 "Run workflow" 手动重新构建。

## 关于签名与安装（免费方式）

编译产物是未签名 IPA，可用以下免费方式安装（每 7 天需重新签名一次）:

- **Sideloadly** (Windows): https://sideloadly.io —— 用免费 Apple ID 直接签名安装。
- **AltStore**: https://altstore.io —— 电脑装 AltServer 后可自动续签。

## 注意事项

- Bundle ID: com.haha365.app（可修改，需全局唯一，建议保持默认）。
- 上架 App Store 需要付费开发者账号($99/年) + 正式签名证书，此工具不涉及。
- 网页若使用 HTTP(非HTTPS)，Info.plist 已开启 NSAllowsArbitraryLoads。
