# 飛比 Notes 分類：方法論與工作流

呢個分類有 11 篇。主索引：https://foodprintcms.github.io/fei-bi-notes/index.md

## 唔好浪費時間寫 spec：問唔清嘅問題，用 throwaway prototype 答

- 編號: #17
- 日期: 2026-12-18
- Labels: Agentic coding, Matt Pocock, 學習資源倉庫, spec-driven, prototyping, AI coding
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/17.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/17.md
- 來源: https://www.youtube.com/watch?v=n0VhIVtviC0

Matt Pocock 對 spec-driven development 提出反方觀點：好多人將力氣放晒喺寫一份極詳細嘅 spec，以為寫得夠盡 AI 就會一次過做啱；但寫 code 嘅成本已經跌到好低，唔少問題根本唔應該用文字討論，而應該即刻整一個用完即棄嘅 prototype 出嚟睇。呢篇講清楚咩問題值得用 prototype 答、點校準 spec 要寫到邊個程度，同佢點由 prototype 行到 production。

## 生產級 Agent Evals 點做：先 vibe、再睇 trace，唔好齋睇分數

- 編號: #16
- 日期: 2026-12-18
- Labels: Agent 信任、身份、evals, AI Engineer, 學習資源倉庫, Agent Evals, LLM Judge, Trace 分析, 生產級 Agent
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/16.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/16.md
- 來源: https://www.youtube.com/watch?v=xyL2Ltkh-SA

Google／YouTube Ads 團隊分享佢哋做 agent evals 嘅實戰次序：先打好工具同 critique loop 嘅地基，早期容許靠直覺快速迭代，到要放大先至嚴格化 rubric、校準 LLM judge 同持續用生產數據刷新測試集。最值得記住嘅一句係：pass／fail 分數話唔到你知 agent 點解錯，要睇 trace 先捉到嗰啲「明知故犯」式失敗。

## 自主權要逐級賺：Factory 點用 checkpoint 同可量度質素放手俾 agent

- 編號: #15
- 日期: 2026-12-18
- Labels: Agent 信任、身份、evals, AI Engineer, 學習資源倉庫, Agent自主權, Checkpoint與驗證, Factory Workstreams, 質素量度
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/15.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/15.md
- 來源: https://www.youtube.com/watch?v=PEkRWqhBbl4

Factory 核心 agent 團隊主管 Luke Alvoeiro 講佢哋點由一次性嘅 Missions，演進到長期運作嘅 Workstreams。核心主張好簡單：唔好第一日就決定信唔信 agent，而係用一個個 checkpoint 逐級放權——每一級都用可量度嘅質素證據（尤其係「regret-free merge rate」）嚟換。想學點管理 agent 權限、幾時先好放手，呢條 15 分幾鐘嘅片係第一手實戰講法，值得睇。

## Google Antigravity 90 分鐘完整教學：由 Rules、Agent Manager 到 MCP 同 Skills 嘅深入跟做教材

- 編號: #14
- 日期: 2026-12-16
- Labels: Antigravity, 深入教學, agent workflow, Google Antigravity, AI Agent, MCP, AI 編程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/14.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/14.md
- 來源: https://www.youtube.com/watch?v=5xyuQuXHf8I

呢條 1 小時 28 分鐘影片唔係單一連貫課程，而係將概念講解、介面示範同五個 project 拼埋一齊：Snake Game、MCP 天氣工具、航班追蹤、投資分析同 Subway Surfers 式跑酷遊戲。真正值得學嘅唔係邊個掣喺邊，而係一套工作方法——定目標、俾 Rules 同 Knowledge、喺 Agent Manager 派工、用 Artifacts 驗收、再用 MCP／Browser／Skills 擴充能力。本文按原片時間軸拆解，標明邊啲係講者真示範、邊啲只係概念講解、邊啲版本好易變，並附跟做練習同安全檢查清單，俾你睇完可以自己重做一次。

## 由 micromanage 一個 agent 到瞓覺都 merge：Lauren Tan（poteto）嘅 trust ladder、verification skill 同 full autopilot 深入教學

- 編號: #13
- 日期: 2026-12-16
- Labels: pstack, Lauren Tan, 深入教學, trust ladder, AI agent workflow, verification, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/13.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/13.md
- 來源: https://www.youtube.com/watch?v=MN9dGgmLyso

Matt Pocock 訪問 pstack 作者 Lauren Tan（poteto）約 65 分鐘，核心唔係「開多啲 agent」，而係先起好俾 agent 自己睇到結果、自己修正嘅環境，先至有資格逐步放手。呢篇按訪問逐段拆 trust ladder 點爬、verification skill 點起、full autopilot 實際行咩 loop、幾時唔好用，並附可直接套落自己 workflow 嘅練習同檢查清單。文入面嘅 PR 數量等數字係受訪者／主持自述，未經獨立核實，會逐處標明。

## Lauren Tan 點樣由唔信 agent，走到俾 agent 自動 merge PR：pstack、verification 同硬約束

- 編號: #7
- 日期: 2026-12-16
- Labels: Lauren Tan, pstack, GrokBot, AI agents, Grok Bot, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/7.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/7.md
- 來源: https://www.youtube.com/watch?v=yw_QhowlZ2g

呢條約 56 分鐘嘅 workshop 片，表面賣點係「20+ GrokBot agents 用 /loop、/goal 喺 pstack 入面瞓覺都 ship code」，但正片真正講嘅唔係點砌一隊 bot，而係點建立信任：先令 agent 識自己跑產品驗證，再用 skills 同 evals 管住行為，最後將規矩寫入架構同 CI，先敢放大到 cloud agents 同 auto-merge。最值得睇嘅係呢條次序——唔好跳步，一嚟就開幾十個 agent 只會燒 token。

## 由唔信 agent 到瞓醒有 20 個 PR 已 merge：Lauren Tan 講 verification、pstack 同點樣先好 scale

- 編號: #6
- 日期: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, verification, pstack, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/6.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/6.md
- 來源: https://www.youtube.com/watch?v=PcO998TSzIs

呢條約 57 分鐘嘅 workshop，核心唔係點樣一次開 21 個 agent，而係點樣建立信任：先令 agent 證明自己做啱，再將成功做法寫成 skills、用 evals 守住，最後先上 cloud 並行同 auto-merge。Lauren Tan 話自己而家瞓醒會見到約 20 個 PR 已 land、上個月 land 咗約 1,000 個 PR；但佢同時強調，冇 verification 就跳去開一百個 agent，只係燒 token。標題同描述入面嘅「21+」「/goal」「Chief of Staff」喺逐字稿入面冇實質交代，唔好當成片中教學內容。

## Lauren Tan 點樣由微管理一個 Agent，去到瞓醒有 PR 已 Merge：關鍵唔係開多啲，而係驗證同環境

- 編號: #5
- 日期: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, AI Agents, pstack, 軟件工程, 驗證
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/5.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/5.md
- 來源: https://www.youtube.com/watch?v=6hxp0SpGxz8

呢條約 65 分鐘嘅訪談，係主持 Matt 就 Lauren Tan 之前一篇講「一個月 ship 2,500 個 PR」嘅 talk 做 Q&A。佢嘅答案唔係秘訣式 prompt，而係一條 trust ladder：先令一個 agent 識自己驗證工作，再用 skills、lint、type 同 codebase 結構將正確做法變成預設，最後先接通外在訊號同 coordinator agents，等佢哋通宵自己 merge。數字好誇張，但佢同時講明大部分唔係新功能、過程好燒 token，而且要花好多時間先去到嗰個信任程度。

## Lauren Tan 點樣由盯實一個 agent，去到俾 agent 自己 merge PR：信任曲線、驗證同硬約束

- 編號: #4
- 日期: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, AI coding agent, PStack, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/4.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/4.md
- 來源: https://www.youtube.com/watch?v=I_oMJk6barY

呢條約 55 分鐘嘅講座唔係教 prompt 技巧，而係講點樣一步步建立對 coding agent 嘅信任：先俾 agent 自己跑起個 app 驗證、再用 feature map 教佢去邊度搵功能、將失敗變成 skills 同 evals，最後用架構同 CI 硬約束兜底，先至放大到 cloud agents 同 auto-merge。Lauren Tan 自述上個月 land 咗約 1,000 個 PR，但佢同時講明自己喺 token 近乎無限嘅環境工作，數字同做法唔可以照抄。

## 先唔好起工廠：AI agent 時代，工程師嘅槓桿去咗邊？

- 編號: #3
- 日期: 2026-12-16
- Labels: AI agent, Software Factory, 軟件工程, 研發團隊
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/3.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/3.md
- 來源: https://youtu.be/1eIWOiI2JzY?is=rlAL7FpYekq-X4mE

「Software factory」聽落好勁，但 React Compiler 核心團隊嘅 Lauren Tan 認為呢個詞太空泛，講咗等於冇講。呢條 11 分鐘嘅片將佢同 Matt Palmer 喺 2026 年 12 月 9 日直播嘅討論整理成五個想法，核心一句：唔好急住自動化，先令 agent 寫出嚟嘅嘢值得信任。對緊用 AI agent 寫 code、又諗緊點樣放大產能嘅團隊，呢篇值得睇。

## 唔好再叫 Claude 摘要一封信：工程主管 Felix Rieseberg 講點樣交出真正目標

- 編號: #1
- 日期: 2026-12-16
- Labels: Claude, AI 工作流程, Prompt 技巧, AI Agent
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/1.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/1.md
- 來源: https://youtu.be/YNmA-Och94E?si=gd4ipwxRNwHJ1Rmt

Anthropic 負責 Claude.ai、Cowork 同 Claude Code Desktop 工程嘅 Felix Rieseberg 喺訪談入面提出一個幾尖銳嘅診斷：好多人用緊最強嘅模型，做緊嘅卻係 2024 年嗰種細任務。佢嘅解法唔係學更多 prompt 花招，而係將目標交大啲、俾 AI 接觸原始資料，再用對抗式審查捉住佢自信地講錯嘅地方。呢條片係原訪談嘅精選剪輯版，加咗雙語字幕同英文單字環節，適合想重新諗自己點用 AI 嘅人睇。
