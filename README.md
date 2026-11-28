# mdprism

知識ベース型の Markdown を正しく美しく描くローカル Markdown Server。

## 名前の由来

**mdprism** は、Markdown を拡張ごとに正しく描き分け、テーマで見た目を差し替えられるローカル Markdown Server であることを表す。
光をプリズムに通すと波長ごとに分かれ、どの色に見えるかは光の当て方で変わる。同じように、GFM / CommonMark の本体に加え、Mermaid、frontmatter、Obsidian と LLM Wiki の拡張を、それぞれ正しい描画へ振り分ける。GitHub 上に同名の repo は無い。

検討した他の候補:

- `mdhost` / `mdsrv` は「配信する」ことしか言っておらず、価値の中心である描画の正しさと品質から外れる (`mdsrv` は分子動力学の nglviewer/mdsrv とも同名)
- `markview` / `folio` / `vellum` / `inkwell` は同名の有名 repo があり (★136〜★16386)、公開したときに検索で埋もれる
- `marklens` / `mdlens` は「見る」側に寄り、常駐するサーバーであることや CSS を差し替えられることが読めない
- `mdgalley` (校正刷り) は用途に合うが、galley は一般に「厨房」の意味で通っていて説明が要る
- `mdloupe` は綴りが伝わりにくく、口で言うと「ループ」と紛れる
- `mdproof` は leroycep/mdproof (★184) と同名で、`mdglow` は charmbracelet/glow の派生と誤解されやすい
- `mdgloss` は「表面だけ取り繕う」という意味もあり、仕様準拠の真面目さと合わない
