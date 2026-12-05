# Yohaku Design Skill — 余白デザイン

余白を主役にした、静かでやわらかな引き算のUIを作るための、AIエージェント向けスキルです。

> **芯：** 作り方は「足す」ではなく「引く」。塗り・枠・影・色を限界まで減らし、余白と文字の階層だけで美しく見せる。

## 発端

Androidアプリ「予定のこたえ」（見やすさ特化カレンダー）の v0.5.0 で、実在するカレンダーアプリの画面観察から読み取ったデザイン言語を適用し、実戦で検証しました。そのうえで、固有名・ロゴ・独自アイコンは再現せず、「言葉と数値だけで再現できる形」に言語化したものがこのスキルです。特定アプリの見た目の複製を目的としていません。

## スキルがすること

- デザインの性格を5条件で定義し、再現の成否を判定できるようにする
- 色を使ってよい要素を許可リストで固定し、「色は点だけ」を検証可能にする
- ライト／ダーク両対応の数値トークンを、単一の正本（`tokens.json`）から CSS・Jetpack Compose・Flutter・SwiftUI 用に生成する
- 文字 4.5:1、操作部品・点 3:1 のコントラストを自動検証する
- 汎用パーツ（リスト／フォーム／ボタン／ナビ／空・エラー・読み込み／ダイアログ／表）とカレンダー系パーツのレシピ
- アンチパターンと、自動／機械確認／人の目に分けた検証手順

## 構成

```
skills/yohaku-ui-design-skill/
├── SKILL.md                      本体（frontmatter つき）
├── skill.yaml                    登録情報
├── tokens/
│   ├── tokens.json               数値の唯一の正本
│   └── yohaku.css / YohakuTokens.kt / yohaku_tokens.dart / YohakuTokens.swift   生成物
└── scripts/yohaku_tokens.py      generate / check
```

## インストール

`skills/yohaku-ui-design-skill/` フォルダを、利用するエージェントのスキルディレクトリへそのままコピーしてください（`tokens/` と `scripts/` も含めます）。`SKILL.md` 冒頭の frontmatter が登録情報になります。

## 使い方

対象を指定して依頼します。

> `yohaku-ui-design-skill` を使って、この画面を余白デザインに寄せて。色は点だけにして。

> このカレンダー画面、箱と線が多すぎる。余白デザインの5条件で見直して。

> この設定画面をダーク対応の余白デザインにして。

## 開発

トークンを変えるときは `tokens.json` だけを編集し、生成と検証を実行します（Python 3 標準ライブラリのみ）。

```bash
python3 skills/yohaku-ui-design-skill/scripts/yohaku_tokens.py generate
```

```bash
python3 skills/yohaku-ui-design-skill/scripts/yohaku_tokens.py check
```

`check` は CI（GitHub Actions）でも実行されます。

## ライセンス

MIT
