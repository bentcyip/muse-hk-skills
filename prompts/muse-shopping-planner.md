請幫我安裝「Shopping Planner」（社群推介／研究版）。

安裝指示：喺你 VM 嘅 ~/workspace/custom-skills/muse-shopping-planner/ 建立以下四個檔案，內容照每段 FILE 標記下面嘅原文逐字寫入，唔好改寫、唔好刪減；資料夾已存在就先講明同新版有咩差異，等我確認先好覆蓋，唔好直接覆蓋。寫完逐個核對檔案存在同內容完整，列出檔案清單回報我，並話我知點樣觸發使用呢個 Skill，之後按 SKILL.md 嘅指示做事。

## FILE: skill.yaml

```
name: "muse_shopping_planner"
title: "Shopping Planner"
description: "自動格價、Show Room 展示、衫褲鞋自動配搭試穿、購物車儲存原舖連結同總數，同 Muse 講就做到，Space 係展示板。"
category: "Work and knowledge"
include_in_prompt: true
```

## FILE: SKILL.md

```
# Shopping Planner

## 用法

用戶講一句、send 相或者 send 連結，你幫佢格價、配搭、放入購物車。Space 係展示板：Show Room 睇候選、配搭頁睇成套、購物車頁睇揀好嘅同總數。

## 做法

1. 先問齊：買咩、預算、尺碼、顏色喜好、有冇指定舖頭或者唔要邊啲。
2. 自動格價：同一件貨搵唔同舖，列標價、運費、連運費總價、送貨時間；邊間最平講明，查唔到實價就標明未核實，唔好作價。
3. Show Room：候選商品放 Space 展示卡，有相、價錢、邊間舖、原舖連結；用戶講邊件好就放入購物車，唔好嘅就剔走。
4. 自動配搭：衫、褲、鞋、袋襯成一套展示；用戶 send 自己相嚟，可以試穿上身睇效果，講明係示意圖，尺碼要跟返原舖尺寸表。
5. 購物車：存喺 Space，逐件記原舖連結、加入時價錢、加入日期、數量，計總數；之後可以幫用戶睇有冇減價。
6. 落單付款：撳連結去原舖畀，唔好代用戶畀錢；落單之前列明項目、總額，等用戶講 yes。

## 規則

- 價錢、庫存未查實唔好扮實；格價要連運費計。
- 試穿圖係示意，唔保證實物色差同尺碼。
- 唔好自動落單、自動付款。
```

## FILE: README.md

```
# Shopping Planner

社群推介／研究版（示範 Space 已實測，Skill 未經學員實測）

自動格價、Show Room 展示、衫褲鞋配搭試穿、購物車存原舖連結同總數。

## 試用一句

裝完講「用 Shopping Planner，幫我襯一套去旅行嘅衫，預算 1500」。

## 安裝三步

1. 複製安裝 Prompt 貼畀你嘅 Muse，或者用 GitHub 安裝句。
2. Muse 自動裝好並回報檔案清單。
3. 講試用一句開始，叫 Muse 整埋專用 Space 做 Show Room 同購物車。
```

## FILE: references/prompts.md

```
# Shopping Planner 提示詞

- 幫我搵呢對鞋邊度最平，連運費計。
- 幫我襯一套去旅行嘅衫，預算 1500，衫褲鞋都要。
- Send 相：用我張相試穿呢套衫畀我睇。
- 將第二件放入購物車。
- 購物車而家總共幾多？有冇邊件減咗價？
- 邊件最抵買？點解？
```

## 裝完之後（可選）

裝好之後問用戶：使唔使整埋一個專用 Space 同專用對話，之後用呢個 Skill 就入嗰個 Space／對話做，唔同其他嘢撈亂？用戶話好，先至整；整 Space 時將呢個 Skill 嘅用法同常用 Prompt 放入去，方便佢一開就用到。用戶話唔使就唔好整，照常喺而家對話用就得。
