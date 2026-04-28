---
name: hermes-auto-fix
description: 診斷並修復 Hermes Gateway 問題，包含 Windows terminal backend 切換為 PowerShell、Gateway 重啟、舊 session 清理
version: 1.0.0
metadata:
  hermes:
    tags: [diagnostic, fix, gateway, powershell, terminal, windows, gmail, finance]
    related_skills: []
---

# hermes-auto-fix：Hermes Gateway 診斷與修復

## Overview

此 Skill 解決林總管 Hermes Agent 在 Windows 上的 terminal backend 問題。

**根本原因**：`tools/environments/local.py` 的 `LocalEnvironment` 未 override `_should_use_powershell()`，導致所有指令走 `_run_bash()` → Git Bash，Gmail 財務信件整理、股票分析、記帳自動化等工作流程全部失敗。

**修復方式**：在 `LocalEnvironment` 插入 `_should_use_powershell()` 靜態方法 override，Windows 環境預設回傳 `True`，讓所有指令改走 `_run_powershell()`。

## Prerequisites

- 從 WSL 執行（Linux 環境，可透過 `/mnt/c/` 存取 Windows 檔案）
- `powershell.exe` 可從 WSL 呼叫（Windows 互通功能啟用）
- Python 3.11+（Hermes venv 或系統 Python 均可）
- `hermes_diagnostic.py` 和 `hermes_auto_fix.py` 在 `src/main/python/services/` 下

## Inputs

使用者可指定執行模式：

| 模式 | 指令 | 說明 |
|------|------|------|
| 僅診斷 | `python hermes_diagnostic.py` | 輸出診斷報告，不修改任何檔案 |
| 完整修復 | `python hermes_auto_fix.py` | 診斷 + 修復 + 驗證 |

## Workflow

### Phase 1：診斷

執行 `hermes_diagnostic.py`，檢查四個項目：

1. **terminal backend（local.py）**
   - 確認 `_find_bash()` 是否存在（Windows 上會找 Git Bash）
   - 確認 `LocalEnvironment` 是否缺少 `_should_use_powershell()` override
   - 狀態：`BROKEN`（需修復）或 `OK`（已修正）

2. **Gateway 程序狀態**
   - 讀取 `~/.hermes/gateway_state.json`（含兩個備用位置）
   - 透過 PowerShell 驗證 PID 是否真正存活
   - 狀態：`RUNNING`（正常）或 `DEAD`（需重啟）

3. **Watchdog 狀態**
   - 用 PowerShell 掃描 `Start-MrLinGateway.ps1` 的程序
   - 狀態：`ALIVE`（正常）或 `DEAD`（Watchdog 未執行）

4. **PowerShell 路徑**
   - 確認 `powershell.exe` 可從 WSL 呼叫
   - 確認 v5 / v7 實體路徑存在
   - 狀態：`OK` 或 `ERROR`

### Phase 2：修復

執行 `hermes_auto_fix.py`，依序進行五個步驟：

**步驟 1 — 修正 terminal backend**
- 若 local.py 缺少 override → 備份原始檔，插入以下方法：
  ```python
  @staticmethod
  def _should_use_powershell(command: str) -> bool:
      if os.name != "nt":
          return False
      return True  # Windows 環境預設使用 PowerShell
  ```
- 備份命名：`local.py.bak_YYYYMMDD_HHMMSS`
- 若 override 已存在 → 跳過，不重複修改

**步驟 2 — 停止 Gateway**
- 透過 PowerShell `Stop-Process` 停止目前的 Gateway PID
- 清除三個位置的 `gateway_state.json` 和 `gateway.pid`

**步驟 3 — 清理舊 session**
- 清理 `~/.hermes/sessions/` 和 `AppData/Local/hermes/sessions/`
- 刪除 7 天前的 `*.jsonl` 和 `request_dump_*.json`

**步驟 4 — 重啟 Gateway**
- 呼叫 `scripts/ensure_gateway_running.ps1` 啟動 Gateway

**步驟 5 — 驗證**
- 每 3 秒輪詢 `gateway_state.json`，最多等待 30 秒
- 確認 PID 存活且 `gateway_state: running`

### Phase 3：確認修復成功

- 診斷報告所有項目顯示 ✅
- Gateway PID 可在 PowerShell 中確認存活
- 林總管可正常執行 Gmail 財務信件整理與股票分析任務

## 呼叫方式

```bash
# 切換到專案的 services 目錄
cd /mnt/c/Users/User/Desktop/cloud\ code/src/main/python/services

# 僅診斷（不修改任何檔案）
python hermes_diagnostic.py

# 完整修復（診斷 → 修復 → 驗證）
python hermes_auto_fix.py
```

## 修復後確認

修復完成後，可用以下方式確認 terminal backend 已正確：

```bash
# 確認 local.py 已有 override
grep "_should_use_powershell" \
  "/mnt/c/Users/User/AppData/Local/hermes/hermes-agent/tools/environments/local.py"

# 確認 Gateway 狀態
cat "/mnt/c/Users/User/.hermes/gateway_state.json"
```

## 注意事項

- **local.py 修改不可逆**（但有備份）：若修復後出現問題，可從 `local.py.bak_*` 還原
- **Gateway 重啟需要時間**：修復後建議等待 10 秒再發送任務
- **Watchdog 未涵蓋在自動修復範圍**：若 Watchdog 也未執行，需手動執行 `Start-MrLinGateway.ps1`
