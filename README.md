# The Thought of Yukito Go — dataset / 郷由稀斗の思想 — データセット

Snapshots of <https://www.gyact-tech.com/thought.json>: the thought of Yukito Go (郷由稀斗) split into claims, in Japanese and English.

| File | Content |
|---|---|
| `data/thought.json` | Claims, terms and types (schema version in `version`) |
| `data/thought.ja.md` / `data/thought.en.md` | The same content as Markdown |

How to read it:

- `type` is one of position, principle, hypothesis, question, observation, objection.
- For `objection`, `statement` is the counterargument, **not his view**. His reply is in `response` (`null` while he has not replied), and `respondsTo` lists the claims it targets.
- A revised claim keeps its earlier wordings in `history`. A claim with `status: "retired"` is withdrawn and is not his current view.
- `source.quote` (and `source.responseQuote`) is the original sentence in the essay, copied verbatim. Claims without an essay record the date he approved them in `source.approved`.

A workflow fetches the live file every Monday and makes a release when it changed. Each release is archived on Zenodo with its own DOI.

DOI (all versions): [10.5281/zenodo.24917895](https://doi.org/10.5281/zenodo.24917895)

License: CC BY 4.0. Cite as shown in `CITATION.cff`, or as: Yukito Go, "The Thought of Yukito Go", gyact-tech.com.

日本語: gyact-tech.com/thought.json の版付きの写しです。毎週月曜に公開中のデータを取り込み、変わっていればリリースを作り、Zenodo が DOI を付けて保存します。objection の statement は本人の主張ではなく、本人の応答は response にあります。status が retired の命題は取り下げたもので、いまの立場ではありません。
