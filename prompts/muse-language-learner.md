請幫我安裝「Language Learner」（社群推介／研究版）。

安裝指示：喺你 VM 嘅 ~/workspace/custom-skills/muse-language-learner/ 建立以下四個檔案，內容照每段 FILE 標記下面嘅原文逐字寫入，唔好改寫、唔好刪減；資料夾已存在就先講明同新版有咩差異，等我確認先好覆蓋，唔好直接覆蓋。寫完逐個核對檔案存在同內容完整，列出檔案清單回報我，並話我知點樣觸發使用呢個 Skill，之後按 SKILL.md 嘅指示做事。

## FILE: skill.yaml

```
name: "muse_language_learner"
title: "Language Learner"
description: "同 Muse 互動練語言，自動記錄生字、練習同進度，Space 展示等級、連續日數同溫習清單。"
category: "Work and knowledge"
include_in_prompt: true
```

## FILE: SKILL.md

```
# Language Learner

## 用法

同 Muse 互動練語言，自動記錄生字、練習同進度，Space 展示等級、連續日數同溫習清單。同 Muse 講就做到，Space 係展示板。

## 做法

1. 先問學邊種語言、而家咩程度、目標（旅行、考試、工作）、每日練幾耐。
2. 互動練習：對話、聽寫、造句，用戶答錯即刻溫和糾正，講明點解。
3. 自動記錄：每次練完記低學生字（讀音、意思、例句）、練習紀錄、錯過嘅位入溫習清單。
4. Space 展示：等級進度、連續學習日數、已學生字數、今日生字卡、每週學習圖、要溫習清單。
5. 溫習：按遺忘曲線提用戶溫舊生字，溫完標記。

## 規則

- 程度唔好跳太快，跟用戶程度調節。
- 糾正要溫和，唔好打擊信心。
- 進度數字要真實記錄，唔好作。
## 整 Space 規格（必須跟足，唔好自由發揮）

fullstack 保存資料：等級進度環、連續日數、已學生字數、今日生字卡（撳開揭曉讀音意思例句）、每週學習圖、對話練習紀錄、溫習清單可標記。Actions：加生字、標記已溫習、加練習紀錄、更新進度。手機優先，第一次開啟自動載入示範資料，唔好吉。
```

## FILE: README.md

```
# Language Learner

社群推介／研究版（示範 Space 已實測，Skill 未經學員實測）

同 Muse 互動練語言，自動記錄生字、練習同進度，Space 展示等級、連續日數同溫習清單。

## 試用一句

裝完講「用 Language Learner，同我練日文對話，練完幫我記錄低學生字」。

## 安裝三步

1. 複製安裝 Prompt 貼畀你嘅 Muse，或者用 GitHub 安裝句。
2. Muse 自動裝好並回報檔案清單。
3. 講試用一句開始，叫 Muse 整埋專用 Space 展示。
```

## FILE: references/prompts.md

```
# Language Learner 提示詞

- 同我練日文對話，我係初學者。
- 今日學生字有邊啲？考下我。
- 我連續學咗幾多日？
- 幫我溫習上星期啲生字。
- 用日文同我傾去旅行點問路。
```

## 裝完之後（可選）

裝好之後問用戶：使唔使整埋一個專用 Space 同專用對話，之後用呢個 Skill 就入嗰個 Space／對話做，唔同其他嘢撈亂？用戶話好，先至整；整 Space 時必須跟足 SKILL.md 入面「整 Space 規格」嗰節，唔好自由發揮。用戶話唔使就唔好整，照常喺而家對話用就得。
