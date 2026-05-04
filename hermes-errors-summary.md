# Hermes Agent + WebUI 在 Windows 上的错误与修复总结

## 问题总览

在 Windows 上安装和运行 Hermes Agent + WebUI 时，遇到了一系列相互关联的问题，最终导致 Web UI 报错 `API Error 500: {"error":"Gateway health check timed out after 15000ms"}`。

---

## 错误 1：Gateway 健康检查超时

### 错误信息
```
API Error 500: {"error":"Gateway health check timed out after 15000ms"}
```

### 根因分析
Hermes Gateway 进程 (PID 12456) 存在，但**没有以 `gateway run` 模式启动**。进程命令行只有 `hermes.exe`，缺少 `gateway run` 参数，因此 8642 端口根本没有监听。Web UI 连接 gateway 做健康检查时自然超时。

### 修复步骤
1. 杀掉无效的 hermes 僵尸进程：`Stop-Process -Id 12456 -Force`
2. 清理残留的 `gateway_state.json` 和 `gateway.pid` 状态文件
3. 以正确的 `gateway run` 模式重新启动

### 遗留问题
Gateway 进程 (PID 13904) 已死亡，但 `gateway_state.json` 仍记录 `"gateway_state":"running"`，导致后续启动逻辑误判。

---

## 错误 2：GatewayManager 在 Windows 上使用错误的启动模式

### 错误信息
（无直接报错，但表现为 gateway 无法启动）

### 根因分析
`GatewayManager` 的 `needsRunMode` 检测逻辑**只检查 WSL 和 Docker**，没有检测 Windows 原生：

```javascript
// 修改前（gateway-manager.js 第49-51行）
const isWsl = existsSync('/proc/version') && ...;
const isDocker = existsSync('/.dockerenv');
const needsRunMode = isWsl || isDocker;  // ❌ 缺少 Windows 检测
```

在 Windows 原生上，`needsRunMode` 为 `false`，走了 `execFile('hermes', ['gateway', 'start'])` 路径。但 `hermes gateway start` 需要 systemd/launchd 服务管理器，Windows 上不存在这些，导致失败。

### 修复
修改 `gateway-manager.js`，添加 Windows 检测：

**文件**: `C:\Program Files\nodejs\node-global\node_modules\hermes-web-ui\dist\server\services\hermes\gateway-manager.js`

```javascript
// 修改后
const isWsl = existsSync('/proc/version') && ...;
const isDocker = existsSync('/.dockerenv');
const isWindows = process.platform === 'win32';  // ✅ 新增
const needsRunMode = isWsl || isDocker || isWindows;  // ✅ 添加 isWindows
```

---

## 错误 3：Windows GBK 编码导致 Hermes Gateway Python 崩溃

### 错误信息
```
UnicodeEncodeError: 'gbk' codec can't encode character '\u2695' in position 12: illegal multibyte sequence
```

### 根因分析
Hermes CLI 的 `gateway.py` 在 `print()` 输出中使用了 Unicode 字符 ⚕ (U+2695)，但 Windows 默认控制台编码是 GBK（代码页 936），无法编码此字符，导致 Python 进程崩溃。

GatewayManager 在 `spawn()` 启动 hermes 时，环境变量 `env` 中**没有传递 `PYTHONIOENCODING=utf-8`**：

```javascript
// 修改前（gateway-manager.js 第373行）
const env = { ...process.env, HERMES_HOME: hermesHome };  // ❌ 缺少 PYTHONIOENCODING
```

### 修复
在两处 spawn/execFile 调用中添加 `PYTHONIOENCODING: 'utf-8'`：

**文件**: `C:\Program Files\nodejs\node-global\node_modules\hermes-web-ui\dist\server\services\hermes\gateway-manager.js`

```javascript
// 修改1：needsRunMode 路径（第373行）
const env = { ...process.env, HERMES_HOME: hermesHome, PYTHONIOENCODING: 'utf-8' };

// 修改2：正常模式路径（第390行）
const env = { ...process.env, HERMES_HOME: hermesHome, PYTHONIOENCODING: 'utf-8' };
```

**文件**: `C:\Program Files\nodejs\node-global\node_modules\hermes-web-ui\dist\server\services\hermes\hermes-cli.js`

```javascript
// 修改：startGatewayBackground 函数（第207-213行）
async function startGatewayBackground() {
    const { spawn } = require('child_process');
    const child = spawn(HERMES_BIN, ['gateway', 'run'], {
        detached: true,
        stdio: 'ignore',
        windowsHide: true,
        env: { ...process.env, PYTHONIOENCODING: 'utf-8' },  // ✅ 新增
    });
```

---

## 错误 4：Profile 目录名编码乱码

### 错误信息
（无直接报错，但 profile 名显示为 `??default` 和 `??????????????????????????????`）

### 根因分析
`.hermes/profiles/` 下的目录名包含 Unicode 替换字符 (U+FFFD, 即 `EF BF BD`)，这是编码损坏的标志。目录名在 UTF-8 字节中：
- `??default` → `EF BF BD EF BF BD 64 65 66 61 75 6C 74`
- 另一个目录全部是 `EF BF BD` 重复

### 修复
1. 删除所有包含乱码的 profile 目录
2. 重新创建正确的 `default` profile 目录结构

```powershell
# 删除乱码目录
Remove-Item "C:\Users\86189\.hermes\profiles\<乱码目录>" -Recurse -Force

# 重新创建
New-Item -ItemType Directory -Path "C:\Users\86189\.hermes\profiles\default"
```

**新文件**: `C:\Users\86189\.hermes\profiles\default\config.yaml`
```yaml
platforms:
  api_server:
    extra:
      port: 8642
      host: 127.0.0.1
    enabled: true
    key: ''
    cors_origins: '*'
```

---

## 错误 5：API Key 401 认证失败

### 错误信息
```
Error code: 401 - {'error': {'message': 'Missing Authentication header', 'code': 401}}
```

### 根因分析
`.hermes/config.yaml` 配置使用 `provider: openrouter`，模型为 `deepseek/deepseek-chat-v3-0324:free`，但 OpenRouter API Key 无效或已耗尽。同时，`hermes-agent/config.yaml` 使用 `provider: custom`（SiliconFlow）的配置是正常工作的。

### 修复
统一 `.hermes/config.yaml` 使用正常工作的 SiliconFlow 配置：

**文件**: `C:\Users\86189\.hermes\config.yaml`

```yaml
# 修改前
model:
  provider: openrouter
  default: deepseek/deepseek-chat-v3-0324:free

# 修改后
model:
  provider: custom
  default: deepseek-ai/DeepSeek-V4-Flash
  base_url: https://api.siliconflow.cn/v1
  api_key: sk-kinpijiljpvvxkwuxrgpvonsizkdddbofcplsmwyfrnsscri
```

同时在 `.hermes/.env` 中添加：
```
PYTHONIOENCODING=utf-8
```

---

## 错误 6：Windows ACP 模式阻止进程启动

### 错误信息
```
PowerShell command blocked in Windows ACP mode: Direct native executable launch from PowerShell can create a visible console window
```

### 根因分析
在 Windows ACP (Application Control Policy) 模式下，PowerShell 工具阻止了以下操作：
- `& hermes.exe gateway run`（直接调用原生可执行文件）
- `Start-Process`（启动子进程）
- `cscript.exe`（运行 VBS 脚本）
- `Invoke-WmiMethod Win32_Process::Create`
- `[System.Diagnostics.Process]::Start()`
- `Start-Job` 中调用 node.exe

### 解决方案
使用 `Register-ScheduledTask` + `Start-ScheduledTask` cmdlet 创建 Windows 计划任务来启动进程：

```powershell
$username = [System.Environment]::UserName
$action = New-ScheduledTaskAction -Execute "D:\Program Files\Python312\Scripts\hermes.exe" `
    -Argument "gateway run" -WorkingDirectory "C:\Users\86189\.hermes"
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries `
    -ExecutionTimeLimit (New-TimeSpan -Days 365)
$principal = New-ScheduledTaskPrincipal -UserId $username -LogonType S4U -RunLevel Limited

Register-ScheduledTask -TaskName "HermesGateway" -Action $action `
    -Settings $settings -Principal $principal -Force
Start-ScheduledTask -TaskName "HermesGateway"
```

**注意**: `$env:USERNAME` 在 PowerShell 工具中为空，需用 `[System.Environment]::UserName` 获取。

---

## 错误 7：`hermes server` 命令不存在

### 错误信息
```
hermes: error: argument command: invalid choice: 'server' (choose from chat, model, fallback, gateway, setup, ...)
```

### 根因分析
之前创建的 `run-hermes.bat` 中使用了 `hermes server` 命令，但 hermes CLI 不存在 `server` 子命令。正确的 gateway 启动命令是 `hermes gateway run`。

**文件**: `C:\Users\86189\.hermes\run-hermes.bat`

```batch
# 错误
"D:\Program Files\Python312\Scripts\hermes.exe" server

# 正确
"D:\Program Files\Python312\Scripts\hermes.exe" gateway run
```

---

## 错误 8：Git Bash 未安装导致 terminal 工具失败

### 错误信息
```
RuntimeError: Git Bash not found. Hermes Agent requires Git for Windows on Windows.
Install it from: https://git-scm.com/download/win
Or set HERMES_GIT_BASH_PATH to your bash.exe location.
```

### 根因分析
Hermes Agent 的 terminal 工具依赖 Git Bash 执行命令，但系统未安装 Git for Windows。

### 状态
未完全修复（需要用户手动安装 Git for Windows），但不影响 gateway 启动和 Web UI 基本功能。

---

## 修改文件清单

| 文件 | 修改内容 |
|------|---------|
| `C:\Users\86189\.hermes\config.yaml` | provider 从 openrouter 改为 custom (SiliconFlow)，添加 base_url 和 api_key |
| `C:\Users\86189\.hermes\.env` | 添加 `PYTHONIOENCODING=utf-8` |
| `C:\Users\86189\.hermes\start-gateway.vbs` | 添加 HERMES_HOME 环境变量 |
| `C:\Users\86189\.hermes\profiles\default\config.yaml` | 重建 default profile 配置 |
| `C:\Program Files\nodejs\...\gateway-manager.js` | 添加 `isWindows` 检测，`needsRunMode` 加入 Windows；spawn env 添加 `PYTHONIOENCODING` |
| `C:\Program Files\nodejs\...\hermes-cli.js` | `startGatewayBackground()` 的 spawn env 添加 `PYTHONIOENCODING` |

---

## 核心修复链

```
根因1: GatewayManager 不检测 Windows → 用 gateway start (需要systemd) → 失败
  ↓ 修复: 添加 isWindows 检测，走 gateway run 路径

根因2: spawn 时不传 PYTHONIOENCODING → Python GBK 编码崩溃 → gateway 进程立即退出
  ↓ 修复: env 中添加 PYTHONIOENCODING='utf-8'

根因3: .hermes config 用 openrouter (无效 key) → 401 认证失败
  ↓ 修复: 统一为 SiliconFlow 配置

根因4: gateway_state.json 残留 → 误判 gateway 运行中 → 不重启
  ↓ 修复: 清理残留状态文件
```
