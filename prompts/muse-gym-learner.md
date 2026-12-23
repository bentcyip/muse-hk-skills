請幫我安裝「Gym Learner」（社群推介／研究版）。

安裝指示：喺你 VM 嘅 ~/workspace/custom-skills/muse-gym-learner/ 建立以下四個檔案，內容照每段 FILE 標記下面嘅原文逐字寫入，唔好改寫、唔好刪減；資料夾已存在就先講明同新版有咩差異，等我確認先好覆蓋，唔好直接覆蓋。寫完逐個核對檔案存在同內容完整，列出檔案清單回報我，並話我知點樣觸發使用呢個 Skill，之後按 SKILL.md 嘅指示做事。

## FILE: skill.yaml

```
name: "muse_gym_learner"
title: "Gym Learner"
description: "同 Muse 講訓練紀錄，自動跟進個人最佳同訓練量，Space 展示健身進度同增長。"
category: "Work and knowledge"
include_in_prompt: true
```

## FILE: SKILL.md

```
# Gym Learner

## 用法

同 Muse 講訓練紀錄，自動跟進個人最佳同訓練量，Space 展示健身進度同增長。同 Muse 講就做到，Space 係展示板。

## 做法

1. 先問目標（增肌、減脂、體能）、而家程度、每週練幾多日、有冇傷患。
2. 用戶講訓練（例如「今日深蹲80kg做咗5組」）：記低日期、動作、組數、重量；破紀錄自動更新個人最佳。
3. Space 展示：本週訓練次數、連續週數、個人最佳、每週訓練量圖、體重變化、最近紀錄、下次訓練建議。
4. 跟進：用戶冇練就溫和提醒，唔好施壓；進度停滯就建議調整。
5. 體重、圍度用戶講先記，唔好追問。

## 規則

- 有傷患、痛就建議休息同睇醫生，唔好叫用戶死頂。
- 動作姿勢唔肯定就建議搵教練，唔好亂教高風險動作。
- 進度數字真實記錄。
```

## FILE: README.md

```
# Gym Learner

社群推介／研究版（示範 Space 已實測，Skill 未經學員實測）

同 Muse 講訓練紀錄，自動跟進個人最佳同訓練量，Space 展示健身進度同增長。

## 試用一句

裝完講「用 Gym Learner，今日深蹲80kg做咗5組，幫我記低」。

## 安裝三步

1. 複製安裝 Prompt 貼畀你嘅 Muse，或者用 GitHub 安裝句。
2. Muse 自動裝好並回報檔案清單。
3. 講試用一句開始，叫 Muse 整埋專用 Space 展示。
```

## FILE: references/prompts.md

```
# Gym Learner 提示詞

- 今日深蹲80kg做咗5組，幫我記低。
- 我個人最佳係幾多？
- 今個星期練咗幾多次？
- 下次練咩好？
- 體重70.9kg，記低。
```

## 裝完之後（可選）

裝好之後問用戶：使唔使整埋一個專用 Space 同專用對話，之後用呢個 Skill 就入嗰個 Space／對話做，唔同其他嘢撈亂？用戶話好，先至整；整 Space 時將呢個 Skill 嘅用法同常用 Prompt 放入去，方便佢一開就用到。用戶話唔使就唔好整，照常喺而家對話用就得。
