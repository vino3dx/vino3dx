# MCP 配置汇总

本文档汇总 Antigravity 的 `mcpServers` 配置和 Codex 的 `config.toml` 配置。两个配置分别保留为独立代码块，可直接复制。

## 1. Antigravity — MCP JSON

```json
{
  "mcpServers": {
    "mcp-for-blender": {
      "command": "C:\\Users\\Administrator\\.local\\bin\\uvx.exe",
      "args": [
        "mcp-for-blender"
      ]
    },
    "EngineWire": {
      "url": "http://127.0.0.1:3000/mcp",
      "headers": {
        "X-MCP-Capability-Token": "740817a15aaafe4ca093302b3955a13b589df038c8b9e24b93c281b086dec856"
      }
    },
    "vino-godot-mcp": {
      "command": "vino-godot-mcp",
      "args": [],
      "env": {
        "GODOT_PATH": "E:/Program Files/Godot Engine/Godot_v4.6.3-stable_win64.exe/Godot_v4.6.3-stable_win64_console.exe",
        "VINO_GODOT_MCP_LOG": "debug"
      }
    },
    "jsdesign": {
      "command": "npx",
      "args": [
        "-y",
        "jsdesign-mcp"
      ]
    }
  }
}
```

## 2. Codex — config.toml

```toml
model = "gpt-5.6-luna"
model_reasoning_effort = "low"

notify = [ "C:\\Users\\Administrator\\AppData\\Local\\OpenAI\\Codex\\runtimes\\cua_node\\5649c8f9b0cb6b03\\bin\\node_modules\\@oai\\sky\\bin\\windows\\codex-computer-use.exe", "turn-ended" ]

[marketplaces.openai-bundled]
source_type = "local"
source = '\\\\?\C:\Users\Administrator\.codex\.tmp\bundled-marketplaces\openai-bundled'

[marketplaces.openai-primary-runtime]
source_type = "local"
source = '\\\\?\C:\Users\Administrator\.cache\codex-runtimes\codex-primary-runtime\plugins\openai-primary-runtime'

[features]
js_repl = false

[plugins."canva@openai-curated"]
enabled = true

[plugins."visualize@openai-bundled"]
enabled = true

[plugins."computer-use@openai-bundled"]
enabled = true

[plugins."documents@openai-primary-runtime"]
enabled = true

[plugins."pdf@openai-primary-runtime"]
enabled = true

[plugins."spreadsheets@openai-primary-runtime"]
enabled = true

[plugins."presentations@openai-primary-runtime"]
enabled = true

[plugins."template-creator@openai-primary-runtime"]
enabled = true

[plugins."codex-app-tools@openai-bundled"]
enabled = true

[plugins."browser@openai-bundled"]
enabled = true

[plugins."unified-computer-use@openai-bundled"]
enabled = true

[desktop]
conversationDetailMode = "STEPS_COMMANDS"
ambient-suggestions-enabled = true
appearanceTheme = "dark"
selected-avatar-id = "hoots"
avatar-overlay-mascot-width-px = 80
sansFontSize = 14
appearanceDarkCodeThemeId = "codex"
localeOverride = "zh-CN"
migratedFollowUpQueueToSteer = true

[desktop.open-in-target-preferences]
global = "vscode"

[desktop.open-in-target-preferences.perPath]
'D:\Lab\ar_football_game' = "vscode"

[desktop.appearanceDarkChromeTheme]
accent = "#0169cc"
accentSource = "custom"
contrast = 60
ink = "#fcfcfc"
opaqueWindows = false
surface = "#111111"

[desktop.appearanceDarkChromeTheme.fonts]

[desktop.appearanceDarkChromeTheme.semanticColors]
diffAdded = "#00a240"
diffRemoved = "#e02e2a"
skill = "#b06dff"

[windows]
sandbox = "elevated"

[projects.'c:\users\administrator\documents\codex\2026-06-01\godot4-6']
trust_level = "trusted"

[projects.'c:\users\administrator\documents\codex\2026-06-01\files-mentioned-by-the-user-txt']
trust_level = "trusted"

[projects.'c:\users\administrator\documents\codex\2026-06-06\codex-godot-ar-mvp-1-godot']
trust_level = "trusted"

[projects.'c:\users\administrator\documents\publii']
trust_level = "trusted"

[projects.'c:\users\administrator\documents\codex\2026-07-13\zh']
trust_level = "trusted"

[projects.'d:\lab\ar_football_game']
trust_level = "trusted"

[projects.'e:\download\misc']
trust_level = "trusted"

[projects.'d:\projects\yilongjianzhiguan\panoproject']
trust_level = "trusted"

[projects.'c:\users\administrator\documents\codex\2026-08-13\create-a-pet-based-on-what']
trust_level = "trusted"

[projects.'d:\code\kitchen-assistant']
trust_level = "trusted"

[projects.'d:\code\license-generator']
trust_level = "trusted"

[projects.'d:\builds\仪陇剪纸馆\output']
trust_level = "trusted"

[projects.'d:\dev\godot-ai-mcp']
trust_level = "trusted"

[projects.'d:\dev\aegis']
trust_level = "trusted"

[projects.'d:\mcp\godot-ai-mcp']
trust_level = "trusted"

[projects.'d:\dev\avisio']
trust_level = "trusted"

[projects.'d:\projects\maoergai']
trust_level = "trusted"

[mcp_servers.node_repl]
args = []
command = 'C:\Users\Administrator\AppData\Local\OpenAI\Codex\runtimes\cua_node\5649c8f9b0cb6b03\bin\node_repl.exe'
env_vars = ["BROWSER_USE_ACCESS_EXECUTOR_ID", "BROWSER_USE_ACCESS_PIPE_PATH", "BROWSER_USE_ACCESS_VERIFYING_IDENTITY", "CODEX_WINDOWS_REGISTERED_CORE"]
startup_timeout_sec = 120

[mcp_servers.node_repl.env]
NODE_REPL_NATIVE_PIPE_CONNECT_TIMEOUT_MS = "1000"
NODE_REPL_NODE_MODULE_DIRS = 'C:\Users\Administrator\AppData\Local\OpenAI\Codex\runtimes\cua_node\5649c8f9b0cb6b03\bin\node_modules'
NODE_REPL_NODE_PATH = 'C:\Users\Administrator\AppData\Local\OpenAI\Codex\runtimes\cua_node\5649c8f9b0cb6b03\bin\node.exe'
NODE_REPL_TRUSTED_CODE_PATHS = 'C:\Users\Administrator\.codex;C:\Users\Administrator\AppData\Local\OpenAI\Codex\runtimes\cua_node\5649c8f9b0cb6b03\bin\node_modules'
CODEX_HOME = 'C:\Users\Administrator\.codex'
BROWSER_USE_AVAILABLE_BACKENDS = "chrome,iab,mcpapps"
BROWSER_USE_TINYSKY_ENABLED = "1"
NODE_REPL_INSTRUCTIONS_USE_CASE_BROWSER = ""
NODE_REPL_INSTRUCTIONS_USE_CASE_CHROME = ""
BROWSER_USE_CODEX_APP_BUILD_FLAVOR = "prod"
BROWSER_USE_CODEX_APP_VERSION = "26.1120.50957"
NODE_REPL_TRUSTED_SERVICES = '{"browser":"C:/Users/Administrator/.codex/plugins/cache/openai-bundled/browser/26.1120.50957/scripts/browser-service.mjs","sky":"@oai/sky/service"}'
SKY_CUA_NATIVE_PIPE = "1"
SKY_CUA_NATIVE_PIPE_DIRECTORY = '\\\\.\\pipe\\codex-computer-use-35d34142-9c03-4838-b6e8-0102807c1039'
CODEX_CLI_PATH = 'C:\Users\Administrator\AppData\Local\OpenAI\Codex\bin\05cc0fd428644ef6\codex.exe'
NODE_REPL_UNTRUSTED_ENV_ALLOWLIST = "CODEX_WINDOWS_REGISTERED_CORE"
NODE_REPL_LAZY_TRUSTED_WORKER = "0"
NODE_REPL_INSTRUCTIONS_USE_CASE_COMPUTER_USE = ""

[mcp_servers.vino_godot_mcp]
enabled = true
command = "npx"
args = ["-y", "vino-godot-mcp"]
cwd = 'D:\Workspace\Godot'

[mcp_servers.vino_godot_mcp.env]
GODOT_PATH = 'E:\Program Files\Godot Engine\Godot_v4.6.3-stable_win64.exe\Godot_v4.6.3-stable_win64_console.exe'
VINO_GODOT_MCP_LOG = "debug"

[mcp_servers.jsdesign-mcp]
enabled = true
command = "npx"
args = ["-y", "jsdesign-mcp"]

[mcp_servers.mcp-for-blender]
enabled = true
command = 'C:\Users\Administrator\.local\bin\uvx.exe'
args = ["mcp-for-blender"]

[mcp_servers.EngineWire]
enabled = true
url = "http://127.0.0.1:3000/mcp"

[mcp_servers.EngineWire.http_headers]
X-MCP-Capability-Token = "740817a15aaafe4ca093302b3955a13b589df038c8b9e24b93c281b086dec856"

[[skills.config]]
path = 'C:\Users\Administrator\.codex\skills\hatch-pet\SKILL.md'
enabled = false
```
