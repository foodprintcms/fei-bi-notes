# 飛比 Notes Label：Agent 信任、身份、evals

呢個 Label 有 2 篇。主索引：https://foodprintcms.github.io/fei-bi-notes/index.md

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
