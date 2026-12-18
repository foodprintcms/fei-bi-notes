# 飛比 Notes 分類：深入教學與實作

呢個分類有 4 篇。主索引：https://foodprintcms.github.io/fei-bi-notes/index.md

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

## Lauren Tan 用 GrokBot 起 pop-up 店：34 分鐘直播實作，同標題講嘅「24/7 Agent Graph」唔同

- 編號: #9
- 日期: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, AI Agent, 直播實作
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/9.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/9.md
- 來源: https://www.youtube.com/watch?v=YW8qGOnlEBs

呢條片唔係標題所講嘅「Ultimate 5-Step Guide」，亦冇示範點樣 build 一個 24/7 自動運作嘅 AI agent graph。實際內容係一場直播工作坊片段：Lauren 同其他人用 GrokBot 分工，邊傾邊試起一間 GrokBot pop-up 店，傾 merch、門票同場地。價值在於睇到真人點樣將 bot 當員工咁分工同即場原型，唔在於跟住做嘅教學步驟。

## Lauren Tan 點樣由盯實一個 agent，去到俾 agent 自己 merge PR：信任曲線、驗證同硬約束

- 編號: #4
- 日期: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, AI coding agent, PStack, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/4.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/4.md
- 來源: https://www.youtube.com/watch?v=I_oMJk6barY

呢條約 55 分鐘嘅講座唔係教 prompt 技巧，而係講點樣一步步建立對 coding agent 嘅信任：先俾 agent 自己跑起個 app 驗證、再用 feature map 教佢去邊度搵功能、將失敗變成 skills 同 evals，最後用架構同 CI 硬約束兜底，先至放大到 cloud agents 同 auto-merge。Lauren Tan 自述上個月 land 咗約 1,000 個 PR，但佢同時講明自己喺 token 近乎無限嘅環境工作，數字同做法唔可以照抄。
