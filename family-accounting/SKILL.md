---
name: family-accounting
description: 林總管家庭會計系統：接收自然語言記帳指令，自動分類並寫入帳本，支援月報表、投資損益查詢、預算管理
version: 1.0.0
metadata:
  hermes:
    tags: [accounting, finance, ledger, gmail, investment, budget, family]
    related_skills: []
---

# family-accounting：林總管家庭會計系統

## Overview

讓林總管透過 Telegram 自然語言完成日常記帳、查帳和財務報告。

**資料庫**：`C:\Users\User\Desktop\林總管的辦公室\記帳\ledger.db`（310 筆歷史資料）
**工具位置**：`/mnt/c/Users/User/Desktop/cloud code/src/main/python/`

## Prerequisites

- Python 3.11+（系統 Python 或 Hermes venv）
- `ledger.db` 存在於指定路徑
- WSL 環境，可透過 `/mnt/c/` 存取 Windows 檔案

## 支援的指令類型

### 記帳類

| 使用者說... | 林總管理解為... |
|------------|----------------|
| 幫我記帳：今天午餐 280 元 | expense / 餐飲 / 280 / 今天日期 |
| 記帳：7-11 咖啡 45 元，現金 | expense / 餐飲 / 45 / 現金 |
| 薪資入帳 85000 元 | income / 薪資 / 85000 |
| 買了 ETF 0050，花了 15000 | investment / 投資 / 15000 |
| 上週四 醫院掛號 300，健保卡 | expense / 醫療 / 300 / 指定日期 |

### 查詢類

| 使用者說... | 對應操作 |
|------------|----------|
| 給我本月支出報告 | `get_monthly_summary(本月)` + `get_category_breakdown()` |
| 上個月餐飲花了多少 | `query(month=上月, category="餐飲")` |
| 今年的投資損益是多少 | `query(direction="investment", 本年各月)` |
| 最近 10 筆消費 | `query(limit=10)` |
| 幫我搜尋 7-11 的記錄 | `query(keyword="7-11")` |

### 管理類

| 使用者說... | 對應操作 |
|------------|----------|
| 幫我匯出本月帳單 CSV | `export_csv(本月)` |
| 以後看到「好市多」歸類為購物 | `add_rule("好市多", "購物")` |
| 幫我產生本月圖表 | `run_cli("chart", "--month", 本月)` |
| 分析我的消費習慣 | `run_cli("analyze", "--month", 本月)` |

## Workflow

### Phase 1：解析使用者指令

從使用者的自然語言中提取：

```
1. 指令類型：記帳 / 查詢 / 管理
2. 日期：「今天」→ today, 「上週四」→ 計算, 「昨天」→ yesterday
3. 金額：數字（含中文「元」）
4. 描述：商家名或消費說明
5. 帳戶（選填）：信用卡名稱或現金
```

**日期解析規則**：
- 「今天」→ `date.today().isoformat()`
- 「昨天」→ `(date.today() - timedelta(1)).isoformat()`
- 「上週X」→ 計算最近一個該星期
- 無日期 → 預設今天

### Phase 2：自動分類（記帳指令）

```python
# 在 /mnt/c/Users/User/Desktop/cloud code/src/main/python/core/ 執行
python3 -c "
import sys
sys.path.insert(0, '/mnt/c/Users/User/Desktop/cloud code/src/main/python')
from core.auto_categorizer import categorize
cat, direction = categorize('午餐 麥當勞 280')
print(cat, direction)
"
```

若分類不確定（描述模糊），回覆使用者：
> 「這筆 280 元要歸類為哪個類別？①餐飲 ②購物 ③其他」

### Phase 3：執行記帳 / 查詢

**記帳**：

```python
python3 << 'EOF'
import sys
sys.path.insert(0, '/mnt/c/Users/User/Desktop/cloud code/src/main/python')
from models.transaction import Transaction, Direction, Category, Source
from services.ledger_db import add_transaction

tx = Transaction(
    tx_date="2026-04-28",
    amount=280.0,
    direction=Direction.EXPENSE,
    main_category=Category.FOOD,
    merchant="午餐",
    account="國泰世華信用卡",
    source=Source.MANUAL,
    note="",
)
row_id = add_transaction(tx)
print(f"記帳成功，ID: {row_id}" if row_id else "重複資料，已略過")
EOF
```

**查詢月份摘要**：

```python
python3 << 'EOF'
import sys
sys.path.insert(0, '/mnt/c/Users/User/Desktop/cloud code/src/main/python')
from services.ledger_db import get_monthly_summary, get_category_breakdown
summary = get_monthly_summary("2026-04")
breakdown = get_category_breakdown("2026-04")
print(summary)
print(breakdown)
EOF
```

**呼叫 ledger_cli.py 產生圖表**：

```python
python3 << 'EOF'
import sys
sys.path.insert(0, '/mnt/c/Users/User/Desktop/cloud code/src/main/python')
from services.ledger_db import run_cli
result = run_cli("summary", "--month", "2026-04")
print(result)
EOF
```

### Phase 4：回覆格式

**記帳成功回覆範例**：
```
✅ 已記帳
  日期：2026-04-28
  類別：餐飲（支出）
  金額：NT$ 280
  帳戶：國泰世華信用卡
  帳本總筆數：311 筆
```

**月報表回覆範例**：
```
📊 2026年4月 收支報告
  收入：NT$ 85,000（薪資）
  支出：NT$ 23,456
    └ 購物：NT$ 8,200
    └ 餐飲：NT$ 4,100
    └ 交通：NT$ 2,300
    └ 其他：NT$ 8,856
  投資：NT$ 15,000（ETF 買進）
  結餘：NT$ 61,544
```

**投資查詢回覆範例**：
```
📈 投資記錄（本年）
  買進：NT$ 45,000
  賣出：NT$ 0
  股利/配息：NT$ 3,200
  淨損益：-NT$ 41,800（未實現）
```

## 注意事項

- **高風險操作需確認**：刪除交易、修改金額 >1000 元，需使用者二次確認
- **重複防護**：同一天、同金額、同描述的資料會自動去重（unique_hash）
- **信用卡彙整通知**：整批總額直接寫入，merchant 保留原始通知標題
- **單筆信用卡通知**（CUBE App 消費通知）：解析金額和商家寫入個別交易
- **DB 備份**：重大操作前先呼叫 `run_cli("init")` 確保備份存在
