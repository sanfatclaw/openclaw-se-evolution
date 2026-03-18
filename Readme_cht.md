# 技能進化 (Self-Evolution)

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/kimpasser/技能進化)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-skill-orange.svg)]()

> 🧬 **持續進化，邊做邊學，記錄一切**
>
> Self-Evolution methodology for OpenClaw agents — 讓你的 Agent 不斷自我優化的標準方法論

**中文名稱**: 技能進化  
**英文名稱**: OpenClaw Self-Evolution  
**版本**: 1.0.0

## 項目簡介

OpenClaw Self-Evolution 是一套專為 OpenClaw Agent 設計的自我進化方法論。在快速迭代的世界中，系統如果不持續優化，就會逐漸落後。這個 skill 提供了一個結構化的框架，幫助你的 Agent 持續改進技能、文檔、配置和安全性。

### 動機

在管理 OpenClaw 系統的過程中，我們經常遇到以下問題：

| 問題 | 後果 |
|------|------|
| 重複處理相似問題 | 浪費時間，效率低下 |
| 配置模糊導致錯誤 | 系統不穩定，除錯困難 |
| 手動操作耗時 | 人力浪費在重複勞動上 |
| 系統瓶頸難發現 | 性能問題積累，影響體驗 |
| 安全漏洞風險 | 潛在的安全隱患 |

Self-Evolution 方法論就是要系統性地解決這些問題，讓 Agent 成為一個能夠自我完善的智能體。

## 功能特點

### 🎯 結構化迭代流程
- **4 步驟標準流程**: 診斷 → 分析 → 改進 → 記錄
- 每個步驟都有明確的目標和輸出
- 確保每次迭代都有實質性的改進

### 📊 5 大優化方向
1. **文檔優化** - 確保知識傳承和易用性
2. **Skills 優化** - 標準化重複工作流程
3. **腳本優化** - 自動化手動操作
4. **配置優化** - 提升系統性能和穩定性
5. **安全優化** - 降低安全風險

### 📝 完整模板系統
- 診斷模板 - 系統化收集現狀
- 改進日誌模板 - 記錄改進過程
- 總結模板 - 階段性回顧
- 檢查清單 - 確保質量不遺漏

### 🔧 實用工具整合
- 與 10+ 個現有 skills 無縫整合
- 提供具體的執行指南和命令
- 包含常見問題的解決方案

## 安裝方法

### 方法一：直接克隆（推薦）

```bash
# 進入 OpenClaw skills 目錄
cd ~/.openclaw/skills

# 克隆倉庫
git clone https://github.com/kimpasser/openclaw-se-evolution.git

# 重命名為標準格式
mv openclaw-se-evolution self-evolution-process
```

### 方法二：手動安裝

1. 下載最新版本的壓縮包
2. 解壓到 `~/.openclaw/skills/self-evolution-process/`
3. 確認目錄結構完整

### 驗證安裝

```bash
# 檢查 skill 是否被識別
openclaw skills list | grep self-evolution

# 或者查看 Agent 是否識別
# 在對話中輸入: "開始一次 SE 迭代"
```

## 快速開始

### 1. 準備環境

確保你的 OpenClaw Agent 已經配置好以下基礎 skills：
- `system-monitor` - 系統監控
- `config-manager` - 配置管理
- `log-analyzer` - 日誌分析（可選但推薦）

### 2. 開始第一次迭代

```bash
# 創建迭代記錄目錄
mkdir -p memory/se-evolution

# 複製診斷模板開始
cp ~/.openclaw/skills/self-evolution-process/templates/diagnosis-template.md \
   memory/se-evolution/diagnosis-$(date +%Y%m%d).md
```

### 3. 執行標準流程

**Step 1: 診斷 (20% 時間)**
- 執行系統健康檢查
- 審查錯誤日誌
- 評估現有 skills 覆蓋率

**Step 2: 分析 (20% 時間)**
- 分類問題優先級
- 找出重複模式
- 制定改進計劃

**Step 3: 改進 (50% 時間)**
- 執行具體優化措施
- 創建/更新 skills
- 完善文檔

**Step 4: 記錄 (10% 時間)**
- 記錄改進日誌
- 更新相關文檔
- 總結經驗

### 4. 常用命令

```markdown
# 開始 SE 迭代
"開始一次 SE 迭代" / "啟動自我進化流程"

# 規劃 N 次迭代
"規劃 5 次 SE 迭代" / "計劃 2 週的進化週期"

# 檢查進度
"查看 SE 進化進度" / "總結最近的改進"
```

## 使用示例

### 示例 1: 單次迭代（2-4 小時）

**場景**: 發現系統最近有些卡頓，想進行一次針對性優化

```markdown
用戶: 開始一次 SE 迭代，專注於性能優化

Agent: 
1. 【診斷】執行 system-monitor 檢查資源使用
   - 發現 Gateway 記憶體占用過高 (85%)
   - 發現有 3 個重複的錯誤日誌模式

2. 【分析】問題分類
   - 緊急: Gateway 記憶體問題
   - 重要: 錯誤處理自動化

3. 【改進】
   - 優化 Gateway 配置，降低記憶體限制
   - 創建 error-handler skill 處理常見錯誤

4. 【記錄】
   - 保存改進日誌到 memory/se-improvement-20260318.md
   - 更新 MEMORY.md 記錄經驗
```

### 示例 2: 多週期規劃（1 個月）

**場景**: 新項目啟動，想系統性地建立完善的 Agent 配置

```markdown
用戶: 規劃 12 次 SE 迭代，為新項目建立完整的技能庫

Agent:
Week 1: 核心基礎設施
- 迭代 1: 系統監控和告警
- 迭代 2: 備份和恢復機制
- 迭代 3: 配置管理標準化

Week 2: 開發效率
- 迭代 4: 代碼審查流程
- 迭代 5: 文檔模板建立
- 迭代 6: 自動化腳本

[繼續規劃...]
```

更多示例見 [examples/](examples/) 目錄。

## 與其他 Skills 的整合

Self-Evolution skill 是一個方法論框架，它會調用其他專業 skills 來執行具體任務：

| SE 階段 | 使用的 Skills | 用途 |
|---------|---------------|------|
| 診斷 | system-monitor, log-analyzer, security-audit | 收集系統狀態 |
| 分析 | config-manager, error-handler | 分析問題根因 |
| 改進 | skill-creator, doc-helper, code-review | 實施改進措施 |
| 記錄 | doc-helper, backup-manager | 記錄和備份 |

### 協同工作示例

```
用戶: 開始 SE 迭代
    ↓
Agent 調用 self-evolution-process (本 skill)
    ↓
識別需要優化 Gateway 性能
    ↓
調用 gateway-monitor 收集數據
    ↓
調用 config-manager 優化配置
    ↓
使用 doc-helper 更新文檔
    ↓
記錄到 improvement-log
```

## 項目結構

```
openclaw-se-evolution/
├── README.md              # 本文件
├── skill.json             # Skill 配置
├── SKILL.md               # 完整文檔
├── CHANGELOG.md           # 版本記錄
├── LICENSE                # MIT 許可證
├── templates/             # 模板文件
│   ├── diagnosis-template.md
│   ├── improvement-log-template.md
│   └── summary-template.md
├── checklists/            # 檢查清單
│   ├── pre-evolution-checklist.md
│   └── post-evolution-checklist.md
└── examples/              # 使用示例
    ├── example-iteration-1.md
    └── example-summary.md
```

## 貢獻指南

歡迎貢獻！無論是 Bug 修復、新功能還是文檔改進，我們都感激不盡。

### 如何貢獻

1. **Fork 本倉庫**
2. **創建特性分支**: `git checkout -b feature/amazing-feature`
3. **提交更改**: `git commit -m 'Add amazing feature'`
4. **推送分支**: `git push origin feature/amazing-feature`
5. **創建 Pull Request**

### 貢獻規範

- **文檔**: 保持與現有風格一致
- **模板**: 確保實用性和完整性
- **示例**: 真實場景，步驟清晰
- **代碼**: 遵循 OpenClaw skill 規範

### 報告問題

如果你發現問題或有改進建議，請：

1. 檢查是否已有相關 issue
2. 創建新 issue，包含：
   - 問題描述
   - 重現步驟
   - 預期結果
   - 實際結果

## 版本歷史

詳見 [CHANGELOG.md](CHANGELOG.md)

## 許可證

本項目採用 MIT 許可證 - 詳見 [LICENSE](LICENSE) 文件

## 致謝

- 感謝 OpenClaw 團隊提供的優秀平台
- 感謝所有貢獻者和使用者的反饋
- 特別感謝 Kim Passer 和 Lemon 的持續改進

---

<p align="center">
  🍋 <em>持續進化，永不止步</em> 🍋
</p>