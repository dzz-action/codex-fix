# Codex 启动「正在重新连接 5/5」修复记录

> 修复日期：2026-08-18
> 适用环境：Windows 10/11，OpenAI Codex 桌面版（微软商店版，版本 26.803），校园网 + Clash Verge 代理（127.0.0.1:7897）
> 状态：已修复并验证通过

---

## 一、问题现象

- 每次启动 Codex 桌面版，界面显示「正在重新连接 5/5」。
- 等待约 90 秒（5 次重试 × 每次约 15 秒超时）之后才能接通，之后使用正常。
- 现象稳定复现：**每次启动都会出现**，第 5 次重连后一定能连上。

## 二、根本原因

1. **Codex 桌面版通过 WebSocket 直连 OpenAI 后端**：`wss://chatgpt.com/backend-api/codex/responses`。
2. **直连链路被网络干扰**（校园网/教育网环境下对 chatgpt.com 的连接被干扰），表现为：
   - 连接超时：日志报 `sampling_error=request timed out`
   - 或 TLS 握手被掐断：日志报 `tls handshake eof`
3. 每次采样请求 15 秒超时后触发重试，重试上限 5 次（指数退避 189ms → 3s），第 6 次尝试偶尔穿透才成功 —— 这就是「重新连接 5/5 后才接通」。
4. **关键机制**：Codex 的 Rust 网络栈（reqwest + WebSocket 客户端）**不读取 Windows 系统代理设置**（不认 WinINET 系统代理），只认环境变量；且 **WebSocket 通道只认 `WSS_PROXY` / `WS_PROXY` 环境变量**，普通 HTTP 的 `HTTP_PROXY` / `HTTPS_PROXY` 对它无效。
   - 本机系统代理虽已指向 Clash（127.0.0.1:7897），但 Codex 不走它，仍然直连。
   - 因此最初只设置 `HTTP_PROXY` / `HTTPS_PROXY` 无法修复 WebSocket 连接，补上 `WSS_PROXY` / `WS_PROXY` 后生效。

## 三、诊断方法（如何确认是这个原因）

### 1. 查看 Codex 日志

日志存放在 SQLite 数据库中：`C:\Users\<用户名>\.codex\logs_2.sqlite`（需用 sqlite3 或 python 读取，如 `C:\Users\<用户名>\.venv\Scripts\python.exe`）。

关键日志特征（问题期间）：

```
stream disconnected - retrying sampling request (1/5 in 189ms)... sampling_error=request timed out
stream disconnected - retrying sampling request (5/5 in 3.075s)... sampling_error=request timed out
failed to connect to websocket: IO error: tls handshake eof, url: wss://chatgpt.com/backend-api/codex/responses
list_models{refresh_strategy=online}: failed to refresh available models: timeout waiting for child process to exit
```

### 2. 用 curl 对比测试（直连 vs 代理）

```
# 直连（无代理）：超时
curl -sS -o /dev/null -w "%{http_code} %{time_total}s" --connect-timeout 8 https://chatgpt.com/backend-api/codex/models
# 结果：curl: (28) Connection timed out

# 走代理：正常返回（401 = 网络通了，只是没有登录凭证）
HTTPS_PROXY=http://127.0.0.1:7897 curl --ssl-no-revoke -sS -o /dev/null -w "%{http_code} %{time_total}s" https://chatgpt.com/backend-api/codex/models
# 结果：HTTP:401 耗时约5s
```

> 注：Windows 自带 curl（schannel）默认做证书吊销检查，可能报 `CRYPT_E_REVOCATION_OFFLINE`，加 `--ssl-no-revoke` 即可。Codex 自身用 rustls，无此问题。

### 3. 检查代理环境与 Clash 状态

```
reg query "HKCU\Environment" | findstr /i proxy      # 查看代理环境变量
netstat -ano | findstr 7897                          # 查看 Clash 是否在监听（应有 LISTENING）
tasklist | findstr /i "clash verge mihomo"           # 查看 Clash 进程
```

## 四、修复方法（本次已执行）

### 步骤 1：设置用户级代理环境变量（指向 Clash，本机端口 7897）

在命令行执行：

```
setx HTTP_PROXY  "http://127.0.0.1:7897"
setx HTTPS_PROXY "http://127.0.0.1:7897"
setx WSS_PROXY   "http://127.0.0.1:7897"
setx WS_PROXY    "http://127.0.0.1:7897"
setx ALL_PROXY   "http://127.0.0.1:7897"
```

> **WSS_PROXY / WS_PROXY 是关键**，缺了它们 WebSocket 通道仍然直连。

### 步骤 2：完全退出并重启 Codex

环境变量只对**新启动的进程**生效。必须完全退出 Codex（托盘图标退出，或任务管理器结束 `ChatGPT.exe`、`codex.exe`、`codex-code-mode-host.exe` 进程）后重新打开。

## 五、验证结果

- 重启后日志中**不再出现** `responses_retry`（重试记录归零）。
- 发送消息一次连接成功，流式响应正常（日志出现 `stream_events_utils` 处理记录，无超时/断开）。
- **已知残余小问题**：模型列表刷新仍可能偶发报 `timeout waiting for child process to exit` —— 这是 Codex 内部给子进程设了 5 秒预算，而代理往返约 5.5 秒所致，**不影响正常使用**，可忽略。

## 六、日常维护注意事项

1. **必须保持 Clash 运行**（7897 端口监听），否则 Codex 无法联网（所有代理变量都指向它）。
2. 如果修改了 Clash 的代理端口，需同步修改以上环境变量的值。
3. 换电脑、重装系统、或环境变量被清理后，需要重新执行第四节的 setx 命令。
4. 重装/升级 Codex 不影响这些环境变量。

## 七、还原方法（以后不用代理时）

删除这 5 个环境变量：

```
reg delete HKCU\Environment /v HTTP_PROXY  /f
reg delete HKCU\Environment /v HTTPS_PROXY /f
reg delete HKCU\Environment /v WSS_PROXY   /f
reg delete HKCU\Environment /v WS_PROXY    /f
reg delete HKCU\Environment /v ALL_PROXY   /f
```

然后重启 Codex。

## 八、问题复发时的排查清单

按顺序检查：

1. **Clash 是否在运行**：`netstat -ano | findstr 7897` 应有 `LISTENING`；`tasklist | findstr /i mihomo`。
2. **代理环境变量是否还在**：`reg query "HKCU\Environment" | findstr /i proxy`，应能看到 5 个变量指向 `http://127.0.0.1:7897`。
3. **Codex 日志最新错误类型**（读取 `C:\Users\<用户名>\.codex\logs_2.sqlite`）：
   - 若又是 `request timed out` / `tls handshake eof` → 网络层没走代理，回到第 1、2 步。
   - 若出现其他错误（如认证、429）→ 是服务端或账号问题，与代理无关。
4. **curl 走代理实测**：见第三节第 2 条，确认 `chatgpt.com` 经 Clash 可达。
5. 若以上都正常仍重连 → 可能是 Clash 节点不稳，换节点或开 Clash 的 TUN 模式（需要先安装服务模式，需管理员权限）。

---

## 附：本次修复的关键日志证据

修复前（2026-08-18 19:54–19:55，每次启动的典型模式）：

```
19:54:28 WARN  responses_retry  retrying sampling request (1/5 in 189ms)... sampling_error=request timed out
19:54:43 WARN  responses_retry  retrying sampling request (2/5 in 436ms)... sampling_error=request timed out
19:54:59 WARN  responses_retry  retrying sampling request (3/5 in 873ms)... sampling_error=request timed out
19:55:15 WARN  responses_retry  retrying sampling request (4/5 in 1.735s)... sampling_error=request timed out
19:55:31 WARN  responses_retry  retrying sampling request (5/5 in 3.075s)... sampling_error=request timed out
```

修复后（2026-08-18 20:16 之后）：`responses_retry` 记录数为 **0**，消息流式响应正常。
