# CLAUDE.md

Claude Code の mod（function hooks プラグイン）を複数作って公開するモノレポ。
リポジトリ自体が marketplace（`.claude-plugin/marketplace.json`）で、各 mod は `mods/<mod-name>/` に置く。

## 最初に必ずやること

- mod を作る・直す・デバッグする前に **`plugin-authoring` スキルを読み込む**（Skill ツール）。
  作り方・API・型定義の場所はスキルが毎回教えてくれる。記憶で書かない。
- API の正はスキル同梱の `types/claude-code.d.ts`（約14,000行）。イベント名や `$` のメソッドは grep で確認する。
  パスはセッションごとに変わるので固定で書かない。

## モノレポ運用ルール

- **mod の正は `mods/<mod-name>/`**。スキルの手順だと `~/.claude/dev-mods/<session-id>/` に書かれるが、
  そこで作った場合は `.claude-plugin/types/` を除いてこちらへコピーする。
- mod を追加したら `marketplace.json` の `plugins` に `{ "name": "<mod-name>", "source": "./mods/<mod-name>" }` を追加し、
  README に利用者向けのインストール手順を追記する。mod 内には `package.json` と `tsconfig.json` も置く（下記）。
- mod はそれぞれ独立。**mod の外（`../` や他の mod）のファイルは import しない**（インストールは mod フォルダ単位）。
- 共通処理は、小さければ各 mod にコピー。大きければ「ライブラリ mod」にして、利用側の `plugin.json` の
  `dependencies` に列挙する（詳細はスキルの reference.md）。
- バージョンは mod ごとに `plugin.json` の `version` で管理する。

## TypeScript

- mod は TypeScript（`.ts` / `.tsx`）で書く。**ビルド不要**（エンジンが直接読む）。tsc は型チェック専用。
- ルートの `package.json` は開発用ツール（TypeScript 7 系）のためだけにある。mod には同梱されない。
  mod 内で npm パッケージは使えない（import できるのは mod 自身のファイルと `claude-code` の型だけ）。
- 型定義はエンジンが mod 読み込み時に `<mod>/.claude-plugin/types/` へ自動生成する（編集・コミットしない）。
- mod ごとの `tsconfig.json` はこれを使う（スキルの型定義ヘッダーにあるもの）:

```json
{
  "compilerOptions": {
    "target": "es2023",
    "lib": ["es2023"],
    "types": [],
    "module": "esnext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noEmit": true,
    "skipLibCheck": true,
    "jsx": "react",
    "jsxFactory": "h",
    "jsxFragmentFactory": "Fragment"
  },
  "include": [".claude-plugin/types", "hooks", "types", "tests"]
}
```

- `.claude-plugin/types/` は一度ロードするまで存在しない。初回ロード前に型チェックする場合は、
  `.claude-plugin/types` の代わりにスキル同梱の `types/claude-code.d.ts` を include した tsconfig を
  **mod フォルダの外**（scratchpad など）に置いて `bunx tsc -p <その場所>` する。

## 開発コマンド

パッケージマネージャは **bun**（npm / npx は使わない）。

bun ワークスペース（`workspaces: ["mods/*"]`）で各 mod のスクリプトを一括実行する。

```bash
bun install                                  # 初回のみ
bun run check                                # 全 mod に validate → typecheck → test
bun run typecheck                            # 全 mod を型チェック（validate / test も同様）
bun run --filter <mod-name> typecheck        # 1つの mod だけ
```

- 各 mod に `package.json` を置く（`name` は `plugin.json` と同じ）:

```json
{
  "name": "<mod-name>",
  "private": true,
  "scripts": {
    "validate": "claude plugin validate .",
    "typecheck": "tsc -p .",
    "test": "claude plugin test ."
  }
}
```

- `test` はテストファイル（`*.test.ts(x)`）がある mod にだけ書く（無いと `claude plugin test` が失敗する。ルートは `--if-present` で飛ばす）。
- **`bun test` ではなく `bun run test`**。`bun test` は bun 自身のテストランナーが動いてしまう。
- 動作確認: `claude --plugin-dir mods/<mod-name>`（保存で自動リロード、`--debug` でフック失敗の詳細）。
  ローカル marketplace として入れる場合は `claude plugin marketplace add <このリポジトリ>` → install、以降は編集 → `/reload-plugins`。

## 公開

- 利用者向けの説明・インストール手順は README に書く（CLAUDE.md には書かない）。
- push 前に `mcp__plugin-authoring__scan_secrets` で秘密情報スキャンを行う（手順はスキルの reference.md「Sharing a mod」）。

## 注意事項

- `.env` には秘密情報（`.sigil` によると `GH_TOKEN`）が入っている。**読まない・表示しない・コミットしない**（`.gitignore` 済み）。
- コミットはユーザーに頼まれたときだけ。

## コミットの手順(sigil)

コンテナの `.git` は読み取り専用で、`git commit` / `add` / `push` / `switch -c` は失敗する。回避しない(`.git` の書き換え、別の場所への clone、設定の変更はしない)。ブランチの作成・確認・push は利用者がホストで行う。

1. リポジトリ最上位の `.sigil-commit` にコミットメッセージを書く(1 行目は件名、空行、本文。タブと改行以外の制御文字や、向きを変える特殊文字は入れない。`#` で始まる行もそのままメッセージになる)
2. 利用者にホストで `sigil commit` を実行してもらう。一部だけなら `sigil commit -- <path>...`
3. 利用者の確認と push が終わるまで待つ

`.sigil-commit` と `.sigil`(利用者の sigil 設定。`apps/web/.sigil` などで env を渡す)は `.gitignore` 済み。

## コミットメッセージ

- 日本語で記述
- タイトルは50文字以内
- 変更の目的と期待される影響を含める
- `\n` ではなく通常の改行を使用
- 必要に応じて主な変更点・機能追加を記載

## プルリクエスト

- 明示的に指示があるまで PR は作成しない
- `gh` コマンドで PR 作成（利用者がホストでブランチを push した後）
- PR の説明に含めるセクション:
  - **概要：** - 目的と背景
  - **対象 mod：** - mod 名と `version` の変更（例: `foo` 0.1.0 → 0.2.0）
  - **変更内容：** - 具体的な修正内容。ツール呼び出しのブロック・書換や `$.fs` / `$.process` / `$.model` を新たに使う場合はそれも書く
  - **テスト結果：** - `bun run check` の結果と、`claude --plugin-dir` での実機確認の有無
  - **チェックリスト：**
    - [ ] `plugin.json` の `version` を上げた
    - [ ] 新規 mod なら `marketplace.json` と README に追記した
    - [ ] `$.store` に保存する値の形を変えたなら、古い値の扱いを書いた
    - [ ] push 前に秘密情報スキャン（`scan_secrets`）をした
- ブランチ名が `feature/fro-<n>` の場合は、概要に Linear issue（FRO-<n>）のリンクを記載
