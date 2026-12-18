# 飛比 Notes 分類：人物與案例

呢個分類有 10 篇。主索引：https://foodprintcms.github.io/fei-bi-notes/index.md

## 唔好浪費時間寫 spec：問唔清嘅問題，用 throwaway prototype 答

- 編號: #17
- 日期: 2026-12-18
- Labels: Agentic coding, Matt Pocock, 學習資源倉庫, spec-driven, prototyping, AI coding
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/17.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/17.md
- 來源: https://www.youtube.com/watch?v=n0VhIVtviC0

Matt Pocock 對 spec-driven development 提出反方觀點：好多人將力氣放晒喺寫一份極詳細嘅 spec，以為寫得夠盡 AI 就會一次過做啱；但寫 code 嘅成本已經跌到好低，唔少問題根本唔應該用文字討論，而應該即刻整一個用完即棄嘅 prototype 出嚟睇。呢篇講清楚咩問題值得用 prototype 答、點校準 spec 要寫到邊個程度，同佢點由 prototype 行到 production。

## 自主權要逐級賺：Factory 點用 checkpoint 同可量度質素放手俾 agent

- 編號: #15
- 日期: 2026-12-18
- Labels: Agent 信任、身份、evals, AI Engineer, 學習資源倉庫, Agent自主權, Checkpoint與驗證, Factory Workstreams, 質素量度
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/15.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/15.md
- 來源: https://www.youtube.com/watch?v=PEkRWqhBbl4

Factory 核心 agent 團隊主管 Luke Alvoeiro 講佢哋點由一次性嘅 Missions，演進到長期運作嘅 Workstreams。核心主張好簡單：唔好第一日就決定信唔信 agent，而係用一個個 checkpoint 逐級放權——每一級都用可量度嘅質素證據（尤其係「regret-free merge rate」）嚟換。想學點管理 agent 權限、幾時先好放手，呢條 15 分幾鐘嘅片係第一手實戰講法，值得睇。

## 由 micromanage 一個 agent 到瞓覺都 merge：Lauren Tan（poteto）嘅 trust ladder、verification skill 同 full autopilot 深入教學

- 編號: #13
- 日期: 2026-12-16
- Labels: pstack, Lauren Tan, 深入教學, trust ladder, AI agent workflow, verification, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/13.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/13.md
- 來源: https://www.youtube.com/watch?v=MN9dGgmLyso

Matt Pocock 訪問 pstack 作者 Lauren Tan（poteto）約 65 分鐘，核心唔係「開多啲 agent」，而係先起好俾 agent 自己睇到結果、自己修正嘅環境，先至有資格逐步放手。呢篇按訪問逐段拆 trust ladder 點爬、verification skill 點起、full autopilot 實際行咩 loop、幾時唔好用，並附可直接套落自己 workflow 嘅練習同檢查清單。文入面嘅 PR 數量等數字係受訪者／主持自述，未經獨立核實，會逐處標明。

## Bot 有自己 login、入 Slack、慢慢賺權限：Grok Bot 團隊講 AI coworker 點入公司

- 編號: #10
- 日期: 2026-12-16
- Labels: Lauren Tan, GrokBot, AI coworker, bot 身份, 權限與信任
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/10.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/10.md
- 來源: https://www.youtube.com/watch?v=y1-9yeYLJUo

今次唔係再講 Lauren Tan 個人點用幾十個 agent ship code，而係佢同 Roman Ugarte 以 Grok Bot 核心團隊身份，講產品點設計：一隻 bot 要有自己嘅身份、login 同工作位置，權限好似新人入職咁逐步賺返嚟。最值得睇嘅新角度係組織層面——共享 team bot、bot 之間點傾偈俾人睇到、同埋邊個有權指揮隻 bot。佢哋亦老實講，權限同身份成個行業都未有標準答案。

## Lauren Tan 用 GrokBot 起 pop-up 店：34 分鐘直播實作，同標題講嘅「24/7 Agent Graph」唔同

- 編號: #9
- 日期: 2026-12-16
- Labels: Lauren Tan, AI Agent, GrokBot, 直播實作
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/9.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/9.md
- 來源: https://www.youtube.com/watch?v=YW8qGOnlEBs

呢條片唔係標題所講嘅「Ultimate 5-Step Guide」，亦冇示範點樣 build 一個 24/7 自動運作嘅 AI agent graph。實際內容係一場直播工作坊片段：Lauren 同其他人用 GrokBot 分工，邊傾邊試起一間 GrokBot pop-up 店，傾 merch、門票同場地。價值在於睇到真人點樣將 bot 當員工咁分工同即場原型，唔在於跟住做嘅教學步驟。

## Lauren Tan 點樣由唔信 agent，走到俾 agent 自動 merge PR：pstack、verification 同硬約束

- 編號: #7
- 日期: 2026-12-16
- Labels: Lauren Tan, pstack, GrokBot, AI Agent, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/7.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/7.md
- 來源: https://www.youtube.com/watch?v=yw_QhowlZ2g

呢條約 56 分鐘嘅 workshop 片，表面賣點係「20+ GrokBot agents 用 /loop、/goal 喺 pstack 入面瞓覺都 ship code」，但正片真正講嘅唔係點砌一隊 bot，而係點建立信任：先令 agent 識自己跑產品驗證，再用 skills 同 evals 管住行為，最後將規矩寫入架構同 CI，先敢放大到 cloud agents 同 auto-merge。最值得睇嘅係呢條次序——唔好跳步，一嚟就開幾十個 agent 只會燒 token。

## 由唔信 agent 到瞓醒有 20 個 PR 已 merge：Lauren Tan 講 verification、pstack 同點樣先好 scale

- 編號: #6
- 日期: 2026-12-16
- Labels: Lauren Tan, AI Agent, GrokBot, verification, pstack, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/6.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/6.md
- 來源: https://www.youtube.com/watch?v=PcO998TSzIs

呢條約 57 分鐘嘅 workshop，核心唔係點樣一次開 21 個 agent，而係點樣建立信任：先令 agent 證明自己做啱，再將成功做法寫成 skills、用 evals 守住，最後先上 cloud 並行同 auto-merge。Lauren Tan 話自己而家瞓醒會見到約 20 個 PR 已 land、上個月 land 咗約 1,000 個 PR；但佢同時強調，冇 verification 就跳去開一百個 agent，只係燒 token。標題同描述入面嘅「21+」「/goal」「Chief of Staff」喺逐字稿入面冇實質交代，唔好當成片中教學內容。

## Lauren Tan 點樣由微管理一個 Agent，去到瞓醒有 PR 已 Merge：關鍵唔係開多啲，而係驗證同環境

- 編號: #5
- 日期: 2026-12-16
- Labels: Lauren Tan, AI Agent, GrokBot, pstack, 軟件工程, 驗證
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/5.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/5.md
- 來源: https://www.youtube.com/watch?v=6hxp0SpGxz8

呢條約 65 分鐘嘅訪談，係主持 Matt 就 Lauren Tan 之前一篇講「一個月 ship 2,500 個 PR」嘅 talk 做 Q&A。佢嘅答案唔係秘訣式 prompt，而係一條 trust ladder：先令一個 agent 識自己驗證工作，再用 skills、lint、type 同 codebase 結構將正確做法變成預設，最後先接通外在訊號同 coordinator agents，等佢哋通宵自己 merge。數字好誇張，但佢同時講明大部分唔係新功能、過程好燒 token，而且要花好多時間先去到嗰個信任程度。

## Lauren Tan 點樣由盯實一個 agent，去到俾 agent 自己 merge PR：信任曲線、驗證同硬約束

- 編號: #4
- 日期: 2026-12-16
- Labels: Lauren Tan, AI Agent, GrokBot, AI coding agent, pstack, 軟件工程
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/4.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/4.md
- 來源: https://www.youtube.com/watch?v=I_oMJk6barY

呢條約 55 分鐘嘅講座唔係教 prompt 技巧，而係講點樣一步步建立對 coding agent 嘅信任：先俾 agent 自己跑起個 app 驗證、再用 feature map 教佢去邊度搵功能、將失敗變成 skills 同 evals，最後用架構同 CI 硬約束兜底，先至放大到 cloud agents 同 auto-merge。Lauren Tan 自述上個月 land 咗約 1,000 個 PR，但佢同時講明自己喺 token 近乎無限嘅環境工作，數字同做法唔可以照抄。

## Muse AI 熱潮同 GTA 家務 App：方便到令人驚，定係懶到冇晒自己？

- 編號: #2
- 日期: 2026-12-16
- Labels: Muse AI, AI Agent, 香港花生, GTA
- HTML: https://foodprintcms.github.io/fei-bi-notes/notes/2.html
- Markdown: https://foodprintcms.github.io/fei-bi-notes/notes/2.md
- 來源: https://www.youtube.com/live/62aZMrF_pi8?is=KsL0zRCZdte9ZvoT

香港花生《大君伐》周四版第 3 節，用大半節傾 Meta 旗下 Muse AI 點解突然洗版 Threads、IG 同連登，再用一個將家務變成 GTA 任務嘅 App 收尾。主持嘅結論唔係「唔好用」，而係：佢真係幫到手，但代價係你嘅資料、習慣，同埋慢慢唔再自己諗。
