# 派发环境与故障恢复

## WorkBuddy 本地桥接

桥接用 Windows Python 和 UI Automation 查找指定 WorkBuddy 程序的可见窗口。Codex 和 WorkBuddy 可以各开一个窗口。运行桥接的进程需要能执行本机脚本，并访问 WorkBuddy 所在的交互式 Windows 桌面。

普通 ChatGPT 对话如果无法运行本机脚本或访问目标 Windows 桌面，就无法调用独立桥接。目前已验证整条独立桥接流程的入口是 Windows 桌面版 Codex 的「此电脑」。[Codex 运行环境](https://learn.chatgpt.com/docs/environments/modes)

ChatGPT 桌面版的 Work 模式在环境支持且获得应用操作权限时，可以使用内置 Computer Use。要在 Work 中复用独立桥接，还需实测能否运行本机脚本，并用下方的 `--inspect` 核对目标窗口和新任务页。[Computer Use 官方说明](https://learn.chatgpt.com/docs/computer-use)

独立本地桥接需要在本机安装和配置。使用已配置的桥接入口及独立依赖目录检查窗口。

```powershell
python "<本机桥接脚本>" --deps "<本机依赖目录>" --inspect
```

- 匹配到零个或多个窗口时，核对 WorkBuddy 的可执行文件、Windows 桌面会话和目标窗口。
- 依赖导入失败时，核对 `--deps` 和本机桥接要求。依赖缺失时，按本机桥接的依赖清单安装到独立目录，再检查。
- 找到窗口但队列前置检查失败时，核对新版「新建任务」页面与输入框状态。`fresh_task_page=true`、`composer_count=1`、`composer_empty=true` 表示该页面检查通过。空输入框的 `send_enabled=false` 属于正常状态。
- 发送后查看原会话、`DELIVERY.json` 和任务领取状态。状态不明时按[调动优先级](dispatch-priority.md)暂停并核对。修复后可在隔离目录验证发送、领取、结果回传与文件内容。

WorkBuddy 5.11.3 曾因本机桥接等待旧版「办公」和「选择工作空间」控件而在输入前超时。2026-11-25 的本机修复增加了新版「新建任务」标签选中状态的识别，文件回传也在本机复测通过。共享仓库里的 `desktop_bridge.py` 负责记录投递状态与回执。5.11.3 的页面识别取决于另行配置的独立桥接版本。

## CodeBuddy CLI 连接异常

2026-11-25，本机曾在默认网络探测中遇到 TLS 握手超时或连接重置。随后分别用默认网络和指定的本机代理发出最小模型请求，两条路线均返回预期回复。此前「请求被网络限制拦截」的来源仍待确认，复发时需保留原始报错并据此定位。

- 在运行任务的同一环境核对 `codebuddy --version` 和登录，再用无项目内容的短提示作连通性检查。
- 若出现 TLS 超时或连接重置，对照默认 HTTPS 路径与已配置的代理路径。取得 HTTP 响应可用于判断连接情况。复测模型能否按预期回复，再判断 CLI 是否可用。
- 需要使用已验证的代理时，在启动任务的进程环境设置 `HTTPS_PROXY`。也可用带 `env.HTTPS_PROXY` 的独立设置文件和 `codebuddy --settings "<本次会话配置文件>"` 复测该会话。代理地址和配置按本机实际情况填写。[CodeBuddy 环境变量](https://www.codebuddy.cn/docs/cli/env-vars) · [CodeBuddy CLI 命令参考](https://www.codebuddy.cn/docs/cli/reference)
- 模型能回复但某个工具受限时，记录工具名、相关域名和原始错误。核对权限与网络策略，确认当前任务是否能按约定执行及回传。

在用户明确选择内置桌面操作时，按[桌面操作与回执](desktop-control.md)核对应用是否可操作。独立桥接使用上面的本机检查。
