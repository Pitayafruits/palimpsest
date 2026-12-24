## Palimpsest v0.3.4 · 修复换行后的链接同步

- 修复从 Confluence 同步到本地时，引用块内换行后的链接可能被当成普通文字，导致同步提示“网页内容无法完整转换为 Markdown”的问题。
- 更新后，打开原有文档关联，点击“开始同步”即可重试。无需手动删除换行或修改链接。

### 下载与使用

- Windows x64：完整解压 `Palimpsest-windows-x64.zip`，运行 `Palimpsest.exe`，保留旁边的 `engine` 文件夹。
- macOS Apple Silicon：下载 `Palimpsest-macos-arm64.dmg`，将 `.app` 拖到 Applications。
- macOS Intel：下载 `Palimpsest-macos-x64.dmg`，将 `.app` 拖到 Applications。

Mac 同时提供 ZIP，各平台附有 SHA256SUMS 校验文件。更新应用前请退出旧版本；原有账号、关联与同步记录继续保留。

Mac 包尚未经过 Apple 公证，发行包未使用付费开发者证书签名。需要允许用户名 / 密码 Basic Authentication 的 Confluence Server / Data Center。
