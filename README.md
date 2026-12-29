# cage-vscodium-app

[Claude Cage](https://github.com/Lee-xeo/Claude-Cage) 的 VSCodium 插件。安装后，可以从侧栏打开 VSCodium，直接编辑虚拟机内的项目文件。

插件本体在 [`vscodium-app`](vscodium-app)，功能、设置和联网说明见[插件说明](vscodium-app/README.md)。

![在 Cage 中打开的 VSCodium](docs/images/editor.webp)

## 为什么做这个插件

在 Cage 里开发，项目可以放在电脑上，也可以放在虚拟机里。

**项目放在电脑上**，有两种用法，都不太顺手：

- **添加为 Cage 项目**：文件夹通过 SSH 挂载（sshfs）进虚拟机，每次读写都要经过这层连接。遇到 `node_modules` 这类有大量小文件的目录，速度会很慢。电脑和虚拟机的系统不同时，依赖也不能共用。例如，在 Windows 上安装的 npm 包如果带有原生二进制文件，到了 Linux 虚拟机里就无法运行，需要重新安装。
- **让 AI 直接操作电脑**：不用挂载，但 AI 只能通过主机命令和专门的文件工具来访问项目，不如在自己的环境里灵活。

**项目放在虚拟机里**，就没有这些问题。把仓库直接克隆到虚拟机，文件读写走本地磁盘，依赖只需按 Linux 安装一份，AI 也能直接使用环境里的全部工具。

这种方式缺少一个方便的界面，用来查看 AI 改了哪些文件，以及 Git 有哪些变更。这个插件把 VSCodium 放进 Cage 侧栏，让你直接打开虚拟机里的项目，浏览代码、查看 diff 和管理 Git 提交。

## 安装

### 让 AI 安装

先在 Cage 的「插件设置」中开启「允许 Claude 使用这台电脑」，然后把下面这段话发给 Cage 里的 Claude：

```text
请帮我安装这个 Cage 插件：https://github.com/lsby-lab/cage-vscodium-app

1. 阅读仓库的 README，检查 vscodium-app 文件夹里的内容。
2. 把 vscodium-app 文件夹复制到我电脑（不是虚拟机）的 ~/.claude-cage/plugins/ 下。如果已有同名插件，先移到 ~/.claude-cage/plugins-removed/ 备份。
3. 重新加载 Cage 插件，确认 vscodium-app 已被识别。
4. 在虚拟机的 ~/.config/VSCodium/User/settings.json 中把 files.simpleDialog.enable 设为 true，保留已有的其他设置。
5. 告诉我接下来需要在 Cage 里点击什么。
```

过程中 Cage 会弹窗请你确认对电脑的操作。完成后，在插件页找到 VSCodium，点击下载并安装，再从侧栏打开。

### 手动安装

1. 把 `vscodium-app` 文件夹复制到本机的 `~/.claude-cage/plugins/` 下（Windows 为 `%USERPROFILE%\.claude-cage\plugins\`）。
2. 在 Cage 的插件页点击「重新加载」。
3. 找到 VSCodium，下载并安装，然后从侧栏打开。
4. 首次打开后，按[插件说明](vscodium-app/README.md#首次使用设置打开文件夹)开启编辑器自带的文件选择框，这样「打开文件夹」显示的才是虚拟机内的目录。

## 校验

[cage-plugins](https://github.com/Lee-xeo/cage-plugins) 的打包脚本会检查清单、多语言说明和许可证。把 `vscodium-app` 复制到该仓库的 `plugins/` 下，在 `authors.json` 登记作者，然后运行：

```bash
python3 scripts/build.py
```

单独检查版本解析：

```bash
python3 vscodium-app/resolve.py amd64
```

## 许可证

插件代码采用 [MIT 许可证](LICENSE)。VSCodium 的许可证见 [vscodium-app/LICENSE](vscodium-app/LICENSE)。
