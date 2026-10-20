# Webアプリの裏側：API・認証・データベース・Docker

- 分野：科学技術／Web開発
- 作成日：2026-10-16
- 最終更新：2026-10-20
- 情報基準日：2026-10-16
- 学習対象：基礎〜初級
- 完成度：Draft（重要な設計原理・公式文書を一部検証。実システムの個別実装は未検証）

## この教材でわかること
ブラウザSDK・RPC、Cookie・Session・JWT・トークン、入力検証Zod、DBトランザクション・Rollback、Migration、Dockerの働きを、ログインから投稿までの一連の処理として説明できる。

## 目次
1. [SDK・API・RPC](#1-sdkapirpc)
2. [Cookie・Session・JWTとトークン](#2-cookiesessionjwtとトークン)
3. [入力検証とZod](#3-入力検証とzod)
4. [トランザクションとRollback](#4-トランザクションとrollback)
5. [Migrationとスキーマ](#5-migrationとスキーマ)
6. [Dockerとコンテナ](#6-dockerとコンテナ)
7. [統合ケーススタディ](#7-統合ケーススタディ)
8. [演習問題](#8-演習問題)

### 疑問：RPCは普通の関数とどう違う？
JavaScriptの`add(10,20)`のようなローカル関数は通常その実行環境内で動く。RPCは**別のサーバー・データベースにある処理を通信して呼び出す**。Supabaseの`rpc()`はデータベースの関数を呼ぶ例。RPCはソフトの名前ではなく呼び出し**方式**、関数を動かすサーバーソフトは別物。通信失敗・認証・権限・タイムアウト等に注意。

### 疑問：ブラウザSDKがあればAPIは不要？
いいえ。SDKはAPIへアクセスする面倒なコードを隠して便利な関数を提供することが多く、**SDKの裏でAPI通信が行われる**。ブラウザに配布されるコードは利用者にも見えるため、管理者用キーを含めてはならない。

## 1. SDK・API・RPC
APIはソフトウェア間の操作・通信の契約。SDKはそのAPI等を使いやすくするライブラリ・道具・ドキュメントの集合。**ブラウザSDK**はブラウザ上のコードから外部サービスのAPI等を扱うキット。公開されるクライアント側コードに管理者用秘密鍵を埋め込んではならない。
RPC（Remote Procedure Call）は離れたサーバー・DB上の処理を関数のように呼び出す方式で、APIの実現方式の一つ。Supabaseの`supabase.rpc("get_like_count",{topic_id:123})`は、DBに存在する（例示上の）PostgreSQL関数を呼ぶ例。関数名は架空であり標準搭載ではない。RPCというだけで安全・トランザクション化されるわけではない。権限やSQL関数の実装に注意。

### 疑問：ログインしたままでいられるのはなぜ？ Session・JWT・Cookieは同じもの？
**同じではない。** Cookieはブラウザに情報を保存・送信させる仕組み、Sessionはログインなどの継続状態、JWTは署名付きトークンの形式、Tokenは認証情報等を表すデータの総称。HTTPは原則として前の要求を自動的に覚えないため、Cookie内のセッション識別子やアクセストークン等を次の要求で提示する仕組みが必要。

**セッションID方式の模式例**：ログイン→サーバーがセッション`abc123`を作る→Cookieに`session_id=abc123`を保存→次回ブラウザがCookieを送る→サーバーが対応状態を照会。**JWT方式の模式例**：認証サーバーがJWTアクセストークンを発行→API呼出し時に提示→サーバーが署名・期限等を検証する。Cookieを使わずに保存・送信する設計もあり、JWTをCookieに保持する場合もある。

### 疑問：トークンはプログラム？ どうして本人だと分かるの？
認証トークンは**データ**。それを発行・署名検証・期限確認する部分が**プログラム**。所有しているだけで無条件に全操作が許可されるわけではなく、現在のアカウント状態、RLS、操作権限も重要。JWTのPayloadは一般に読めるため、秘密情報を入れない。

### 疑問：JWTに期限があるなら、毎回ログインし直すの？
短い有効期間のAccess Tokenが切れても、利用可能なRefresh Tokenを使って更新できる場合がある。Access Tokenの期限切れとSessionの終了は同義ではない。Refresh Tokenも盗難対策や失効管理が必要。

### 疑問：AIの「トークン」も同じ？
いいえ。LLMのトークンはテキスト等をモデルが処理する単位。認証トークンはアクセス時に提示するデータ。同じ語でも分野によって意味が違う。

## 2. Cookie・Session・JWTとトークン
**HTTPは基本的に個別の要求間の利用者状態を自動記憶しない**ため、継続的な認証のための仕組みを設ける。
- **Cookie**：ブラウザがドメイン、パス、有効期限等の条件に従い保存・HTTP送信する小さなデータ。`Set-Cookie`でサーバーが設定可能。
- **Session**：一連の利用（ログイン中など）の継続状態。サーバー側にセッションIDを対応づける方式も、トークンを利用する方式もある。
- **Token**：認証情報・権限などを表すデータ／文字列。プログラムではない。盗難時は不正利用され得るため保護が必要。
- **JWT (JSON Web Token)**：トークンの形式。署名付きJWTは典型的に`header.payload.signature`。有効期限`exp`、主体`sub`などのクレームを載せられる。署名は改ざん検知・出所の検証を支援するが、Payloadを秘匿する暗号化と同じではない。
- **Access Token**：API利用時に提示する短命の認証用トークン。
- **Refresh Token**：新しいアクセストークンを得るためのもの。実装により保存場所、更新・失効の仕組みが異なる。
- **AIのトークン**：テキスト等をモデルが処理する単位であり、認証トークンとは別の意味。

例：
```text
ログイン→認証サーバーが本人確認
→アクセストークン等を発行
→ブラウザ・アプリが安全な方法で保持
→APIへ送信（Authorizationヘッダー等）
→サーバーが署名・期限・権限・失効状況等を確認
→必要ならRefresh Tokenで更新
```
Cookieに保存しても、Cookieそのものが認証を判断するわけではない。Cookieが直接DBに送られるとも限らない。`HttpOnly`（JavaScript読取制限）、`Secure`（HTTPS限定）、`SameSite`（クロスサイト送信の制御）、`Max-Age`等を適切に設定する。これらだけではCSRF対策・XSS対策・サーバー側認可の代替にならない。JWTが有効でもアカウント停止などを別途確認する必要がある。Supabase AuthはJWTアクセストークン等を用い、RLSによる行単位の認可とも連携する。

### 疑問：TypeScriptで型を書いたのに、なぜZodの入力検証が必要？
TypeScriptの型は通常ビルド時に消え、**実際に送られてきたJSONがその型に合っているか保証しない**。Zodは実行中に値を検証するライブラリ。たとえばタイトルは文字列で1〜100字というルールを`z.string().min(1).max(100)`で表せる。ユーザーはブラウザ側の検証を迂回できるので、サーバーでもチェックする。Zodが自動で認証や権限管理まで実施するわけではない。

## 3. 入力検証とZod
入力検証は「入力値が決めた型・長さ・形式・業務ルールを満たすか」の確認。ZodはTypeScript/JavaScriptの実行時データ検証ライブラリ。
```ts
import { z } from "zod";
const schema = z.object({
  title: z.string().trim().min(1).max(100)
});
const result = schema.safeParse({ title: "学校の思い出は？" });
if (!result.success) { /* エラー表示 */ }
```
ブラウザ上の検証はユーザー体験向上に役立つが容易に迂回できる。サーバー側でも検証し、認証・認可・DB制約を併用する。**TypeScriptの型だけでは実行時データを検証できない。** なお「alt」はHTML画像属性なら代替テキスト、UMLシーケンス図ならAlternative（条件分岐）で、Zodとは別の用語。

### 疑問：なぜトランザクションが必要？ エラーになったら一部だけ保存されない？
口座Aから3,000円引き、Bに3,000円加える2操作のうち、片方しか確定されなければお金が合わなくなる。トランザクションで`BEGIN`から`COMMIT`までを一単位にし、未確定の段階で失敗すれば`ROLLBACK`で取り消せる。**Rollbackはすでに別途確定した変更を無条件に巻き戻す魔法ではない**。安全な送金実装には残高不足・同時実行への対策も必要。

### 疑問：RPCで処理をまとめることとトランザクションは一緒？
**違う。** RPCは遠隔の関数の**呼び出し方法**、トランザクションはDB変更を**確定する単位**。RPCで呼び出したDB関数の中で複数の処理をまとめられる場合はあるが、RPCだから自動的に外部サービス全体まで原子的になるわけではない。

## 4. トランザクションとRollback
**Transaction**は複数のDB操作を一つのまとまりとして扱い、成功なら`COMMIT`、失敗なら`ROLLBACK`する。典型例は口座間の振込：
```sql
BEGIN;
UPDATE accounts SET balance=balance-3000 WHERE id=1;
UPDATE accounts SET balance=balance+3000 WHERE id=2;
COMMIT;
-- 必要ならCOMMIT前にROLLBACK;
```
この例は残高検証・同時実行制御を省略。送金に失敗した場合片方だけ変更されては困るので、両更新をまとめる。ACID＝Atomicity（原子性）、Consistency（一貫性）、Isolation（分離性）、Durability（永続性）。実際の原子性は適切な制約や処理設計と組み合わせる。PostgreSQL関数は通常、呼び出し文が属するトランザクション内で実行され、RPCで処理をまとめる設計も可能。ただしネットワーク上の複数外部サービスまで単一DBトランザクションで保証できるわけではない。

**Rollback**は未確定トランザクションの変更を取り消す。既に確定した別の取引を自由に巻き戻すわけではない。デプロイやMigrationの「ロールバック」という語は、前バージョンへ戻す運用作業を指すこともあるため区別する。

### 疑問：「migration」って何だっけ？ GitHubへ保存したらDBも変わる？
Migrationはテーブル・列・制約・RLS等の**DB構造や設定の変更手順と、その適用**。例えば`ALTER TABLE profiles ADD COLUMN avatar_url TEXT;`をSQLファイルに書く。GitHubにコミットするのは変更手順を記録しただけであり、通常はローカル・Alpha・本番の各DBへ別途適用が必要。列の削除やデータ変換は元に戻せない場合があるので、トランザクションのRollbackと「適用済みMigrationを元に戻す作業」は区別する。

## 5. Migrationとスキーマ
データベースの**スキーマ**はテーブル・列・型・制約・権限等の構造。**Migration**は変更手順をSQLファイル等で記録し順番に適用すること。例：
```sql
ALTER TABLE profiles ADD COLUMN avatar_url TEXT;
```
`supabase/migrations/20261016090000_add_avatar_url.sql`のように保存できる。GitHubへのコミットと実際のDBへの適用は別。ローカル、テスト、Alpha、本番などへの適用を個別に検討する。列削除など不可逆的変更では、単純なRollbackではデータを戻せない。既存データ保護、バックアップ、互換性確認、対象環境の明示が必要。

### 疑問：Dockerってソフトのバージョンや設定が違っても動かすため？
**大きな目的の一つはそう。** ただし「どんな古い環境でも無理やり実行する技術」ではなく、コンテナ内に必要なバージョン・依存ライブラリ・設定をそろえて**環境を再現する技術**。Imageはひな型、Containerはそこから作る実行環境、Docker DesktopはWindows等から操作するアプリ、Composeは複数コンテナの管理方法。

### 疑問：じゃあ自分のパソコンの設定やバージョンを合わせればDockerは必要ない？
**必要ない場合もある。** Next.jsだけならNode.js等を直接インストールして動かすこともできる。しかし複数アプリが異なるNodeバージョンを要求すると、切替・依存管理が増える。DockerならアプリA用のNode 20環境とアプリB用のNode 22環境を分けて共存させやすく、DB等もまとめて起動しやすい。Dockerがない場合でもバージョン管理ツールで対応可能。

### 疑問：だったらDockerを使う決定的な理由は？
単なるバージョン合わせ**だけでなく**、依存関係・サービスをまとめた**環境の分離、再現、配布、起動停止、複数コンテナ管理**ができること。ローカルSupabaseの標準的な利用で有用だが、全アプリで必須とは限らない。Dockerコンテナは完全な別PC・別OSではなく、基本的にホスト側カーネルを共有する。OS・CPUの違いをすべて吸収できるわけではない。

## 6. Dockerとコンテナ
**Docker**はアプリケーションと実行環境をコンテナとして構築・配布・実行する技術。**Image**はひな型、**Container**はその実行インスタンス。**Docker Desktop**は主にWindows/macOS等でDockerを使うためのアプリ、**Docker Compose**は複数コンテナの構成管理ツール。

例：アプリAはNode.js 20、アプリBはNode.js 22が必要でも、それぞれのイメージ・コンテナで共存しやすい。パソコン本体のバージョンを手作業で合わせればDockerなしでも動作し得るし、バージョン管理ツールで共存させる方法もある。Dockerの価値はバージョン合わせ**だけではなく**、依存関係・環境設定の再現性、プロセス・ファイル・ネットワークの分離、複数サービスの運用。すべてのOS差・CPU差が解決されるわけではなく、コンテナは通常ホストのカーネルを共有する。WindowsでLinuxコンテナを動かす際にはWSL 2等が関与する。

ローカルSupabaseの標準CLIワークフロー`supabase start`はDocker互換のコンテナランタイムを利用する。2026年10月のSupabase文書には実験的なネイティブランタイムもあるため、**「Supabaseローカル＝全環境でDocker以外の方法は絶対ない」とは言わない**。本番のSupabaseは別環境で、ローカルMigrationの適用が自動的に本番を変更するわけではない。

## 7. 統合ケーススタディ
説明用「お題投稿アプリ」の流れ：
1. ブラウザでReactの入力フォームを表示し、イベント処理で入力値を取得。
2. Zodで形式を検証（サーバーでも再検証）。
3. Cookie/セッション/アクセストークンを用いて認証情報を送信。
4. サーバーとDBで「本人か」「投稿権限があるか」を検証（RLSも関係する）。
5. RPCまたは別のAPI呼び出しによってDBに保存する。関連する複数変更ならトランザクションと制約を使う。
6. 成功ならお題IDを返し画面を遷移、失敗ならエラーを表示。シーケンス図の`alt [成功]/[失敗]`はこの分岐を示す。
7. 新しい列が必要ならMigrationで構造変更を記録・検証し、対象環境へ適用する。
8. ローカル検証環境としてDockerコンテナ上にSupabaseを起動できる。

これは一般的な設計例であり、特定リポジトリの実際のコードや設定がこの通りだと確認したものではない。

## 8. 演習問題
1. Cookieだけでログイン本人確認が完結する？ → いいえ。サーバーが情報の正当性を検証する。
2. JWTのPayloadは必ず暗号化されている？ → いいえ。署名と暗号化は別。
3. 型チェック済みの画面から来たリクエストならサーバー検証は省ける？ → 省けない。
4. RPCとトランザクションは同じもの？ → いいえ。前者は呼び出し方式、後者はDB変更のまとまり。
5. GitHubへMigrationのSQLをpushしたら必ず本番DBが変わる？ → いいえ。適用工程が必要（自動化しているケースは例外）。
6. DockerはNode.jsのバージョンを変えれば不要？ → 手動調整で足りるケースもあるが、環境分離・再現などの利点が残る。

## 関連教材
- [Web・ソフトウェアの全体像](web-foundations-and-terminology.md)：ブラウザ・SDK・APIの位置付け。
- [JavaScript・TypeScript・React・Next.js](javascript-typescript-react-nextjs.md)：フォームや画面処理の実装。

## 参考文献・検証
- Supabase, [Auth](https://supabase.com/docs/guides/auth)（JWT・RLS関連、2026-10-16確認）。
- Supabase, [Local development](https://supabase.com/docs/guides/local-development)（CLIとコンテナ、2026-10-16確認）。
- Supabase, [Docker and native runtimes](https://supabase.com/docs/guides/local-development/docker-and-native-runtimes)（実験的ランタイムの例外、2026-10-16確認）。
- Supabase, [Local development workflow](https://supabase.com/docs/guides/local-development/cli-workflows)（Migration・ローカル管理、2026-10-16確認）。
- PostgreSQL, [Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)（重要な一次資料、当該ページの直接本文照合は未実施）。
- MDN, [Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)（参考一次資料、当該ページの直接本文照合は未実施）。
- Docker, [Docker overview](https://docs.docker.com/get-started/docker-overview/)（参考一次資料、当該ページの直接本文照合は未実施）。
- Zod, [Documentation](https://zod.dev/)（参考一次資料、当該ページの直接本文照合は未実施）。

## 改訂履歴
- 2026-10-20：新ルールに合わせて実際の再質問・誤解・「なぜそうなる？」への回答を各章に統合。既存記述は維持し、外部資料の追加検証は未実施。
- 2026-10-16：SDK・RPC、認証・トークン、Zod、Transaction/Rollback、Migration、Dockerを実務の流れとして統合。
