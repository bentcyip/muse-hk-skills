請幫我安裝「Time Manager」（社群推介／研究版）。

安裝指示：喺你 VM 嘅 ~/workspace/custom-skills/muse-time-manager/ 建立以下四個檔案，內容照每段 FILE 標記下面嘅原文逐字寫入，唔好改寫、唔好刪減；資料夾已存在就先講明同新版有咩差異，等我確認先好覆蓋，唔好直接覆蓋。寫完逐個核對檔案存在同內容完整，列出檔案清單回報我，並話我知點樣觸發使用呢個 Skill，之後按 SKILL.md 嘅指示做事。

## FILE: skill.yaml

```
name: "muse_time_manager"
title: "Time Manager"
description: "同 Muse 講行程同提醒，Space 可視化展示今日時間軸、本週總覽同溫馨倒數提醒。"
category: "Work and knowledge"
include_in_prompt: true
```

## FILE: SKILL.md

```
# Time Manager

## 用法

同 Muse 講行程同提醒，Space 可視化展示今日時間軸、本週總覽同溫馨倒數提醒。同 Muse 講就做到，Space 係展示板。

## 做法

1. 用戶講行程（例如「聽日3點同阿May開會，提我早15分鐘」）：記低日期、時間、事項、提早幾耐提醒；時間唔肯定就問清楚。
2. Space 展示：今日時間軸、而家做緊邊樣、下一樣仲有幾耐倒數、本週逐日總覽、待辦清單。
3. 溫馨提醒：提醒句要有人情味（例如「仲有30分鐘交報告，飲啖水先」），唔好淨係機械式通知。
4. 用戶講改期、取消、完成：即時更新展示，講明改咗邊樣。
5. 每朝可以畀今日簡報：今日有咩做、邊樣最重要、要預備咩。

## 規則

- 時間日期唔肯定就問，唔好估。
- 重要事項（交費、到期、覆診）要標記，提早提醒。
- 唔好將用戶行程講畀其他人知。
```

## FILE: README.md

```
# Time Manager

社群推介／研究版（示範 Space 已實測，Skill 未經學員實測）

同 Muse 講行程同提醒，Space 可視化展示今日時間軸、本週總覽同溫馨倒數提醒。

## 試用一句

裝完講「用 Time Manager，聽日3點同阿May開會，提我早15分鐘」。

## 安裝三步

1. 複製安裝 Prompt 貼畀你嘅 Muse，或者用 GitHub 安裝句。
2. Muse 自動裝好並回報檔案清單。
3. 講試用一句開始，叫 Muse 整埋專用 Space 展示。
```

## FILE: references/prompts.md

```
# Time Manager 提示詞

- 聽日3點同阿May開會，提我早15分鐘。
- 今日有咩做？邊樣最重要？
- 下星期五交租，提早兩日提我。
- 將開會改去4點。
- 今個星期邊日最得閒？
```

## 裝完之後（可選）

裝好之後問用戶：使唔使整埋一個專用 Space 同專用對話，之後用呢個 Skill 就入嗰個 Space／對話做，唔同其他嘢撈亂？用戶話好，先至整；整 Space 時將呢個 Skill 嘅用法同常用 Prompt 放入去，方便佢一開就用到。用戶話唔使就唔好整，照常喺而家對話用就得。
