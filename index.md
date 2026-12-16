# 飛比 Notes

將影片同連結內容整理成文章，俾人同 agent 都可以直接讀。

## [Google Antigravity 90 分鐘完整教學：由 Rules、Agent Manager 到 MCP 同 Skills 嘅深入跟做教材](https://foodprintcms.github.io/fei-bi-notes/notes/14.md)

- Date: 2026-12-16
- Labels: Antigravity, 深入教學, agent workflow, Google Antigravity, AI Agent, MCP, AI 編程
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/14.html](https://foodprintcms.github.io/fei-bi-notes/notes/14.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/14.md](https://foodprintcms.github.io/fei-bi-notes/notes/14.md)

呢條 1 小時 28 分鐘影片唔係單一連貫課程，而係將概念講解、介面示範同五個 project 拼埋一齊：Snake Game、MCP 天氣工具、航班追蹤、投資分析同 Subway Surfers 式跑酷遊戲。真正值得學嘅唔係邊個掣喺邊，而係一套工作方法——定目標、俾 Rules 同 Knowledge、喺 Agent Manager 派工、用 Artifacts 驗收、再用 MCP／Browser／Skills 擴充能力。本文按原片時間軸拆解，標明邊啲係講者真示範、邊啲只係概念講解、邊啲版本好易變，並附跟做練習同安全檢查清單，俾你睇完可以自己重做一次。

## [由 micromanage 一個 agent 到瞓覺都 merge：Lauren Tan（poteto）嘅 trust ladder、verification skill 同 full autopilot 深入教學](https://foodprintcms.github.io/fei-bi-notes/notes/13.md)

- Date: 2026-12-16
- Labels: pstack, Lauren Tan, 深入教學, trust ladder, AI agent workflow, verification, 軟件工程
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/13.html](https://foodprintcms.github.io/fei-bi-notes/notes/13.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/13.md](https://foodprintcms.github.io/fei-bi-notes/notes/13.md)

Matt Pocock 訪問 pstack 作者 Lauren Tan（poteto）約 65 分鐘，核心唔係「開多啲 agent」，而係先起好俾 agent 自己睇到結果、自己修正嘅環境，先至有資格逐步放手。呢篇按訪問逐段拆 trust ladder 點爬、verification skill 點起、full autopilot 實際行咩 loop、幾時唔好用，並附可直接套落自己 workflow 嘅練習同檢查清單。文入面嘅 PR 數量等數字係受訪者／主持自述，未經獨立核實，會逐處標明。

## [Agent 可以改自己嘅工具，但唔可以自己擴大權力：第三方拆解 Meta Muse 權限架構](https://foodprintcms.github.io/fei-bi-notes/notes/12.md)

- Date: 2026-12-16
- Labels: Muse, agent 權限, bot 身份, 安全架構, AI agent 安全, Meta Muse, 權限架構, least privilege
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/12.html](https://foodprintcms.github.io/fei-bi-notes/notes/12.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/12.md](https://foodprintcms.github.io/fei-bi-notes/notes/12.md)

呢條係 Turing Post《Attention Span》嘅第三方分析片，唔係 Meta 官方說明。核心論點：Muse 可以寫新工具、改工作環境、搵新路線，但「識做」唔等於「准做」，批准權要放喺 agent 改唔到嘅 Sentinel 同作業系統層。片中同時講明，prompt injection、批准疲勞同「對邊個安全」仍未解決。

## [信任唔係靠感覺：Anthropic 點樣逐步放手俾 Claude 做團隊 agent](https://foodprintcms.github.io/fei-bi-notes/notes/11.md)

- Date: 2026-12-16
- Labels: Anthropic, Claude Code, 信任機制, evals, AI agent 信任, Claude Tag
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/11.html](https://foodprintcms.github.io/fei-bi-notes/notes/11.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/11.md](https://foodprintcms.github.io/fei-bi-notes/notes/11.md)

AI Engineer 一場英文對談入面，Anthropic 嘅 Cat Wu 同 Thariq Shihipar 講得最實在嘅，唔係新模型有幾勁，而係信任點樣一步步賺返嚟：先有 evals、red-teaming 同 sandbox 證據，先至逐個範圍收起人手 review。Claude Tag 就係呢套信任落到團隊層面嘅結果——一個住喺 Slack、會主動跟進嘅 proactive agent。片入面所有數字都係 Anthropic 自述，唔係第三方核實。

## [Bot 有自己 login、入 Slack、慢慢賺權限：Grok Bot 團隊講 AI coworker 點入公司](https://foodprintcms.github.io/fei-bi-notes/notes/10.md)

- Date: 2026-12-16
- Labels: Lauren Tan, GrokBot, AI coworker, bot 身份, Grok Bot, 權限與信任
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/10.html](https://foodprintcms.github.io/fei-bi-notes/notes/10.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/10.md](https://foodprintcms.github.io/fei-bi-notes/notes/10.md)

今次唔係再講 Lauren Tan 個人點用幾十個 agent ship code，而係佢同 Roman Ugarte 以 Grok Bot 核心團隊身份，講產品點設計：一隻 bot 要有自己嘅身份、login 同工作位置，權限好似新人入職咁逐步賺返嚟。最值得睇嘅新角度係組織層面——共享 team bot、bot 之間點傾偈俾人睇到、同埋邊個有權指揮隻 bot。佢哋亦老實講，權限同身份成個行業都未有標準答案。

## [Lauren Tan 用 GrokBot 起 pop-up 店：34 分鐘直播實作，同標題講嘅「24/7 Agent Graph」唔同](https://foodprintcms.github.io/fei-bi-notes/notes/9.md)

- Date: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, AI Agent, 直播實作
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/9.html](https://foodprintcms.github.io/fei-bi-notes/notes/9.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/9.md](https://foodprintcms.github.io/fei-bi-notes/notes/9.md)

呢條片唔係標題所講嘅「Ultimate 5-Step Guide」，亦冇示範點樣 build 一個 24/7 自動運作嘅 AI agent graph。實際內容係一場直播工作坊片段：Lauren 同其他人用 GrokBot 分工，邊傾邊試起一間 GrokBot pop-up 店，傾 merch、門票同場地。價值在於睇到真人點樣將 bot 當員工咁分工同即場原型，唔在於跟住做嘅教學步驟。

## [Lauren Tan 點樣由唔信 agent，走到俾 agent 自動 merge PR：pstack、verification 同硬約束](https://foodprintcms.github.io/fei-bi-notes/notes/7.md)

- Date: 2026-12-16
- Labels: Lauren Tan, pstack, GrokBot, AI agents, Grok Bot, 軟件工程
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/7.html](https://foodprintcms.github.io/fei-bi-notes/notes/7.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/7.md](https://foodprintcms.github.io/fei-bi-notes/notes/7.md)

呢條約 56 分鐘嘅 workshop 片，表面賣點係「20+ GrokBot agents 用 /loop、/goal 喺 pstack 入面瞓覺都 ship code」，但正片真正講嘅唔係點砌一隊 bot，而係點建立信任：先令 agent 識自己跑產品驗證，再用 skills 同 evals 管住行為，最後將規矩寫入架構同 CI，先敢放大到 cloud agents 同 auto-merge。最值得睇嘅係呢條次序——唔好跳步，一嚟就開幾十個 agent 只會燒 token。

## [由唔信 agent 到瞓醒有 20 個 PR 已 merge：Lauren Tan 講 verification、pstack 同點樣先好 scale](https://foodprintcms.github.io/fei-bi-notes/notes/6.md)

- Date: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, verification, pstack, 軟件工程
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/6.html](https://foodprintcms.github.io/fei-bi-notes/notes/6.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/6.md](https://foodprintcms.github.io/fei-bi-notes/notes/6.md)

呢條約 57 分鐘嘅 workshop，核心唔係點樣一次開 21 個 agent，而係點樣建立信任：先令 agent 證明自己做啱，再將成功做法寫成 skills、用 evals 守住，最後先上 cloud 並行同 auto-merge。Lauren Tan 話自己而家瞓醒會見到約 20 個 PR 已 land、上個月 land 咗約 1,000 個 PR；但佢同時強調，冇 verification 就跳去開一百個 agent，只係燒 token。標題同描述入面嘅「21+」「/goal」「Chief of Staff」喺逐字稿入面冇實質交代，唔好當成片中教學內容。

## [Lauren Tan 點樣由微管理一個 Agent，去到瞓醒有 PR 已 Merge：關鍵唔係開多啲，而係驗證同環境](https://foodprintcms.github.io/fei-bi-notes/notes/5.md)

- Date: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, AI Agents, pstack, 軟件工程, 驗證
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/5.html](https://foodprintcms.github.io/fei-bi-notes/notes/5.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/5.md](https://foodprintcms.github.io/fei-bi-notes/notes/5.md)

呢條約 65 分鐘嘅訪談，係主持 Matt 就 Lauren Tan 之前一篇講「一個月 ship 2,500 個 PR」嘅 talk 做 Q&A。佢嘅答案唔係秘訣式 prompt，而係一條 trust ladder：先令一個 agent 識自己驗證工作，再用 skills、lint、type 同 codebase 結構將正確做法變成預設，最後先接通外在訊號同 coordinator agents，等佢哋通宵自己 merge。數字好誇張，但佢同時講明大部分唔係新功能、過程好燒 token，而且要花好多時間先去到嗰個信任程度。

## [Lauren Tan 點樣由盯實一個 agent，去到俾 agent 自己 merge PR：信任曲線、驗證同硬約束](https://foodprintcms.github.io/fei-bi-notes/notes/4.md)

- Date: 2026-12-16
- Labels: Lauren Tan, AI agent, GrokBot, AI coding agent, PStack, 軟件工程
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/4.html](https://foodprintcms.github.io/fei-bi-notes/notes/4.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/4.md](https://foodprintcms.github.io/fei-bi-notes/notes/4.md)

呢條約 55 分鐘嘅講座唔係教 prompt 技巧，而係講點樣一步步建立對 coding agent 嘅信任：先俾 agent 自己跑起個 app 驗證、再用 feature map 教佢去邊度搵功能、將失敗變成 skills 同 evals，最後用架構同 CI 硬約束兜底，先至放大到 cloud agents 同 auto-merge。Lauren Tan 自述上個月 land 咗約 1,000 個 PR，但佢同時講明自己喺 token 近乎無限嘅環境工作，數字同做法唔可以照抄。

## [先唔好起工廠：AI agent 時代，工程師嘅槓桿去咗邊？](https://foodprintcms.github.io/fei-bi-notes/notes/3.md)

- Date: 2026-12-16
- Labels: AI agent, Software Factory, 軟件工程, 研發團隊
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/3.html](https://foodprintcms.github.io/fei-bi-notes/notes/3.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/3.md](https://foodprintcms.github.io/fei-bi-notes/notes/3.md)

「Software factory」聽落好勁，但 React Compiler 核心團隊嘅 Lauren Tan 認為呢個詞太空泛，講咗等於冇講。呢條 11 分鐘嘅片將佢同 Matt Palmer 喺 2026 年 12 月 9 日直播嘅討論整理成五個想法，核心一句：唔好急住自動化，先令 agent 寫出嚟嘅嘢值得信任。對緊用 AI agent 寫 code、又諗緊點樣放大產能嘅團隊，呢篇值得睇。

## [Muse AI 熱潮同 GTA 家務 App：方便到令人驚，定係懶到冇晒自己？](https://foodprintcms.github.io/fei-bi-notes/notes/2.md)

- Date: 2026-12-16
- Labels: Muse AI, AI agent, 香港花生, GTA
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/2.html](https://foodprintcms.github.io/fei-bi-notes/notes/2.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/2.md](https://foodprintcms.github.io/fei-bi-notes/notes/2.md)

香港花生《大君伐》周四版第 3 節，用大半節傾 Meta 旗下 Muse AI 點解突然洗版 Threads、IG 同連登，再用一個將家務變成 GTA 任務嘅 App 收尾。主持嘅結論唔係「唔好用」，而係：佢真係幫到手，但代價係你嘅資料、習慣，同埋慢慢唔再自己諗。

## [唔好再叫 Claude 摘要一封信：工程主管 Felix Rieseberg 講點樣交出真正目標](https://foodprintcms.github.io/fei-bi-notes/notes/1.md)

- Date: 2026-12-16
- Labels: Claude, AI 工作流程, Prompt 技巧, AI Agent
- HTML: [https://foodprintcms.github.io/fei-bi-notes/notes/1.html](https://foodprintcms.github.io/fei-bi-notes/notes/1.html)
- Markdown: [https://foodprintcms.github.io/fei-bi-notes/notes/1.md](https://foodprintcms.github.io/fei-bi-notes/notes/1.md)

Anthropic 負責 Claude.ai、Cowork 同 Claude Code Desktop 工程嘅 Felix Rieseberg 喺訪談入面提出一個幾尖銳嘅診斷：好多人用緊最強嘅模型，做緊嘅卻係 2024 年嗰種細任務。佢嘅解法唔係學更多 prompt 花招，而係將目標交大啲、俾 AI 接觸原始資料，再用對抗式審查捉住佢自信地講錯嘅地方。呢條片係原訪談嘅精選剪輯版，加咗雙語字幕同英文單字環節，適合想重新諗自己點用 AI 嘅人睇。
