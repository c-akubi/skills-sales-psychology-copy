# sales-psychology-copy

C4.stdによる、商品企画、販売ページ、LP、SNS告知を作る人向けのAIエージェント用スキルです。

人がお金を払う理由になる心理学の型を整理し、対象、悩み、結果、証拠、価格理由へ落として、見出し、本文、画像構成、行動導線を作るための手順をまとめています。

> 本リポジトリは、誇張や事実でない実績、限定、人気、効果を捏造するためのものではありません。主張は事実と一致する範囲で使ってください。

## できること

| 項目 | 内容 |
|---|---|
| 買う理由の整理 | 誰の、どの面倒を減らし、買った後に何が変わるかを分ける |
| 型の選択 | 手を止める、価値を上げる、物語として読ませる、保存させる、行動させる型から選ぶ |
| 商品ページ化 | 見出し、対象、機能の結果翻訳、価格理由、不安への回答を整える |
| SNS告知化 | 短い本文、数字、対象、結果、画像構成、保存理由、リンク導線を作る |
| 事実確認 | 人気、実績、限定、セール、収入、効果の主張を一覧化して確認する |

## こんな時に使う

- 商品の機能はあるのに、買う理由が伝わらない
- 販売ページの見出しが、機能名だけになっている
- 価格の理由を、安さ以外で説明したい
- SNS告知が保存されず、販売リンクまで進まない
- 心理学の型を使いたいが、煽りや誇張にはしたくない

## インストール

対応するスキルインストーラーで追加できます。

```bash
npx skills add c-akubi/skills-sales-psychology-copy --list
npx skills add c-akubi/skills-sales-psychology-copy --skill sales-psychology-copy
```

GitHub CLIを使う場合:

```bash
gh skill install c-akubi/skills-sales-psychology-copy sales-psychology-copy
```

手動で使う場合は、このフォルダを、利用するエージェントのスキル配置先へコピーしてください。

- Claude Code: `.claude/skills/` または `~/.claude/skills/`
- Codex: `.agents/skills/` または `~/.agents/skills/`
- GitHub Copilot: `.github/skills/`、`.claude/skills/`、`.agents/skills/` のいずれか

## 使い方の例

```text
sales-psychology-copy で、このツールの販売ページ見出しとSNS告知を作って。
対象はSNS投稿を手作業でやっている個人開発者。
悩みは投稿作業に時間が取られること、結果は作る時間に戻せること。
価格理由、証拠、使う心理学の型、事実確認が必要な主張も分けて出して。
```

出力では、対象、悩み、結果、証拠、価格理由、使う心理学の型、見出し案、本文案、画像構成、注意点を分けて提示します。

## 設計方針

- 心理学の名前を見出しへ書かず、悩み、結果、証拠、行動として読める文にする
- 全ての型を詰め込まず、商品の核に合う3つから5つだけを選ぶ
- 人気、実績、限定、セール、収入、効果は、事実と一致するものだけを書く
- 機能は結果へ翻訳し、価格は現実の比較対象と一緒に置く
- 不安を煽る表現と、実際のリスク説明を分ける

## English summary

An agent skill for product planning and sales copy. It selects a small set of buying-psychology patterns, translates features into outcomes, explains price with real comparisons, and lists claims that need fact checking before publication.

## 出典について

作成にあたり、ボスねこ秘書（@icemilk007）のX投稿を着想のきっかけとして参照しました。本文と例文は本リポジトリ向けに独自に整理したものです。

- https://x.com/icemilk007/status/2137541125942690197

## ライセンス

MIT Licenseです。
