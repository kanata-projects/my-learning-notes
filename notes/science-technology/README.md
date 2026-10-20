# 科学技術

物理・数学・工学・コンピュータ・AIなどの原理、実証、モデル、設計と応用を学びます。数式・単位・実験条件を明示します。

## 教材一覧


| 教材 | 主な内容・検索キーワード | 最終更新 |
| --- | --- | --- |
| [ドメインとDNS](domain-dns.md) | ドメインの階層、URL、DNSリゾルバー・権威DNS・委任、ICANN・Verisign・JPRS、登録料 | 2026-10-20 |
| [通信設備とISP：インターネットの実体](network-infrastructure-isp.md) | ISP・回線事業者、ONU・モデム・OLT、光ファイバー、家庭用ルーター、スイッチ、BGP・IX | 2026-10-20 |
| [TCP/IP・HTTP・HTTPS・Ethernet・暗号](tcp-ip-http-tls-ethernet.md) | IPの2進数、通信の4層とOSI、TCP/UDP、ポート、HTTPS/TLS、公開鍵・共通鍵、MAC・ARP・スイッチ | 2026-10-20 |
| [Web・ソフトウェアの全体像](web-foundations-and-terminology.md) | ブラウザ、Webサイト、Webアプリ、ソフトウェア、アプリ、システム、HTML/CSS、ライブラリ、フレームワーク、API、SDK、ディレクトリ | 2026-10-20 |
| [JavaScript・TypeScript・React・Next.js](javascript-typescript-react-nextjs.md) | 変数、関数、配列、型、interface、コンポーネント、状態管理、App Router、page/layout、Proxy、Server/Client Component、Hydration、レンダリング、リダイレクト、イベント、シーケンス図alt | 2026-10-20 |
| [Webアプリの裏側：API・認証・データベース・Docker](web-security-database-docker.md) | RPC、ブラウザSDK、Cookie、Session、JWT、Token、Zod、入力検証、トランザクション、COMMIT、Rollback、Migration、Docker・コンテナ | 2026-10-20 |
| [開発環境とCI・開発ツール](development-environments-ci-tools.md) | 技術スタック、動作環境・環境構築、Ubuntu、Node.js 24 LTS/24.x、npm、パッケージ、CLI・ターミナル・シェル、GitHub Actions、CI/CD、YAML、JSON | 2026-10-20 |
| [通信ルール・メール・CDN](internet-protocols-email-cdn.md) | プロトコル、SMTP、SMTPサーバー、IMAP、IETF、RFC、通信規格の決まり方、CDN、Origin、キャッシュ | 2026-10-20 |
| [Webアプリ実装・UI・セキュリティ・テスト](web-implementation-security-testing.md) | Route Handlers、null、shadcn/ui、Radix UI、ドロップダウン、provider、pg_cron、HMAC識別、CAPTCHA、avatars bucket、unit/pgTAP、Mailpit | 2026-10-20 |

### おすすめの読む順番（前提知識から順に）

**Webアプリを作る仕組みを知りたい場合**
1. [Web・ソフトウェアの全体像](web-foundations-and-terminology.md)：まずプログラム、OS、ブラウザ、サーバー、API、ライブラリの意味を知る。
2. [JavaScript・TypeScript・React・Next.js](javascript-typescript-react-nextjs.md)：言語→型→画面の部品→アプリの枠組みの順に学ぶ。
3. [開発環境とCI](development-environments-ci-tools.md)：コードを動かす環境、パッケージ、コマンド、テストの自動化を学ぶ。
4. [Webアプリの裏側](web-security-database-docker.md)：API・認証・データベースをつなぎ、Dockerへ進む。
5. [Webアプリ実装・UI・セキュリティ・テスト](web-implementation-security-testing.md)：すでに学んだ仕組みを使う応用編。

**インターネット通信の仕組みを知りたい場合**
1. [Web・ソフトウェアの全体像](web-foundations-and-terminology.md)：ブラウザやサーバーを先に理解する。
2. [通信設備とISP](network-infrastructure-isp.md)：通信が通る現実の設備を知る。
3. [TCP/IP・HTTP・HTTPS・Ethernet](tcp-ip-http-tls-ethernet.md)：IP、通信の層、ルーターなどの基本的な役割を学ぶ。
4. [ドメインとDNS](domain-dns.md)：IPアドレスを理解してから名前解決を学ぶ。
5. [通信ルール・メール・CDN](internet-protocols-email-cdn.md)：メール配送・通信規格・高速配信へ進む。

※ この順番は**推奨順**であり、各教材も初出の重要語に説明を付けて単独で読めるようにする。
