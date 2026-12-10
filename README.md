# tsurugi-skills

[剣-TSURUGI-](https://tsurugi.marketing) を AI から使うためのプラグイン／スキル集です。Tsurugi のリモート MCP サーバー（`https://tsurugi.marketing/mcp`）と連携し、実績ポートフォリオの作成・公開・非公開・削除、公開される受注者プロフィールの登録・更新、案件の作成・下書き削除・公開・募集終了・再公開、案件検索と応募の送信・取り下げ・承認・却下、案件会話でのメッセージ送信を行えます。

Claude Code・Codex・Claude アプリ（claude.ai／Claude Desktop）で使えます。

> **English summary**: Skills for connecting AI assistants to the **TSURUGI** (`https://tsurugi.marketing/mcp`) remote MCP server. Its tools can read/search records, create/update drafts, **publish/unpublish** track records and orders, **publish/update** service provider profiles, **send** order messages and submit/withdraw/accept/reject order applications, and **permanently delete** track records and draft orders. See [Overview (English)](#overview-english) below for full tool capabilities.

## MCP サーバーでできること（公開・送信・削除を含む）

Tsurugi MCP サーバー（`https://tsurugi.marketing/mcp`）は、OAuth 認証に使用した Web セッションで選択中の個人または企業アカウントとして、以下の操作を行うツールを提供します。

### 1. 閲覧・検索・下書き作成・文章チェック

- 公開実績・公開案件・タグ・業界・支援領域の検索と取得
- 選択中のアカウントの実績・案件・応募・受注者プロフィール・案件会話・未読数の取得、操作アカウントと権限の確認
- 記入ガイドの取得と文章チェック、実績や案件の下書き作成・編集、タグ作成、案件会話の既読化

### 2. 公開・公開状態の変更

- **実績の公開・非公開化**: `publish_track_record` で実績を公開し、`unpublish_track_record` で公開済み実績を下書きに戻します。`update_track_record` で公開中の内容や公開範囲（一般公開・会員限定など）を更新できます。
- **案件の公開・募集終了・再公開**: `publish_order` で下書き案件を公開して応募を受け付け、`close_order` で募集を終了し、`republish_order` で再公開します。
- **受注者プロフィールの公開・更新**: `create_service_provider_profile`・`update_service_provider_profile` で、発注者に表示される受注者プロフィールを登録・更新します（下書きはなく保存すると公開されます）。

### 3. 送信・相手への操作

- **案件メッセージの送信**: `send_order_message` で発注者または応募者との案件会話にメッセージを送信します。送信したメッセージは相手に届き、取り消せません。
- **案件への応募送信・取り下げ**: `apply_to_order` で公開中の案件へ応募を送信し（発注者の応募一覧と案件会話に表示されます）、`withdraw_order_application` で応募を取り下げます。取り下げ後に同じ案件へ再応募することはできません。
- **応募の承認・却下**: `accept_order_application` で応募を承認し、`reject_order_application` で却下します。承認すると案件は募集終了になり、他の応募中の応募はすべて却下されます。いずれも取り消せません。

### 4. 削除

- **実績の完全削除**: `delete_track_record` で選択中のアカウントの実績（下書き・公開済みを問わず）を完全に削除します。元に戻せません（アップロード済みの画像ファイルは削除されません）。
- **案件の下書きの完全削除**: `delete_order` で選択中のアカウントの下書き案件を完全に削除します。元に戻せません（公開中・募集終了の案件は削除できません）。

### 5. 含まれない操作（支払い・アクセス権の変更）

- **支払い・決済ツールはありません**: 契約条件の合意や支払いは当事者間で別途行います。
- **アクセス権・アカウント権限の変更ツールはありません**: ユーザーのロール付与、企業メンバーの招待・権限変更、アカウント設定や認証情報の変更は MCP からは行えません。

## スキル一覧

| スキル | できること |
|---|---|
| `tsurugi-mcp` | Tsurugi MCP への接続と、公開・送信・削除を含む操作時の共通ルール |
| `tsurugi-track-record` | 実績（ポートフォリオ記事）の作成・改善・**公開・非公開（下書き戻し）・完全削除** |
| `tsurugi-provider-profile` | 公開される受注者プロフィールの**登録・更新**（応募要件の整備） |
| `tsurugi-order-application` | 案件検索、**応募の送信・取り下げ**、応募後の**提案メッセージ送信** |
| `tsurugi-messages` | 案件メッセージの未読確認・閲覧・既読化、返信案の作成と**メッセージ送信** |
| `tsurugi-order-posting` | 発注案件の作成・編集・**下書きの完全削除・公開・募集終了・再公開** |
| `tsurugi-applicant-selection` | 届いた応募の確認・比較、**確認メッセージの送信**、**応募の承認・却下** |

## 使い始める

1. Tsurugi のアカウントを用意する
2. AI に Tsurugi の MCP サーバー（`https://tsurugi.marketing/mcp`）をつなぐ
3. スキルを入れる

詳しい接続手順は [skills/tsurugi-mcp/references/connect.md](skills/tsurugi-mcp/references/connect.md) にあります。

### Claude Code

MCP をつなぐ:

```bash
claude mcp add --transport http --scope user tsurugi https://tsurugi.marketing/mcp
```

Claude Code を起動して `/mcp` から `tsurugi` にログインします。

スキルを入れる（Claude Code 2.1.275 以降）:

```
/plugin install tsurugi --marketplace ficilcom/tsurugi-skills
```

それより前のバージョン:

```
/plugin marketplace add ficilcom/tsurugi-skills
/plugin install tsurugi@tsurugi-skills
```

スキルは話しかけるだけで自動で使われます。明示的に呼ぶときは `/tsurugi:tsurugi-track-record` のように指定します。

### Codex

MCP をつなぐ:

```bash
codex mcp add tsurugi --url https://tsurugi.marketing/mcp
codex mcp login tsurugi
```

スキルを入れる（`~/.agents/skills/` に置く）:

```bash
git clone https://github.com/ficilcom/tsurugi-skills.git
mkdir -p ~/.agents/skills
cp -R tsurugi-skills/skills/tsurugi-* ~/.agents/skills/
```

更新するときは `git pull` のあとに同じコピーをやり直します。

### Claude アプリ（claude.ai・Claude Desktop）

MCP をつなぐ: 「Customize」→「Connectors」→「Add custom connector」で URL に `https://tsurugi.marketing/mcp` を入力し、Tsurugi にログインします。

スキルを入れる:

1. [最新のリリース](https://github.com/ficilcom/tsurugi-skills/releases/latest) から、各スキルの ZIP（例: `tsurugi-track-record.zip`）をダウンロードする
2. 「Customize」→「Skills」→「+」→「Upload a skill」で ZIP を 1 つずつアップロードし、オンにする

スキルを使うには、設定で「Code execution and file creation」をオンにしておく必要があります。

## 話しかけ方の例

- 「この前のリスティング広告の改善事例を、Tsurugi の実績にしたい」
- 「Tsurugi の実績を見直して、足りないところを教えて」
- 「Tsurugi の受注者プロフィールを、応募できる状態にして」
- 「Tsurugi で BtoB の広告運用の案件を探して」
- 「Tsurugi の未読メッセージを確認して」
- 「SNS 広告の運用をお願いできるパートナーを、Tsurugi で募集したい」
- 「Tsurugi の案件に来た応募者を比べて」

## 安心して使うために

- 公開・非公開・応募の送信・取り下げ・承認・却下・メッセージ送信・完全削除の前に、AI は必ず内容と影響を見せて明示的な確認を求めます。
- MCP の操作は、OAuth 連携に使用した Web セッションで選択中の個人または企業アカウントの名義で実行されます。画像・PDF のアップロードやアカウント権限の変更は Web の画面で行います。
- Tsurugi 側の対応状況によって MCP から使えない操作があるときは、AI が Web の画面を案内します。

## Overview (English)

`tsurugi-skills` is a plugin and skill collection for [TSURUGI](https://tsurugi.marketing) (`https://tsurugi.marketing/mcp`), a Japanese B2B marketing portfolio and order-matching platform.

### What the TSURUGI MCP Server Can Do

When authenticated via OAuth, the TSURUGI MCP server acts on behalf of the personal or enterprise account selected in the connected web session and provides tools for:

- **Read, search, draft, and validate**: Search published track records and orders, list tags/industries/support types, inspect your own track records, orders, applications, provider profile, and conversations (including unread counts), get writing guides, validate draft content, create/edit drafts, create tags, and mark conversations as read.
- **Publish and change publication status**:
  - **Publish / unpublish track records** (`publish_track_record`, `unpublish_track_record`) and update track record content and visibility (`update_track_record`).
  - **Publish, close, and republish orders** (`publish_order`, `close_order`, `republish_order`).
  - **Publish and update your service provider profile** (`create_service_provider_profile`, `update_service_provider_profile`), which is immediately visible to requesters.
- **Send messages and submit or decide applications**:
  - **Send messages** (`send_order_message`) in order conversations. Sent messages are delivered to the other party and cannot be undone.
  - **Submit or withdraw order applications** (`apply_to_order`, `withdraw_order_application`). Applying creates a conversation visible to the requester; withdrawing is permanent and you cannot re-apply to the same order.
  - **Accept or reject applications** (`accept_order_application`, `reject_order_application`) as a requester. Accepting closes the order and automatically rejects all other pending applications; both actions are irreversible.
- **Permanently delete**:
  - **Delete track records** (`delete_track_record`): Permanently deletes a draft or published track record. This cannot be undone (uploaded image files are not deleted).
  - **Delete draft orders** (`delete_order`): Permanently deletes a draft order. This cannot be undone (published or closed orders cannot be deleted).
- **Not supported (no payment or access-control tools)**:
  - The server does **not** include any tools for **payments or billing**.
  - The server does **not** include any tools for **changing account permissions, roles, team membership, or access controls**.

All skills instruct the AI to show the exact content and impact and require explicit user confirmation before publishing, sending, withdrawing, accepting/rejecting, or permanently deleting anything.

## 開発者向け

```
.claude-plugin/      # Claude Code のマーケットプレイス定義とプラグイン定義
skills/<name>/       # スキル本体（SKILL.md と参照資料）
template/SKILL.md    # 新しいスキルの雛形
scripts/             # Claude アプリ用の ZIP 作成
```

スキルの追加・変更のルールは [.claude/CLAUDE.md](.claude/CLAUDE.md) を参照してください。`v*` のタグを push すると、各スキルの ZIP を添付したリリースが作られます。

## ライセンス

[Apache License 2.0](LICENSE)
