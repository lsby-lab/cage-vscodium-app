# cage-vscodium-app

[Claude Cage](https://github.com/Lee-xeo/Claude-Cage) 的 VSCodium 插件。安装后，可以从侧栏打开 VSCodium，直接编辑虚拟机内的项目文件。

插件本体在 [`vscodium-app`](vscodium-app)，功能、设置和联网说明见[插件说明](vscodium-app/README.md)。

## 手动安装

1. 把 `vscodium-app` 文件夹复制到本机的 `~/.claude-cage/plugins/` 下（Windows 为 `%USERPROFILE%\.claude-cage\plugins\`）。
2. 在 Cage 的插件页点击「重新加载」。
3. 找到 VSCodium，下载并安装，然后从侧栏打开。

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
