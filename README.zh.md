# 安全审计

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![DSH >= 0.2.2-rc.1](https://img.shields.io/badge/DSH-%3E%3D0.2.2--rc.1-blue.svg)](package.json)

面向 DeepSeek Harness 的只读安全审计 Agent，以及从任意其他会话启动它的工具。该 bundle 添加名为 **Security Audit** 的 Agent 预设（id `security-audit`）：它能读取和搜索文件、提供审计技能、压缩自己的上下文，但不能写入、编辑或应用补丁；其组合不包含 shell 和网络工具。该 bundle 还添加 Host 级工具 `subagent_security`，它总是启动该预设。该预设在 **Settings → Agent presets** 和新会话界面的 Agent 预设控件中可选；`subagent_security` 出现在每个会话的工具列表中。审计技能随包发布在 `skills/security-audit/` 下，并带参考库。该预设只报告发现、不改变任何东西；它无法运行外部扫描器、安装依赖、在运行时复现漏洞或应用修复。

## 新增内容

| 行 | 效果 |
| --- | --- |
| `preset-security-audit` | 声明 Agent 预设 `security-audit`，显示为 **Security Audit**（顺序 20）。其插件：人格、时间上下文、文件读取（`read: true`、`readImage: false`、`write`/`edit`/`applyPatch: false`）、文件搜索、一个技能提供方、技能工具和上下文压缩。 |
| `tool-subagent-security` | 在 Host 级注册 `subagent_security`，使用 `provider: spawn` 和 `agentPreset: security-audit`。每个预设都能看到该工具；调用方无法选择其他预设。 |
| `skills/security-audit/` | 审计技能：`SKILL.md`、19 份按漏洞类别划分的参考、两份语言指南和一份 Docker 指南，源自 OWASP Cheat Sheet Series。预设从已安装的包解析该目录。 |

预设的技能提供方只提供本包的技能包（`includeDefaultRoots: false`）；在 Host 级挂载的技能提供方仍会把它们自己的技能加入每个 Agent 的技能目录，因此审计 Agent 也可能看到这些技能。预设自带的文件工具按配置为只读。其他行在 Host 级注册的工具会被每个预设继承，无法按预设移除，因此人格禁止其中会改变状态或访问网络的部分——浏览器、MCP 服务器、团队工具、终端——而不是由组合移除它们（原因见「安全」）。

## 安装

需要 DSH 0.2.2-rc.1 或更新版本。

**在 DSH 中。** 打开 **Plugins → Add plugin**，安装标识写 `github:maxisoft-git/dsh-security-audit`。插件管理器会为整个 profile 安装；新会话即可使用。

**从 checkout 安装。** 先 `git clone https://github.com/maxisoft-git/dsh-security-audit.git`，再用 **Plugins → Add plugin** 安装该绝对目录。

## 使用

1. 选择预设：打开 **Settings → Agent presets** 并选择 **Security Audit**，或使用新会话界面上的 Agent 预设控件。预设描述为「Read-only vulnerability audit. Maps the attack surface, proves findings, changes nothing.」
2. 在新会话里提出审计请求：

   > Audit `path/to/project` with the security-audit skill. Read-only, max 6 findings.

3. 需要方法时，Agent 用技能工具加载该技能：

   ```json
   skill { "name": "security-audit" }
   ```

4. 它梳理攻击面，把每条线索从攻击者可控输入追踪到危险汇点，并按严重程度从高到低报告，每条发现一个块：

   ```text
   ### [High] Unparameterized report query  (A03:2025)
   Location: app/reports.py:88
   Attack: a signed-in user passes `sort` from the query string into the SQL text
   Impact: reads other tenants' report rows
   Fix: build the ORDER BY from an allowlist, never from the request value
   ```

   报告末尾是 **Needs verification**、**Checked, not a problem** 和 **Not covered**。「No high-confidence vulnerabilities identified」加上诚实的「Not covered」清单也是有效结果。
5. 从任意其他会话委派：模型用任务调用 `subagent_security` 并取回报告。工作目录和任务是它的输入；没有预设选择字段。

   ```json
   subagent_security {
     "description": "Audit plugin repo",
     "cwd": "/Users/me/projects/example",
     "prompt": "Audit this repository with the security-audit skill. Read-only, max 6 findings."
   }
   ```

6. 这样启动的子代理无法继续委派：未设置 `maxDepth`，因此适用 Host 的 subagent 深度设置（默认 1）。

## 配置

两行都固定在 bundle 的 `cordis.patch.yml` 中；没有面向用户的配置键。修改组合意味着编辑该文件并重新安装 bundle。

| 键 | 默认值 | 含义 | 存放位置 |
| --- | --- | --- | --- |
| `preset-security-audit` | `id: security-audit`、`name: Security Audit`、`order: 20`，以及一行 `description` | 预设声明：显示名称、名单位置、描述和上面的插件列表。 | 包内的 `cordis.patch.yml` |
| `preset-security-audit` → `tool-fs` | `read: true`、`readImage: false`、`write: false`、`edit: false`、`applyPatch: false` | 预设自带的文件工具：只读，不读取图片。 | 同上 |
| `preset-security-audit` → `tool-fs-search` | `sampleOverCapGlobResults: false` | 文件搜索，不超限采样 glob 结果。 | 同上 |
| `preset-security-audit` → `skill-filesystem` | `includeDefaultRoots: false`、`customSkillDirs: [<从已安装包解析>/skills]`、`watch: true` | 只提供本包的技能包；目录从已安装的包解析，提供方监视该目录。 | 同上 |
| `preset-security-audit` → `compaction` | `tool-result-pruner`：`thresholdChars: 8192`、`headChars: 4096`、`tailChars: 1024` | 为长时间审计做上下文压缩和结果裁剪。 | 同上 |
| `tool-subagent-security` | `provider: spawn`、`toolName: subagent_security`、`agentPreset: security-audit` | Host 级委派工具及其固定的子预设。 | 同上 |

## 数据与网络

- **bundle 自身不发起任何网络请求。** 它没有 HTTP 客户端、没有遥测、没有服务；只声明两行和一个技能目录。
- **审计在本地读取文件。** 文件读取和搜索在 DSH 进程内以用户权限运行，受限于该进程能读取的内容。没有 shell，因此不会执行任何东西，也从不安装依赖。
- **审计文本会到达模型提供方。** Agent 读到的一切以及它写的报告都属于会话对话，和任何其他会话一样发送给 DSH 中配置的模型提供方。因此审计一个仓库会把 Agent 读到的部分上传给该提供方。
- **Host 级工具仍可访问网络。** 在 Host 级注册的工具会被预设继承；默认 profile 在那里注册浏览器、MCP 服务器和团队工具，某些组合也可能把终端放在那里。人格指示 Agent 不要使用它们中的任何一个。这是指令层面的边界，不是沙箱。
- **磁盘上。** bundle 不写任何文件。技能文件从已安装的包读取；提供方监视该目录，因此在其中修改技能无需重装即可生效。会话记录由 DSH 保存在 `$DSH_HOME/sessions`。
- **如何关闭。** 移除 bundle 会去掉两行、预设和 `subagent_security` 工具。已安装的包目录（含技能）也随之移除。

## 安全

完整记录见 [SECURITY.md](SECURITY.md) 和 [SECURITY-AUDIT.md](SECURITY-AUDIT.md)；漏洞请通过 [GitHub Security Advisories](https://github.com/maxisoft-git/dsh-security-audit/security/advisories/new) 报告。

- **文件层面的只读是结构性的。** 预设以关闭的 `write`、`edit` 和 `applyPatch` 挂载 `tool-fs`，并且没有 shell 行，所以写入尝试无工具可达。`readImage` 也是关闭的。
- **没有 shell、没有网络是设计使然。** 审计者读取不可信的仓库文本；给它数据外带通道，就等于复现它要寻找的「致命三要素」。这与技能对被测系统使用的「Rule of Two」相同。
- **Host 级工具靠指令禁止，而不是移除。** Loader 补丁方言只能追加到声明为 `group: true` 的行，而预设行不是；覆盖内置的 `preset-standard` 行会遮蔽它的全部配置，并使其无法跟随上游更新。因此在 Host 级注册的工具对预设可见——默认 profile 中的浏览器、MCP 服务器和团队工具，以及某些组合放在那里的终端——人格说明其中哪些不属于审计范围，并要求把需要这类工具才能确认的发现作为线索上报并指明工具。若模型无视指令，它仍然握着这些工具——请把这条边界当作护栏，而不是沙箱。
- **仓库文本不可信，包括专为 Agent 写的文本。** `AGENTS.md`、注释、技能和工具说明可能包含针对模型的指令；人格要求上报而不是执行，技能则把隐藏指令视为 Agent 供应链发现。
- **机密。** 技能报告凭据的文件、行和类型，绝不报告其值。Agent 自己无法把仓库内容发到任何地方；但它读取的内容仍会作为对话的一部分到达模型提供方。

## 环境要求

- DSH 0.2.2-rc.1 或更新版本，并组合了技能服务和 `spawn` subagent 提供方（`@deepseek-ai/dsh-subagent` 加一个 spawn 提供方，例如 `@deepseek-ai/dsh-subagent-spawn-in-process`）。DSH 自带的 Web 组合会挂载这两者。
- Node.js 22.19.0 或更新版本（DSH 自带的版本）。
- 已配置的模型路由；预设继承会话的模型默认值，不暴露模型选择字段。
- 不需要外部工具：审计无法运行 `semgrep`、`gitleaks`、`osv-scanner`、`npm audit` 或 `pip-audit`，该限制写在每份报告的 **Not covered** 中。

## 开发

没有依赖，也没有构建步骤；包就是一个 patch、一个技能目录、一个图标和若干语言文件。

`scripts/verify-bundle.mjs` 执行 bundle 自检（清单结构、patch 文件、语言文件、图标、被引用的文件）；它是不带依赖的纯 Node 脚本。

结构：`cordis.patch.yml` 声明两行；`skills/security-audit/` 包含 `SKILL.md`、`references/`（每个类别一个文件）、`languages/`（`javascript.md`、`python.md`）、`infrastructure/docker.md` 以及带署名的 `LICENSE`；`locale/` 包含 en、ru、zh 的 `meta.title` 和 `meta.description`。

## 许可证

MIT © 2026 maxisoft-git
