# AI Deck Updates

AI Deck 桌面端与安卓端的 OTA 更新分发仓库（不含源码）。

## 布局

- 分支即更新通道：`stable` / `beta`
- 桌面（Tauri updater）：`desktop/<channel>/darwin-aarch64/latest.json`
- 安卓（原生版本提示）：`mobile/<channel>/android/latest.json`（APK 同分支镜像）
- 安装包归档：GitHub Releases（按 tag）

## 客户端端点

- 桌面：`https://raw.githubusercontent.com/mailforyourobot/ai-deck-release/<channel>/desktop/<channel>/darwin-aarch64/latest.json`
- 安卓：`https://raw.githubusercontent.com/mailforyourobot/ai-deck-release/<channel>/mobile/<channel>/android/latest.json`
