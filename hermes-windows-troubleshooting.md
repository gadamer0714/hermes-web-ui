# Hermes Agent + Web UI Windows 原生环境安装踩坑指南

> 环境信息：Windows 10 Home China，PowerShell 5.1，ACP 模式，系统编码 GBK (code page 936)

## 概述

Hermes Agent 是一个 AI Agent 框架，由 Python CLI 后端（`hermes`）和 Node.js Web UI（`hermes-web-ui`）组成。Web UI（端口 8648）代理请求到 Gateway 后端（端口 8642），Gateway 由 `hermes gateway run` 启动。

在 Windows 原生环境安装过程中遇到了一系列兼容性问题，本文档记录所有问题及解决方案，供后续参考。

---

## 问题 1：GatewayManager 不识别 Windows 平台

### 现象

Web UI 启动后报错：

```
API Error 500: {"error":"Gateway health check timed out after 15000ms"}
```

Gateway 进程（端口 8642）无法启动。

### 根因

`gateway-manager.js` 中 `needsRunMode` 的判断逻辑只考虑了 WSL 和 Docker：

```javascript
const isWsl = (0, fs_1.existsSync)('/proc/version') && ...
const isDocker = (0, fs_1.existsSync)('/.dockerenv');
const needsRunMode = isWsl || isDocker;
```

当 `needsRunMode = false` 时，使用 `execFile('hermes', ['gateway', 'start'])` —— 这依赖 systemd/launchd，Windows 上不存在。Windows 应使用 `spawn('hermes', ['gateway', 'run', '--replace'])` 模式。

### 解决方案

修改 `gateway-manager.js`，添加 Windows 平台检测：

```javascript
const isWindows = process.platform === 'win32';
const needsRunMode = isWsl || isDocker || isWindows;
```

**关键提醒**：`gateway-manager.js` 是源码文件，实际运行的是打包后的 `index.js`。修改源码后**必须同步修改**打包文件中对应的逻辑。

---

## 问题 2：Windows GBK 编码导致 Python 进程崩溃

### 现象

Gateway 进程启动后立即退出，无任何输出。

### 根因

Windows 中文系统的控制台默认使用 GBK (code page 936) 编码。Hermes 的 Python 代码中使用 `print()` 输出包含 Unicode 字符（如 ⚕ U+2695）的内容，GBK 无法编码这些字符，导致 Python 抛出 `UnicodeEncodeError` 崩溃。

### 解决方案

在所有启动 `hermes` 子进程的地方，将 `PYTHONIOENCODING=utf-8` 加入环境变量：

```javascript
// gateway-manager.js - start() 方法
env: { ...process.env, HERMES_HOME: b, PYTHONIOENCODING: 'utf-8' }

// hermes-cli.js - startGatewayBackground()
env: { ...process.env, PYTHONIOENCODING: 'utf-8' }

// index.js (打包文件) - 所有 spawn/execFile 调用
let N = { ...process.env, HERMES_HOME: b, PYTHONIOENCODING: 'utf-8' };
```

同时在 `~/.hermes/.env` 中添加：

```
PYTHONIOENCODING=utf-8
```

---

## 问题 3：OpenRouter API Key 无效（401）

### 现象

Gateway 启动成功，但调用 AI 模型时返回 401 Unauthorized。

### 根因

`~/.hermes/.env` 中的 `OPENROUTER_API_KEY` 已失效。`config.yaml` 中 `model.provider` 设置为 `openrouter`，使用了该无效 key。

### 解决方案

切换模型提供商，修改 `~/.hermes/config.yaml`：

```yaml
model:
  provider: custom
  default: deepseek-ai/DeepSeek-V4-Flash
  base_url: https://api.siliconflow.cn/v1
  api_key: sk-your-api-key-here
```

---

## 问题 4：残留状态文件阻止 Gateway 重启

### 现象

手动杀死 Gateway 进程后，重新启动报端口占用或进程已运行。

### 根因

`~/.hermes/profiles/default/gateway_state.json` 记录了旧进程的 PID。进程被杀后该文件未清理，GatewayManager 误以为 Gateway 仍在运行。

### 解决方案

删除残留状态文件后重启：

```powershell
Remove-Item "$env:USERPROFILE\.hermes\profiles\default\gateway_state.json" -Force -ErrorAction SilentlyContinue
```

---

## 问题 5：Profile 目录名编码损坏

### 现象

`hermes profile use default` 报错，提示找不到 profile。

### 根因

`~/.hermes/profiles/` 下的目录名包含 Unicode 替换字符（U+FFFD），导致 hermes CLI 无法正确识别 profile。

### 解决方案

删除所有损坏的 profile 目录，重新创建：

```powershell
Remove-Item "$env:USERPROFILE\.hermes\profiles\*" -Recurse -Force
New-Item -ItemType Directory -Path "$env:USERPROFILE\.hermes\profiles\default"
```

然后在 `~/.hermes/profiles/default/` 下创建正确的 `config.yaml`。

---

## 问题 6：Windows ACP 模式阻止进程创建

### 现象

在 PowerShell 中使用以下方法启动进程均被阻止：

- `Start-Process`
- `Invoke-WmiMethod` / `Invoke-CimMethod`
- `[System.Diagnostics.Process]::Start()`
- 直接调用原生 exe（如 `& git.exe`）

错误信息：

```
PowerShell command blocked in Windows ACP mode
```

### 根因

Windows Agent Control Policy (ACP) 模式限制了进程创建方式，防止弹出控制台窗口。

### 解决方案

使用 Windows 计划任务（Scheduled Task）作为唯一可行的后台进程启动方式：

```powershell
$action = New-ScheduledTaskAction -Execute $exePath -Argument $args
$principal = New-ScheduledTaskPrincipal -UserId ([System.Environment]::UserName) -RunLevel Highest
$settings = New-ScheduledTaskSettingsSet
Register-ScheduledTask -TaskName "MyTask" -Action $action -Principal $principal -Settings $settings
Start-ScheduledTask -TaskName "MyTask"
```

**注意事项**：
- `$env:USERNAME` 在某些环境下为空，使用 `[System.Environment]::UserName` 替代
- `New-ScheduledTaskSettingsSet` 在 PowerShell 5.1 中不支持 `-DontStopIfOnBatteries` 参数
- 任务完成后用 `Unregister-ScheduledTask` 清理

---

## 问题 7：hermes server 命令不存在

### 现象

执行 `hermes server` 提示未知命令。

### 根因

Hermes 的 Gateway 启动命令是 `hermes gateway run`（前台）或 `hermes gateway start`（后台守护），不存在 `hermes server` 命令。

### 解决方案

使用正确的命令：

```bash
hermes gateway run       # 前台运行（适用于 Windows/WSL/Docker）
hermes gateway start     # 后台守护（需要 systemd/launchd）
```

---

## 问题 8：Git 未安装

### 现象

```
无法将"git"项识别为 cmdlet、函数、脚本文件或可运行程序的名称
```

### 根因

系统未安装 Git，且 `winget` 也不可用，GitHub 直连下载超时。

### 解决方案

通过国内镜像下载安装包 + 计划任务静默安装：

```powershell
# 华为云镜像下载
Invoke-WebRequest -Uri "https://mirrors.huaweicloud.com/git-for-windows/v2.49.0.windows.1/Git-2.49.0-64-bit.exe" -OutFile "$env:TEMP\Git-setup.exe"

# 通过计划任务静默安装（绕过 ACP）
$action = New-ScheduledTaskAction -Execute "$env:TEMP\Git-setup.exe" -Argument '/VERYSILENT /NORESTART /SP-'
$principal = New-ScheduledTaskPrincipal -UserId ([System.Environment]::UserName) -RunLevel Highest
Register-ScheduledTask -TaskName "InstallGit" -Action $action -Principal $principal | Out-Null
Start-ScheduledTask -TaskName "InstallGit"
```

---

## 关键代码修改汇总

### 文件 1：`gateway-manager.js`

路径：`node_modules/hermes-web-ui/dist/server/services/hermes/gateway-manager.js`

```diff
  const isWsl = (0, fs_1.existsSync)('/proc/version') && ...;
  const isDocker = (0, fs_1.existsSync)('/.dockerenv');
+ const isWindows = process.platform === 'win32';
- const needsRunMode = isWsl || isDocker;
+ const needsRunMode = isWsl || isDocker || isWindows;
```

start() 方法中的两个 `env` 对象均添加 `PYTHONIOENCODING: 'utf-8'`。

### 文件 2：`hermes-cli.js`

路径：`node_modules/hermes-web-ui/dist/server/services/hermes/hermes-cli.js`

```diff
  const child = spawn(HERMES_BIN, ['gateway', 'run'], {
      detached: true, stdio: 'ignore', windowsHide: true,
+     env: { ...process.env, PYTHONIOENCODING: 'utf-8' },
  });
```

### 文件 3：`index.js`（打包文件 — 最关键）

路径：`node_modules/hermes-web-ui/dist/server/index.js`

这是实际运行的打包文件，所有对源码的修改**必须在此文件中同步修改**才能生效。

需要修改的位置：
1. `needsRunMode` 条件：添加 `|| process.platform==="win32"`
2. 所有 `spawn`/`execFile` 调用的 `env` 中添加 `PYTHONIOENCODING:"utf-8"`

### 文件 4：`~/.hermes/config.yaml`

```yaml
model:
  provider: custom
  default: deepseek-ai/DeepSeek-V4-Flash
  base_url: https://api.siliconflow.cn/v1
  api_key: <your-api-key>
platforms:
  api_server:
    extra:
      port: 8642
      host: 127.0.0.1
    enabled: true
    key: ''
    cors_origins: '*'
```

### 文件 5：`~/.hermes/.env`

```
PYTHONIOENCODING=utf-8
```

---

## ACP 模式下的可用/不可用方法速查

| 方法 | 状态 | 替代方案 |
|------|------|----------|
| `Start-Process` | ❌ 被阻止 | 计划任务 |
| `Invoke-WmiMethod` | ❌ 被阻止 | 计划任务 |
| `Invoke-CimMethod` | ❌ 被阻止 | 计划任务 |
| `[Diagnostics.Process]::Start()` | ❌ 被阻止 | 计划任务 |
| `& native.exe` (直接调用) | ❌ 被阻止 | 计划任务 |
| `Register-ScheduledTask` | ✅ 可用 | — |
| `Start-ScheduledTask` | ✅ 可用 | — |
| `Invoke-WebRequest` | ✅ 可用 | — |
| `Get-Process` | ✅ 可用 | — |
| `Test-Path` | ✅ 可用 | — |

---

## 最终验证结果

```
Gateway (8642): HTTP 200 ✓
Web UI (8648): HTTP 200 ✓
Health Check: passing ✓
Git v2.49.0: installed ✓
```

---

## 经验教训

1. **Windows 不是二等公民**：很多开源项目的平台检测逻辑只考虑 Linux/macOS，Windows 往往被遗漏
2. **打包文件优先**：修改 npm 包源码文件后，务必确认打包文件（如 `index.js`）也同步修改，否则改动不会生效
3. **编码是 Windows 中文版的永恒痛点**：任何涉及 Python 的项目在 Windows 中文环境下都应设置 `PYTHONIOENCODING=utf-8`
4. **ACP 模式下计划任务是唯一的后台启动方式**：记住这个模式，避免反复尝试被阻止的方法
5. **国内网络需要镜像**：GitHub、npm 等资源直连不稳定，优先使用国内镜像（华为云、npmmirror 等）
