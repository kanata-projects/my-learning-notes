# Webアプリの実装・UI・安全性：Route Handlers・Radix・Supabase・テスト

- 分野：科学技術／Web開発
- 作成日：2026-10-18
- 最終更新：2026-10-21
- 情報基準日：2026-10-18（バージョン・料金・製品仕様は変更され得る）
- 学習対象：基礎〜初級
- 完成度：Draft（会話内容から再構成。参考一次資料の全文再検証・実リポジトリ照合は未実施）

## この教材でわかること
Next.jsのサーバー処理とUI部品、DB定期ジョブ、認証・ボット対策、画像ストレージ、ユニットテストの関係を理解する。

## 1. Next.js Route Handlers

この教材はWeb開発の応用編です。先に、**ブラウザ**が画面を表示するソフトウェア、**サーバー**が要求を受けてデータや処理結果を返す側、**API**がプログラム同士で機能やデータを利用するための窓口・約束であることを確認してください。**Next.js**はReactを使ったWebアプリ開発の枠組み、**データベース（DB）**は投稿などの情報を整理して保存・検索する仕組みです。ここから、こうした基礎技術を組み合わせて安全な機能を作る方法へ進みます。

**Route Handler**はApp Routerで`app/api/topics/route.ts`などの`route.ts`に定義するHTTPエンドポイントの処理。GET/POSTなどのメソッドを受け付け、データやレスポンスを返す。

```ts
// app/api/topics/route.ts — 説明用
export async function GET() {
  return Response.json({ topics: [] });
}
```

例：ブラウザがPOSTでJSONを送る→サーバーのRoute Handlerがセッション確認・入力検証・権限チェック→DB操作→成功または失敗を返す。**Route Handler自体が自動で安全性を保証するわけではない**。実際のNext.jsにはServer Actions等の他方式もある。

APIは外部から機能を使うための約束で、Route HandlerはそのHTTP APIをNext.jsで実装する方法の一つ。ほかにもサーバー側処理の実装方法はある。

## 2. nullとundefined
**null**は意図的に「値なし」を表すJavaScript/JSONの値。**undefined**はJavaScriptで値が与えられていない・存在しない等を表す値で、JSONのデータ型には含まれない。`0`（数値ゼロ）、`false`（偽）、`""`（空文字）とは別。

```js
const profile = { avatar: null, count: 0, bio: "" };
console.log(profile.avatar === null); // true
```

SQLの`NULL`は未知／欠損を示す特殊なマーカーとして扱われ、`= NULL`ではなく`IS NULL`を用いる。JavaScriptのnullとSQLのNULLの比較規則は同じではない。

例えば`profileImage: null`はプロフィール画像を設定していない状態を意味する。数値0や空文字列はそれぞれ有効な値であり、未設定とは区別する。

## 3. shadcn/ui・Radix UI・ドロップダウン
**UI**は利用者とアプリをつなぐ操作画面。`shadcn/ui`はボタン・入力欄・メニューなどの編集可能なコンポーネントコードをプロジェクトに取り込む方式を提供する。**Radix UI**はメニュー、ダイアログなどのキーボード操作・フォーカス制御・アクセシビリティを助けるUIプリミティブ。shadcn/uiの全ての部品が常にRadix依存というわけではない（Base UIなど選択肢あり）。

**ドロップダウンメニュー**はボタン等を押すと操作項目を展開するUI（編集、通報、ログアウト等）。**セレクトボックス**はフォームの値を選ぶUI（学校、ゲーム等）。似た表示でも、操作を起動するか値を選択するかが違う。

ドロップダウンを自作すると開閉、外側クリック、Esc、方向キー、フォーカス移動、支援技術への意味付け等が必要。UIライブラリはこの複雑さを軽減する。

例えばプロフィール画面の「…」から編集・ログアウトなどの操作を選ぶのはドロップダウンメニュー、お題のカテゴリーを「学校」に設定するのはセレクトボックスである。Radix UIだけでも動作の土台は用意できるが、見た目は別途整える必要がある。

## 4. providerの複数の意味
**provider**は「提供元」という意味で文脈依存。
- **OAuth/Auth provider**：Googleログイン等の認可／認証機能の提供側。
- **Email provider**：メール配送事業者。
- **Cloud provider**：AWS等のクラウド事業者。
- **React Context Provider**：コンポーネントツリーへ値を供給する仕組みで企業ではない。

「Googleログイン」はブラウザ→Googleの認証画面・同意→アプリの認証サーバーが結果検証→アプリ側のログインセッションを発行という構成例。GoogleがアプリのDB権限を代行決定するわけではない。

同じproviderという語でも、Googleのようなサービス提供元と、Reactの`Context.Provider`のようにコンポーネントへ値を渡す機構とでは指す対象が異なる。

## 5. pg_cron（定期DBジョブ）
PostgreSQLの拡張機能`pg_cron`はスケジュールに従いSQLやDB関数を実行する。Supabase Cronにも関係する。

```sql
SELECT cron.schedule('daily-job', '0 0 * * *',
  $$SELECT refresh_statistics();$$);
```

架空の`refresh_statistics()`が毎日0時に実行される設定例。cron式の5欄は**分 時 日 月 曜日**で、`*`は全値に一致。スケジューラのタイムゾーンを確認する（当然にJSTとは限らない）。権限、重複実行、長時間ジョブ、失敗時の再試行、破壊的SQLは特に注意。

GitHub Actionsにも定期実行機能があるが、こちらはランナー上で汎用的な処理を動かす。pg_cronはDBのSQLを定期実行するため、実行場所・権限・用途が異なる。

## 6. HMACによる識別
**HMAC**（Hash-based Message Authentication Code）は、秘密鍵とメッセージから認証用の値（MAC）を生成する方式。原義はメッセージの改ざんや出所を検証するための仕組み。

例：レート制限のため接続元IPの生値の代わりに `HMAC(secretKey, normalizedIP)` を保存し、同じ鍵・同じ入力で同じ値が得られる性質を利用する。これは一般的な**仮名化／識別設計の一例**で「HMAC識別」という単一の標準仕様名ではない。秘密鍵が漏れれば再識別等のリスクが増す。鍵ローテーションをすると識別値は変わり得る。共有IP・IP変化・IPv6・プロキシにより一人一識別子とはならない。完全匿名化ではない。

同じ入力と秘密鍵からは同じ識別値を計算できるため、接続元の照合には使える。しかし共有IPやIP変更があるので、利用者本人を一意に証明する手段ではない。

## 7. CAPTCHA
CAPTCHAは人間と自動ボットを区別しようとする仕組み。画像選択型、チェック型、利用者の負担が少ないリスク判定方式等がある。新規登録・ログイン・フォーム投稿などの自動悪用を抑止するが、**突破可能性・アクセシビリティ・誤検知**があり、万能ではない。サーバー側でトークンを検証し、レート制限、認可、モデレーションも併用。Supabase Authでは特定のCAPTCHAプロバイダーと統合可能。

CAPTCHAで「人間であること」を完全に証明することはできない。突破や誤判定を想定し、サーバー側の検証やレート制限と併用する。

## 8. Supabase Storageのavatars bucket
**bucket**はオブジェクト／ファイルをまとめる保存単位。`avatars`はプロフィール画像等を置くバケット名としてよく使われるが、実際の名称・公開設定はアプリの構成次第。典型例：`avatars/user-001/photo.png`をStorageに保存し、DBにはユーザーIDとファイルパスを記録する。

公開バケットは読取URLを知る利用者にアクセスを許し得るが、**書込まで全員に許すわけではない**。非公開バケットでは認証や署名付きURL等の仕組みでアクセス制御する。ファイル形式・サイズ・所有者認可、削除時の参照整合性、危険なファイルのアップロード対策を検討する。

DBのテーブルがユーザー情報を行・列で管理するのに対し、Storageのバケットは画像ファイル本体を格納する。公開バケットでも画像の変更・削除には別の権限制御が必要である。

## 9. 単体テスト（unit）・pgTAP・Mailpit
**ユニットテスト**は小さな関数や構成単位を対象とするテスト（例：`add(2,3)===5`）。**pgTAP**はPostgreSQL用のテストフレームワークで、テーブル、制約、関数、権限、RLSなどをテストできる。Supabase CLIの`supabase test db`でDBテストを実行する構成がある。

例：別ユーザーの非公開投稿を取得できないことを、ロール・認証コンテキストを適切に模擬してpgTAPで確認する。単にテーブル存在確認に成功してもRLSが安全とは限らない。

**Mailpit**はメール送信機能をローカルでテストするためのSMTP受信ツールで、テストメールの件名・本文・リンクをWeb UIで確認する。Supabaseローカル環境ではMailpitが使われる構成がある。本番のユーザーへメールを配送するサービスとは別物。

テスト対象を分ける：単体テストは個別関数、DBテストはスキーマ/RLS、統合テストはAPIからDBまで、E2Eはブラウザで実際の画面操作。GitHub ActionsによるCIでこれらを自動実行できるが、CIの成功は全リスクの消滅ではない。

unitはテスト対象の細かさ、pgTAPはDB検証用のツール、Mailpitはテストメールを確認するツールという違いがある。Mailpitで受信できても本番SMTPサービスで配信できるとは限らないため、実配送は別途確認する。

## 10. Webアプリの一連の動作（架空例）
1. Reactとshadcn/uiで入力フォームを表示。
2. 投稿時にHTTP POSTでJSONをNext.js Route Handlerへ送信。
3. 入力を実行時検証し、Supabase Authのセッション・権限をチェック。
4. DBのRLS等が許可する場合に投稿を保存し、JSONで成功を返す。
5. プロフィール写真はStorageのavatarsバケットに保存（公開・非公開に応じて制御）。
6. Bot操作を減らすためCAPTCHAとDB側の制限を併用。
7. pg_cronで定期的な集計処理を実行し、pgTAP・Mailpit・CIで各種動作を検査。

実際の「回答します」の最新コードがこの全ての技術を採用するという意味ではない。利用の有無・方式・設定は個別に調べる。

## 11. 演習問題と解説
1. Route Handlerは画面部品か？ → 主にHTTP要求に応答するサーバー側の処理。
2. `null`は`0`と同じか？ → 異なる。
3. shadcn/uiとRadixは同一物か？ → いいえ。前者はUI部品の実装導入、後者は動作プリミティブ等。
4. HMAC値は完全匿名か？ → いいえ。条件次第で照合・再識別できる。
5. 公開バケットなら誰でもアップロード可？ → いいえ。読み取りと書き込みは異なる権限。
6. Mailpitで受信できたら本番配送も保証される？ → いいえ。
7. providerは常にGoogleなどの会社？ → いいえ。React Contextのような意味もある。

## 関連教材
- [JavaScript・Next.js](javascript-typescript-react-nextjs.md)
- [Web・DB・Docker](web-security-database-docker.md)
- [開発環境とCI](development-environments-ci-tools.md)
- [通信・SMTP・CDN](internet-protocols-email-cdn.md)

## 参考資料
- Next.js, Route Handlers, https://nextjs.org/docs/app/getting-started/route-handlers
- shadcn/ui, https://ui.shadcn.com/docs
- Radix UI, https://www.radix-ui.com/primitives
- PostgreSQL pg_cron, https://github.com/citusdata/pg_cron
- RFC 2104, HMAC, https://www.rfc-editor.org/rfc/rfc2104
- Supabase Storage, https://supabase.com/docs/guides/storage
- Supabase DB testing, https://supabase.com/docs/guides/local-development/testing/overview
- Mailpit, https://mailpit.axllent.org/
- Supabase CAPTCHA, https://supabase.com/docs/guides/auth/auth-captcha
- 注：公式参照先として掲示。今回の保存作業で現行版の詳細本文までは再検証していない。

## 改訂履歴
- 2026-10-21：再保存の差分照合に基づき、繰り返されていた説明を関連段落に統合。具体例・理由・注意点を維持しつつ文章の重複を整理。外部資料の新規照合なし。
- 2026-10-20：冒頭の学習順を点検し、説明に必要な基本用語・具体例を使用前に導入。既存の章・主張は維持（外部資料の追加検証なし）。
- 2026-10-20：最新の本文統合ルールを適用。疑問見出しから独立した説明を本文段落へ組み込み、追加質問で補った理由・例・対比を維持。専門用語の意味を文脈内で説明する方針に調整（新たな一次資料検証は未実施）。
- 2026-10-20：更新された疑問中心の保存ルールを適用。会話で生まれた疑問・再質問・反論と答えを関連する章の直後に補強（既存説明は維持、追加記述は公式一次資料の再検証未実施）。
- 2026-10-18：Route Handlers、null、shadcn/ui・Radix・ドロップダウン、provider、pg_cron、HMAC、CAPTCHA、Storage、pgTAP、Mailpitを教材化（出典最新本文・実装未確認）。
