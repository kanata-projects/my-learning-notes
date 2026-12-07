# はじめて読む人へ — 自分専用の参考書の読み方

この学習ライブラリは、ChatGPTとの会話で学んだ知識を、あとから最初から順番に読めるように整理した参考書です。

**初めて読む場合は、下の「学びたいテーマを選ぶ」から始めてください。** ファイルを上から順に全部読む必要はありません。まず基本を学び、その知識を使って次の教材へ進むことをおすすめします。

## この参考書の読み方

1. **学びたいテーマを一つ選ぶ。** 例えばWebアプリ、インターネット通信、会社経営、起業。
2. **最初の教材から順番に読む。** 知識が必要になる前に基本が分かる順番を案内しています。
3. **説明が分からなければ、用語が出た段落に戻る。** 専門用語はなるべく初出で意味を説明します。それでも不明な場合はChatGPTに質問してください。
4. **分かったら次へ進む。** 全部暗記する必要はありません。何のための仕組みか、自分の言葉で説明できれば十分な第一歩です。
5. **会話で理解が深まったら「学習を保存して」。** 新しい説明を既存教材に統合し、参考書を育てていきます。

## 学びたいテーマを選ぶ

### A. Webアプリ・プログラミングを学ぶ

Webアプリがどう作られ、どのような技術で動くかを理解する道筋です。

1. [Web・ソフトウェアの全体像](notes/science-technology/web-foundations-and-terminology.md) — プログラム、OS、ブラウザ、サーバー、Webアプリ、ライブラリなどの基本
2. [JavaScript・TypeScript・React・Next.js](notes/science-technology/javascript-typescript-react-nextjs.md) — プログラムの書き方から、画面を作る仕組みへ
3. [開発環境・CLI・CI](notes/science-technology/development-environments-ci-tools.md) — Node.js、npm、コマンド、開発を自動確認する仕組み
4. [API・認証・データベース・Docker](notes/science-technology/web-security-database-docker.md) — ログイン、データ保存、サーバー処理、環境の再現
5. [Webアプリ実装・UI・セキュリティ・テスト](notes/science-technology/web-implementation-security-testing.md) — 学んだ基本を使った実際の機能開発

**迷ったら:** 最初の[Web・ソフトウェアの全体像](notes/science-technology/web-foundations-and-terminology.md)から読み始めてください。

### B. インターネット・ネットワークを学ぶ

Webページが自分の画面に届くまでを、現実の通信設備から学ぶ道筋です。

1. [Web・ソフトウェアの全体像](notes/science-technology/web-foundations-and-terminology.md) — ブラウザとサーバーの意味を知る
2. [通信設備とISP](notes/science-technology/network-infrastructure-isp.md) — Wi-Fi、ルーター、光回線、通信会社の役割
3. [TCP/IP・HTTP・HTTPS・Ethernet](notes/science-technology/tcp-ip-http-tls-ethernet.md) — アドレス、データの届け方、通信の層、暗号化
4. [ドメインとDNS](notes/science-technology/domain-dns.md) — Webサイトの名前が通信先の情報につながる仕組み
5. [通信ルール・メール・CDN](notes/science-technology/internet-protocols-email-cdn.md) — メール配送、通信規格、データの高速配信

**ポイント:** DNSの説明に登場する「IPアドレス」が分からなければ、先に3番の教材の「IPアドレス」の節を読むと理解しやすくなります。

### C. 会社・経営を学ぶ

会社がなぜ部署を作り、給料を払い、会計を行い、事業を続けられるのかを学びます。

1. [会社組織の基本](notes/business/organization-basics.md) — 部署、仕事の分担、権限と責任
2. [給与・評価制度の基本](notes/business/compensation-performance-management.md) — 社員への給料をどう決めるか
3. [経理・会計・財務の基本](notes/business/accounting-finance-basics.md) — 会社のお金の流れ、利益、現金、決算書
4. [資金繰り・ランウェイ・倒産](notes/business/cash-runway-insolvency.md) — 会社が支払いを続けるための資金管理
5. [M&A・企業グループ・持株会社](notes/business/ma-holdings-basics.md) — 企業買収、親会社と子会社、グループ経営

### D. 起業を学ぶ

まず[起業の全体像](notes/entrepreneurship/startup-process.md)を読み、顧客の課題を見つけて事業を育てる全体の流れをつかみましょう。

その後、会社の役割が分かりにくければ[会社組織の基本](notes/business/organization-basics.md)、収益や資金管理が分かりにくければ[経理・会計・財務](notes/business/accounting-finance-basics.md)を読み、起業の教材に戻ると理解しやすくなります。

### E. 宗教・キリスト教を学ぶ

まず[キリスト教入門：神・イエス・救いと「なぜ信じるのか」](notes/religion/christianity-faith-salvation-foundations.md)を読んでください。神・聖書・イエスという基礎から、罪と救い、信仰の意味、「信じると得をするから信じるのか」「神を信じなくてもよいのでは」という根本的な疑問まで順に学べます。次に[三位一体・ロゴス・キリストの二性――聖書、古代公会議、異説、理解の限界](notes/religion/trinity-christology-logos-history.md)へ進むと、「父・子・聖霊と神の唯一性」「ロゴスと受肉」「神性と人性」「公会議が他の説を退けた理由」を歴史と哲学の両面から学べます。詳しいテーマ別入口は[宗教・哲学の教材一覧](notes/religion/README.md)にあります。


**旧約聖書を最初から学ぶルート（新改訳2017）**：

1. [創世記](notes/religion/genesis.md) — 創造、罪、人間とイスラエルの起源。
2. [出エジプト記](notes/religion/exodus.md) — 解放、神の名、十戒、幕屋。
3. [レビ記](notes/religion/leviticus.md) — 聖さ、いけにえ、清め、社会倫理。
4. [民数記](notes/religion/numbers.md) — 荒野での失敗と世代交代。
5. [申命記](notes/religion/deuteronomy.md) — 神への愛と契約の再確認。
6. [ヨシュア記](notes/religion/joshua.md) — 約束の地への進入、征服の倫理、土地の相続、契約更新。

まず創世記を読み、各書の「関連教材」で前後のつながりを復習すると理解しやすくなります。五書は2026-11-24、ヨシュア記は2026-12-07作成の初稿で、外部資料の逐節再検証は未完了です。

## この順番は絶対ではありません

すでに理解している教材は飛ばして構いません。目的はすべてを機械的に読むことではなく、**必要な基礎を先に理解してから次に進むこと**です。

また、各教材はなるべく単独で読めるよう、初めて登場する重要な用語に短い説明を置く方針です。それでも分からない箇所が見つかったら、その疑問をChatGPTで深め、次回の保存時に説明の質を改善できます。

## 全教材から探す

- [宗教・哲学の教材一覧・読む順番](notes/religion/README.md)
- [科学技術の教材一覧・読む順番](notes/science-technology/README.md)
- [会社・経営の教材一覧・読む順番](notes/business/README.md)
- [起業の教材一覧・読む順番](notes/entrepreneurship/README.md)
- [全体のREADME](README.md) — 他分野、保存の仕組み、リポジトリの構成

※ ここに記載したルートは現在存在する教材に基づいています。その他の分野は教材が増えた際に具体的な学習ルートを追加します。
