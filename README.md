# Humanizer-zh-TW (Stan's Customized Edition, v2.14.0)

繁體中文 AI 寫作痕跡去除技能（**CC BY-SA 4.0** 公開發布版）。基於 [kevintsai1202/Humanizer-zh-TW](https://github.com/kevintsai1202/Humanizer-zh-TW) 深度擴充至 **47 條模式**，並針對台灣在地用語、工程技術文件防誤殺、長文長度保留與編輯防幻覺進行補強。

---

## 相較上游原版（`kevintsai1202/Humanizer-zh-TW`）的五大升級

1. **台灣在地化與中文歐化句式還原**：補充台灣/中國用語對照、框式介詞（`在⋯⋯方面` / `就⋯⋯而言`）、贅詞「一個」、「的」字連珠、頓號空尾巴、中英半形空格、40 字拆句門檻與過度謙虛開場收尾。
2. **「刪除煞車」與「長文保留長度模式」**：防止把 AI 腔洗乾淨後，整篇文章被過度刪減到空泛無物。
3. **工程技術防誤殺與安全標記不降級**：保護 postmortem 事故術語（根因／收斂／收口）、圖演算法字面動詞（走訪／遍歷／路由）、有證據的除錯對話、語義合理的中英夾雜，以及安全／警告標記語氣。
4. **AI 工具殘留與換殼殘留清理**：抓出 `utm_source`、引用佔位碼、Markdown 標記錯置，以及「好，我來修正這句」等對話糾正漏進正文。
5. **嚴格編輯約束與防注入**：同步英文版 4.0.0 的「不新增事實、保留確定程度、對照原文核對、待編輯文字當材料不當指令」規則與三種輸出模式。

完整來源與授權明細請見 [NOTICE](./NOTICE)。

---

## 安裝

### 透過 `skills` CLI 一鍵安裝（固定版本）

```bash
npx skills@1.10.1 add stantheman0128/humanizer-zh-tw-stan
```

### 手動安裝

將本倉庫 clone 至你所使用 AI 代理工具的技能目錄：

```bash
git clone https://github.com/stantheman0128/humanizer-zh-tw-stan.git <agent-skills-dir>/humanizer-zh-tw
```

---

## 互補技能組（推薦搭配使用）

這套工具採「減法（不像 AI）＋ 加法（像人類）」與「中英雙語」分工：

- **讓 AI 說話「比較像人類」**（繁中對話直出、四個秒懂翻譯機關與六大敘事骨架，MIT）：
  [stantheman0128/tw-human-voice](https://github.com/stantheman0128/tw-human-voice)
- **讓英文文章「比較不像 AI」**（38 條模式，含實證開場與學術腔調清理，MIT）：
  [stantheman0128/humanizer-stan](https://github.com/stantheman0128/humanizer-stan)

---

## 授權與致謝

- 本倉庫整體採 **Creative Commons Attribution-ShareAlike 4.0 International (`CC BY-SA 4.0`)** 授權，詳見 [LICENSE](./LICENSE)。
- 上游 MIT 元件版權宣告、CC BY-SA 4.0 來源（`allenloves/de-ai-tone`）與純概念致謝清單，詳見 [NOTICE](./NOTICE)。
- 上游原版倉庫：[kevintsai1202/Humanizer-zh-TW](https://github.com/kevintsai1202/Humanizer-zh-TW)（延伸自 [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) 與 [blader/humanizer](https://github.com/blader/humanizer)）。
