# OpenRect Link 快捷动作规则

本仓库仅分发 OpenRect Link 的签名快捷动作规则、Skill 和接入指引，不包含应用源码、用户的软件清单、设备信息或签名私钥。

- `bundle.json`：客户端读取的签名规则包。
- `catalog.json`：便于审阅的同版本规则明文；客户端以签名包为准。
- `public-key.txt`：供人工核对的发布公钥。客户端固定内置公钥，不从网络替换信任根。
- `skills/openrect-shortcuts/SKILL.md`：用于配置 OpenRect 快捷动作的 Agent Skill。

## 使用

在桌面 OpenRect Link 的「快捷键 → 让 Agent 帮我设置」中开启接入，再复制 Skill 或 MCP 指引给有本机工具权限的 Agent。仅加载提示词不能访问电脑。

Skill 可用于发现相关软件和动作、提交方案；方案需要用户在桌面快捷键页确认后才成为手机上的按钮。配置接口不执行按键、不读屏幕、不采集语音，不提供任意文件或命令执行。

本地命令由安装包内的程序提供，无需安装 Node 或 Python。macOS 默认程序路径：

```
/Applications/OpenRect Link.app/Contents/MacOS/openrect-link
```

将完整路径作为一个程序参数调用，附加 `--shortcuts help`、`--shortcuts guide`、`--shortcuts catalog`。提案用 `--shortcuts propose` 从 stdin 读取 JSON；保留 requestId，用 `--shortcuts status <id>` 查询确认结果。当前具体接口以 `guide` 返回值为准。

支持 MCP 的本机 Agent 可使用同一程序及参数 `--shortcuts-mcp`。各客户端的配置格式不同，请使用应用内生成的指引。

## 更新与兼容

规则只描述客户端已有的能力，不包含可执行代码。客户端验证签名、schema、engine 和单调 revision，下载失败或不兼容时继续使用上次可用缓存／内置规则。规则更新产生候选建议，保留已保存的自定义动作。新增系统能力仍可能需要更新应用。

软件菜单／实际配置与默认键位分别标记。默认值不是对本机设置的验证；按键回执、音量或进程取音状态也不是识别成功证据。应用菜单动作需要目标软件在前台。当前只适配部分相关软件，未承诺读取所有应用的所有热键。

发布者应从维护工程生成规则并签名，提高 revision，审核明文与签名包内容一致后发布。私钥不进入此仓库。发布规则不自动修改系统或第三方软件的设置。
