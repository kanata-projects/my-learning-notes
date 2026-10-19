# インターネット通信の共通規則：プロトコル・SMTP・IETF・CDN

- 分野：科学技術／Web開発
- 作成日：2026-10-18
- 最終更新：2026-10-19
- 情報基準日：2026-10-18（バージョン・料金・製品仕様は変更され得る）
- 学習対象：基礎〜初級
- 完成度：Draft（会話内容から再構成。参考一次資料の全文再検証・実リポジトリ照合は未実施）

## この教材でわかること
通信規約を使う理由、SMTPのメール配送、規格標準化の意思決定、CDNとキャッシュの働きを理解する。

## 1. プロトコルという「ルール」はなぜ必要？
単にビット列を運ぶだけでは、相手は送信開始・終了、順序、送り先、内容の意味、成功・失敗を解釈できない。**プロトコル**は通信相手が共通に実装するメッセージ構造、意味、交換順序、エラー処理などの約束。異なるメーカーの製品を相互接続できる根拠になる。

- **IP**：宛先アドレスとパケット配送
- **TCP**：順序、再送等による信頼性のあるバイトストリーム
- **DNS**：名前とアドレス等の情報を問い合わせる
- **HTTP**：Web上の要求と応答
- **HTTPS**：TLSで保護したHTTP通信
- **SMTP**：電子メールの送信・サーバー間配送

例：メール送信プログラムと相手のSMTPサーバーが`MAIL FROM`、`RCPT TO`、`DATA`という命令と応答コードを共有するため、送信処理を進められる。双方が同じプロトコルを実装する必要がある。

## 2. SMTP・SMTPサーバー・IMAP・POP3
**SMTP** = Simple Mail Transfer Protocol。メールを送信・転送するための通信規約。**SMTPサーバー**はその規約を実装するメール配送サービス。**IMAP**はサーバー上のメールを同期・閲覧するため、**POP3**は主にメールを取り出すために使う。Web版GmailとGoogleのWebサーバーの間は必ずしもSMTPではなく、HTTPSによるアプリ内部のAPIなどが関わる。

模式的な配送：利用者がメール作成→送信サービスに要求→送信側メールサーバー→受信側メールサーバー→受信者が閲覧。一般的なSMTPはTCPを利用する。サーバー間配送に25番ポート、クライアントからの送信（submission）に587番などが用いられる。TLS設定・認証方式はプロバイダーによる。個別のSMTPサーバー名や認証方式を一律に決めつけない。

Webアプリ例：新規登録・パスワードリセット時にSupabase Auth等からメール送信を依頼し、SMTPサービスまたはメールAPIが配送を担当する。**Mailpit**はローカルのテスト用SMTP受け皿で本番の外部配信サービスとは異なる（[テスト教材](web-implementation-security-testing.md)）。

## 3. 誰が通信のルールを決めるのか
**IETF** = Internet Engineering Task Force。会社や国にかかわらず技術者が参加するインターネット技術の標準化コミュニティ。草案Internet-Draft→WGなどでの議論・相互実装確認→ラストコール・IESG審査等→RFC公開という経路がある。ただし**すべてのRFCがインターネット標準ではない**。標準策定では一人の独裁・単純な多数決より「rough consensus and running code（概ねの合意と動く実装）」が重視される。

企業や開発者は相互運用の利益から標準を採用する。IETFのRFC自体は一般に法令と同じ強制力を持たない。標準が公開されたことと、実際に広く採用されたことは別。HTTP等にもIETFが関与する一方、HTMLはWHATWG・W3C等、Wi-Fi/EthernetはIEEE、識別子調整にはICANNや地域インターネットレジストリなど、役割の異なる組織が関係する。ICANNが一般に個別のIPをすべて直接割り当てるわけではない。

## 4. CDNとOrigin・キャッシュ
**CDN**（Content Delivery Network）は分散した配信拠点を用い、画像・CSS・JavaScript・キャッシュ可能なHTMLなどを利用者へ効率よく届ける仕組み。**Origin**は元のデータや応答を提供するサーバー／サービス。**キャッシュ**は取得した結果を一時保存して再利用すること。

```text
キャッシュ未保存：利用者→近くのCDN→Origin→CDN→利用者（MISS）
キャッシュ保存済：利用者→近くのCDN→利用者（HIT）
```

CDNを通れば必ず近隣サーバーから全てのデータが返るわけではない。キャッシュ不可の応答・期限切れ・認証付きリクエスト等はOriginで処理され得る。地理的な距離だけで速度は決まらず、ネットワーク経路、応答生成、DNS、回線状態なども関係する。CDNは負荷やOrigin転送量を減らし、製品によりWAF・DDoS防御なども提供する。

**安全上の重要点**：ログイン済み利用者専用情報、Cookieを含む応答、認証トークン、パスワードなどを誤って共有キャッシュしない。キャッシュキー、Cache-Control、Vary、公開・非公開の境界を設計する。Vercel／CloudflareのCDN利用時は二重キャッシュや更新の伝播も考慮する。

## 5. 何をどう選ぶか
- メールを届けたい：SMTP配信サービス／HTTPメールAPI。Mailpitは開発テスト用。
- Webを速く配信したい：CDN＋適切なキャッシュ設計。個人情報は共有キャッシュから除外。
- 別々の企業のシステムと通信したい：標準プロトコルを実装する。
- Web APIでJSONを送る：HTTP上の本文形式の選択。JSONは通信プロトコルそのものではない。

## 6. 演習問題と解説
1. SMTPの規格とSMTPサーバーは同じ？ → いいえ。前者は約束、後者は実装。
2. SMTPとIMAPの違いは？ → 送信・転送と受信側の同期・閲覧。
3. 誰がTCP/IPの規格を決める？ → IETF等の標準化プロセスに関わる技術者集団。現実の採用は各実装者の判断。
4. CDNがあればDB不要？ → いいえ。CDNは主にコンテンツ配送とキャッシュを担当する。
5. キャッシュされてはいけないページの例は？ → 別ユーザーの非公開情報が含まれるページ。

## 関連教材
- [ドメイン名・DNSの管理階層](domain-dns.md)：DNSリゾルバー、権威DNS、登録管理組織。
- [ネットワーク設備とISP](network-infrastructure-isp.md)：プロバイダー、回線・ルーター、BGP。
- [TCP/IP・HTTP・HTTPS・Ethernet](tcp-ip-http-tls-ethernet.md)：IP・TCP/UDP・暗号・MAC・ポートの具体的な処理。
- [Webの全体像](web-foundations-and-terminology.md)
- [開発環境と自動化](development-environments-ci-tools.md)
- [セキュリティ・認証](web-security-database-docker.md)
- [実装とテスト](web-implementation-security-testing.md)

## 参考資料
- RFC 5321, SMTP, https://www.rfc-editor.org/rfc/rfc5321
- RFC 6409, Message Submission, https://www.rfc-editor.org/rfc/rfc6409
- IETF, Standards Process, https://www.ietf.org/process/process/
- RFC 9110, HTTP Semantics, https://www.rfc-editor.org/rfc/rfc9110
- MDN, HTTP Caching, https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
- Cloudflare Learning Center, What is a CDN?, https://www.cloudflare.com/learning/cdn/what-is-a-cdn/
- 注：上記は一次・公式資料への参照先。今回の保存中に各本文の現行記述を再照合していない。

## 改訂履歴
- 2026-10-19：通信プロトコルからDNS・ISP・TCP/IP・TLS・Ethernetの発展教材へ進むための関連リンクを追加（既存の説明は維持）。
- 2026-10-18：SMTP・プロトコル・IETF・RFC・CDN・キャッシュの質問を一教材へ統合（本文の現行一次資料再検証は未実施）。
