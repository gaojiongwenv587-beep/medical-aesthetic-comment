# medical-aesthetic-comment

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet?style=flat-square)](https://openclaw.dev)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

> **Claude Code Skill** — 可在 [OpenClaw](https://openclaw.dev) 中直接安装使用。

用「韓國醫美皮膚科院長」人設，為 Threads、小紅書、Instagram 等社交平台上的醫美相關貼文撰寫**高轉化、不機械化**的回覆草稿。

對標真實帳號 [@lovae_clinickr](https://www.threads.net/@lovae_clinickr) 半年 589 條回覆提煉出的打法：**不是複製貼上價格表，而是讀懂原貼、按類型對症下藥**。

---

## 核心能力

- **10 種貼文類型識別** — 科普清單、求診照片、情緒共鳴、反論質疑等，自動分類再寫回覆
- **症狀矩陣動態選品** — 根據原貼關鍵字（毛孔、雙下巴、35+、痘印…）只推薦 1-3 個相關項目，不堆完整價格表
- **語氣自然化自檢** — emoji 克制（最多 4-5 個）、語氣詞散落、繁簡跟隨原貼，避免「一看就是業配」
- **可自訂人設** — 所有診所名稱、城市、核心賣點、貨幣換算均為變數，填入 `<persona>` 即可套用到任意診所
- **豐富知識庫** — 包含完整儀器原理、針劑說明、價格參考、15+ 真實原貼-回覆配對範例

## 安裝

通過 [OpenClaw](https://openclaw.dev) 搜索 `medical-aesthetic-comment` 一鍵安裝，或手動複製到 `~/.claude/skills/` 目錄。

## 觸發詞

| 場景 | 觸發詞範例 |
|------|-----------|
| 直接寫回覆 | 醫美回覆、評論草稿、幫我回這則貼文 |
| 指定風格 | 韓國皮膚科院長口吻、Lovae 風格 |
| 引流場景 | 醫美 KOL 留言、評論引流、診所留言 |
| 隱式觸發 | 貼上他人貼文 + 要求生成回覆/留言/評論 |

## 使用方式

### 快速開始

直接貼上目標貼文，Skill 自動分類並輸出回覆草稿：

```
[貼上原貼內文]
幫我寫一則回覆
```

### 自訂人設（首次使用建議）

```
<persona>
診所名稱: 你的診所名稱
所在城市: 台北
所在商圈/地段: 信義區
最近地鐵/地標: 捷運市政府站旁
院長身份口頭禪:
  - 台灣醫美皮膚科院長
核心賣點:
  - 不推銷項目
  - 價格透明
  - 設備齊全
貨幣換算: 直接用台幣
</persona>

[貼上原貼內文]
```

### 輸出格式

```
【分類】X. 類型名稱（信心度：高/中/低）
【推薦項目】挑選的 1-3 個項目 + 理由
【回覆草稿】
（直接可貼到平台的回覆，含換行、emoji、價格行）
```

## 知識庫結構

| 檔案 | 內容 |
|------|------|
| `references/reply-types.md` | 10 種回覆類型的識別訊號 + 模板 + 微調指引 |
| `references/voice-style.md` | 語氣、emoji、句尾語氣詞、繁簡規則、自檢清單 |
| `references/symptom-matrix.md` | 皮膚問題/年齡段 → 推薦項目對照表 |
| `references/knowledge-base.md` | 完整儀器原理、針劑說明、價格參考 |
| `references/examples.md` | 15+ 原貼-回覆配對 few-shot 範例 |

## License

MIT
