# 开发环境搭建记录（Windows）

本文件记录在本机（Windows + PowerShell 5）从零搭建 Octop 开发环境的完整流程、实际踩到的坑与解决办法。

环境信息：

- OS：Windows（PowerShell 5）
- 仓库目录：`C:\work\Octop`
- Python：3.12.10（`C:\Python\Python312\python.exe`，由 uv 自动选中）
- uv：0.14.0，安装位置 `C:\Users\Administrator\.local\bin\uv.exe`
- Node：v26.15.1（`C:\Program Files\nodejs\node.exe`）
- pnpm：12.15.0（`C:\Users\Administrator\AppData\Roaming\npm\pnpm.cmd`）

---

## 1. 安装 uv

按 README 要求使用 uv 管理后端虚拟环境。

```powershell
irm https://astral.sh/uv/install.ps1 | iex
```

安装脚本会把 `uv.exe` 放到 `%USERPROFILE%\.local\bin`。

### 常见问题：装完仍报 "uv 无法识别"

**原因**：`%USERPROFILE%\.local\bin` 没有进入当前终端的 PATH；已开的终端不会自动刷新环境变量。

**解决**：把该目录永久加入用户级 PATH，然后重开终端。

```powershell
[Environment]::SetEnvironmentVariable(
  "Path",
  [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:USERPROFILE\.local\bin",
  "User"
)
```

重开终端后验证：

```powershell
uv --version
```

> 注意：后台/新进程的子 shell 可能拿不到当前会话临时改的 PATH。脚本里调用 uv 时建议使用全路径：
> `& "$env:USERPROFILE\.local\bin\uv.exe" sync ...`

---

## 2. 创建后端虚拟环境并安装依赖

在仓库根目录执行：

```powershell
cd C:\work\Octop
uv sync --extra local-embedding
```

该命令会：

- 在仓库根目录创建 `.venv\`（隐藏目录）
- 自动使用/下载 Python 3.12
- 按 `uv.lock` 安装全部运行时依赖
- 安装 `[dependency-groups].dev`（pytest / ruff / mypy 等）
- 额外安装 `local-embedding`（fastembed、huggingface_hub）

验证：

```powershell
uv run python -c "import octop; print(octop.__version__)"
# 预期：1.0.4b1
```

日常命令统一用 `uv run`，**不需要手动激活 venv**：

```powershell
uv run pytest tests/unit -x -q
uv run ruff check src
uv run mypy src/octop
```

---

## 3. 安装 pnpm

项目 `package.json` 固定 `packageManager: pnpm@12.15.0`。

Node 26 默认不再附带 `corepack`，因此直接用 npm 全局安装：

```powershell
& "C:\Program Files\nodejs\npm.cmd" install -g pnpm@12.15.0
pnpm --version   # 预期：12.15.0
```

安装时可能出现 `npm warn install-scripts ...` 警告，不影响使用；若担心，可执行：

```powershell
npm.cmd install -g --allow-scripts=pnpm pnpm@12.15.0
```

---

## 4. 构建前端（必须）

`src/octop/dashboard/` 是前端构建产物目录，仓库里默认**不存在**。不构建直接启动后端，访问 `http://127.0.0.1:8088/` 会返回：

```json
{"detail":"Not Found"}
```

此时 `/api/health` 是正常的（返回 `{"ok":true,...}`），只是根路径没有静态 SPA 可挂载。

在仓库根目录执行：

```powershell
pnpm install --frozen-lockfile
pnpm --filter octop-dashboard build
```

等价于 `make build-frontend`（Windows 若没装 make 可直接跑上面的命令）。

> 构建时建议留足内存：`$env:NODE_OPTIONS="--max-old-space-size=4096"`
> 产物输出到 `src/octop/dashboard/`（含 `index.html`、`assets/`、`sw.js` 等）。

**注意**：不要直接编辑 `src/octop/dashboard/`，它是构建产物；前端源码在 `packages/dashboard/` 和 `packages/ui/`，改完重新构建。

### 常见问题：构建末尾报沙箱权限错误

日志已出现 `✓ built in ...`、退出码 0，但最后仍报：

```
Command was restricted by sandbox. Restricted files: C:\Users\Administrator\AppData\Local\pnpm-dir-locks
```

这是 pnpm 收尾清理锁文件时被沙箱拦截，**构建产物已正常生成，不影响使用**。如需消除，可在权限设置中放行该目录，或忽略该提示。

---

## 5. 初始化应用

首次启动前需要初始化（只需一次）：

```powershell
uv run octop init
```

向导会创建 `~/.octop/` 下的：

- `octop.db`（SQLite 控制面数据库，默认）
- `config.json`
- `secrets/`（JWT 密钥）

密码策略：**至少 8 位，且同时包含字母和数字**。

---

## 6. 启动开发服务

```powershell
uv run octop run
```

默认监听 `http://127.0.0.1:8088`。浏览器打开：

```
http://127.0.0.1:8088
```

`octop run` 是前台进程，关闭终端服务即停止；调试期间建议另开终端跑测试。

常用参数：

```powershell
uv run octop run --port 8089
```

---

## 7. 前端热更新开发（可选）

只在需要改 React 代码时使用，另开一个终端：

```powershell
pnpm --filter octop-dashboard dev
```

或者在装有 make 的环境中：

```powershell
make dev-frontend
```

Vite 开发服务器默认跑在 `:5173`，请求代理到后端 8088。

---

## 8. 环境检查清单

| 检查项 | 命令 | 预期 |
|---|---|---|
| uv 可用 | `uv --version` | `uv 0.14.0 ...` |
| venv 存在 | `Test-Path .venv\Scripts\python.exe` | `True` |
| Python 版本 | `& .venv\Scripts\python.exe --version` | `Python 3.12.10` |
| octop 可导入 | `uv run python -c "import octop; print(octop.__version__)"` | `1.0.4b1` |
| pnpm 可用 | `pnpm --version` | `12.15.0` |
| 前端产物 | `Test-Path src\octop\dashboard\index.html` | `True` |
| 服务健康 | `Invoke-WebRequest http://127.0.0.1:8088/api/health` | `200 {"ok":true,"db":true}` |
| 首页可访问 | `Invoke-WebRequest http://127.0.0.1:8088/` | `200`，`<title>Octop</title>` |

---

## 9. 目录与产物说明

```
C:\work\Octop\
├── .venv\                      # uv 管理的后端虚拟环境（隐藏目录）
├── node_modules\               # pnpm 根依赖
├── packages\dashboard\         # 前端源码（React 19 + Vite）
├── packages\ui\                # 共享 UI 组件
└── src\octop\
    ├── infra\                  # 业务核心
    ├── api\                    # FastAPI 路由层
    ├── cli\                    # Click CLI
    └── dashboard\              # 前端构建产物（勿手改）
```

启动后运行时数据位于 `~/.octop/`（即 `C:\Users\Administrator\.octop\`）：

```
~/.octop/
├── config.json
├── octop.db
├── secrets/
├── agents\<agent_id>/
├── themes\
└── logs\
```

---

## 10. 故障速查

| 现象 | 原因 | 解决 |
|---|---|---|
| `uv 无法识别` | PATH 未生效或终端未重开 | 按第 1 节写入用户 PATH，重开终端；脚本里用全路径调用 |
| `pnpm 无法识别` | 未全局安装 pnpm | `npm.cmd install -g pnpm@12.15.0` |
| 首页返回 `{"detail":"Not Found"}` | 前端产物缺失 | 执行第 4 节构建前端 |
| 端口 8088 被占用 | 已有 octop 进程在跑 | `uv run octop run --port 8089` |
| 首次启动卡在向导 | 未初始化 | 先 `uv run octop init` |
| 提交时报 `user.name/email 未配置` | Git 身份缺失 | `git config --global user.name` / `user.email` |
| 构建末尾沙箱锁文件报错 | 沙箱不放行 `pnpm-dir-locks` | 忽略（产物已生成）或放行目录 |
