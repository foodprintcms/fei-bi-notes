# 飛比 Notes

將影片同連結內容整理成文章，俾人同 agent 都可以直接讀。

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
