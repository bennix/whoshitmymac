<div align="center">
  <img src="Artwork/AppIcon-master.png" alt="WhoShitOnMyMac icon" width="144" />
  <h1>WhoShitOnMyMac</h1>
  <p>看清是谁把硬盘弄脏了。</p>
</div>

WhoShitOnMyMac 是一款安全优先的原生 macOS 清理与卸载工具。它扫描目录并按占用容量展示疑似垃圾，检查可说明来源的垃圾文件，并在卸载应用前展示关联残留。

## 下载

[下载已签名并经过 Apple 公证的 v1.1.1 DMG](https://github.com/bennix/whoshitmymac/releases/download/v1.1.1/WhoShitOnMyMac-1.1.1.dmg)

- macOS 14 Sonoma 或更高版本
- 支持 Apple Silicon 与 Intel Mac
- Developer ID 签名与 Hardened Runtime

## 功能

- **目录扫描**：轻量计数并批量写入快照，按根级文件与文件夹的递归总容量排序，显示疑似垃圾数量和预计可清理空间。
- **垃圾扫描**：按缓存、日志、浏览器、开发工具、安装包和工程产物等类别检查空间。
- **微信括号副本**：只处理 `xwechat_files` 里文件名末尾带 `(1)` / `(2)` 的附件，并且 MD5 与某份无括号原件相同；标题中间的中文括号不算副本。勾选后可单独移到废纸篓，不影响其他待删除项。
- **应用卸载**：预览应用本体和关联残留；运行中的应用可先正常退出、超时后强退，首次清理时会按需通过一次 macOS 管理员认证批量处理受保护项目。
- **安全保护**：系统路径黑名单、用户白名单、预览队列和操作历史。
- **可恢复删除**：默认只移动到废纸篓，不直接永久删除。

## 本地构建

```bash
xcodebuild test \
  -project WhoShitOnMyMac.xcodeproj \
  -scheme WhoShitOnMyMac \
  -destination 'platform=macOS,arch=arm64' \
  -only-testing:WhoShitOnMyMacTests \
  CODE_SIGNING_ALLOWED=NO

xcodebuild build \
  -project WhoShitOnMyMac.xcodeproj \
  -scheme WhoShitOnMyMac \
  -configuration Release \
  -destination 'generic/platform=macOS'
```

正式分发需要 Apple Developer Program 的 `Developer ID Application` 证书，并在打包后通过 Apple Notary Service 公证。

## Landing Page

公开 Landing Page：[bennix.github.io/whoshitmymac](https://bennix.github.io/whoshitmymac/)

- [`docs`](docs) 是 GitHub Pages 静态版本。
- [`site`](site) 是 Sites/Vinext 版本。

```bash
cd site
npm install
npm run dev
```

## 安全说明

清理工具会接触文件系统。请先查看扫描结果和待处理队列，并为重要数据保留独立备份。无法证明安全、处于占用状态或受系统保护的目标会被跳过。

## Official distribution territory and assumption of risk

**Worldwide distribution excluding the European Economic Area (EEA).** The maintainer offers this non-commercial community release outside the EEA. The maintainer distributes this release free of charge, does not display advertisements in it, and does not collect or monetize users’ personal data in connection with its distribution. The EEA comprises the Member States of the European Union, Iceland, Liechtenstein and Norway. The maintainer does not offer official installers, system images, pre-built binaries, binary updates or support to persons located in the EEA. If you are located in the EEA, please do not download these materials from the maintainer’s official distribution channels.

**Source code and future releases.** The license accompanying each version governs that version. For any future version expressly released under separate terms excluding the EEA, persons located in the EEA must not download, clone or compile the covered source code to the extent provided by those terms and permitted by applicable law. This notice preserves rights already granted, including rights under applicable open-source and third-party licenses.

**Disclaimer and user responsibility.** To the fullest extent permitted by applicable law, the software and associated materials are provided “as is,” without warranty of any kind. Users assume the risks of their own acquisition, compilation, installation and use, and are responsible for complying with laws applicable to their conduct. Back up important data, isolate experimental workflows and verify automated output. To the fullest extent permitted by law, the maintainer disclaims liability for loss of data, damage to systems or other loss arising from such use. Mandatory statutory rights and liability that cannot lawfully be excluded remain unaffected.
