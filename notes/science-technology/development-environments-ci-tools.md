# 開発環境と技術スタック：Node.js・npm・CLI・GitHub Actions・YAML/JSON

- 分野：科学技術／Web開発
- 作成日：2026-10-18
- 最終更新：2026-10-20
- 情報基準日：2026-10-18（バージョン・料金・製品仕様は変更され得る）
- 学習対象：基礎〜初級
- 完成度：Draft（会話内容から再構成。参考一次資料の全文再検証・実リポジトリ照合は未実施）

## この教材でわかること
開発時に必要なソフトウェアをなぜ準備するか、CLIとその構成要素、npmパッケージ、GitHub Actionsを使うCI/CD、YAMLとJSONの役割を一つの体系として理解する。

## 1. 技術スタック・動作環境・環境構築
**技術スタック**は製品に採用する技術の組合せ（React/Next.js・Supabase/PostgreSQL・Vercel等）。**動作環境**はコードを動かすために必要なOS、実行環境、依存ライブラリ、接続先、設定、計算資源などの条件。**環境構築**は条件を満たすようインストール・設定を行う作業。**実行環境**はコードを実行する仕組みで、JavaScriptの例ならブラウザのエンジンやNode.jsがある。

コードのコピーだけでは依存パッケージ・環境変数・DBがそろわず動かない。別PCで異なるNode版、OS、パッケージ版が入っていると結果が異なることがある。Dockerによるコンテナは依存関係・プロセス等の環境を再現しやすくするが、ホストカーネル、CPUアーキテクチャ、外部DB、秘密情報などの差をすべて解消するわけではない（詳しくは[DBとDocker](web-security-database-docker.md)）。

開発(Development)：変更とデバッグ、テスト(Testing)：検証、ステージング(Staging)：本番相当の検証、本番(Production)：利用者向け。それぞれ必ず別PCとは限らない。

### 会話からの疑問：なぜ環境構築が必要？ コードだけでは動かないの？
**短い答え：** コードは「何をさせるか」であり、その命令を解釈する実行環境や、呼び出す外部の部品、データベース接続の設定が別に必要になるから。例えばGitHubからNext.jsのコードを取得した直後、Node.js未導入なら開発コマンドが動かず、依存パッケージがないと`import`先を見つけられない。Node.jsとnpmを用意し、`npm ci`で依存関係をそろえ、必要な環境変数を設定することで起動条件を整える。ただしアプリの形によって必要な準備は異なる。

**それなら全員が同じ設定にすればDockerは不要？** 手動で版を合わせて運用できる場合はある。しかしコンテナは依存物・実行プロセスの分離や環境の再現を支援する点にも価値がある。Dockerを使ってもSecretsや外部サービスの設定は残る。

## 2. UbuntuとNode.js
**Ubuntu**はLinux系OSで、サーバーやCIランナーに用いられる。GitHub Actionsで `runs-on: ubuntu-latest` と指定するとGitHub提供のUbuntuランナーを選ぶ。自分のWindows PCがUbuntuへ変わるわけではない。

**Node.js**はブラウザ外でJavaScriptを実行するランタイム。例：`node hello.js`。**Node.js 24.x** は24系（例：24.10.0、24.13.0）の総称で、`24`がメジャー、後続がマイナー・パッチ版を表す。**LTS**（Long Term Support）は長期保守対象。特定の24.xがどの時点で最新・安全かは別に確認する必要があり、LTSだけでバグゼロを保証しない。異なる24.x間でも互換性を確認する。

### 会話からの疑問：Node.js 24 LTSと24.xって同じ？
**短い答え：** 指している観点が違う。`24.x`は24系の版番号をまとめる表現。`LTS`は長期保守されるリリース系列の状態。どちらもJavaScript実行環境であるNode.jsの話で、`npm`と同一ではない。前者がコードを動かし、後者が開発に使う部品を管理する。

## 3. CLI・ターミナル・シェル・コマンド
- **CLI**：文字入力で操作するインターフェース／操作方式。対義的に**GUI**はボタン・窓等の視覚的な操作。
- **ターミナル**：文字入力と結果表示を行うアプリ（Windows Terminal、VS Code統合ターミナル）。
- **シェル**：命令を解釈してプログラムを起動し、変数、パイプ、スクリプトなどを扱うソフト（PowerShell、Bash、cmd）。多くのシェルはCLIを提供する。
- **コマンド**：指示する文字列。例 `git status`、`node --version`、`npm install`、`cd`。

流れの例：Windows Terminalという画面からPowerShellというシェルへ `git status` を入力→シェルがGitプログラムを起動→Gitがリポジトリの状態を返す。従って「ターミナルやシェルはCLIではない」という単純な排他的分類は不正確。CLIはインターフェースという概念で、シェルはその具体的実装、ターミナルは利用窓口。

### 会話からの疑問：ターミナルやシェルはCLIじゃないの？
**短い答え：** CLIは文字による操作の「方式」。ターミナルはその入出力を見せる「アプリ」、シェルは文字による命令を解釈する「プログラム」で、シェル自身がCLIを提供することもある。したがって別々のものとして排除するのは誤り。例えばターミナル内でPowerShellを開き`git status`と入力すると、PowerShellがGitを起動して結果を画面に返す。

**ターミナルの画面さえあれば何でも動く？** いいえ。Gitなどのコマンド本体がインストールされていなければその命令は使えない。文字を表示する場所と実際の処理をするプログラムは別である。

## 4. npm・パッケージ・ライブラリ
**パッケージ**はコードとメタデータ等をまとめた配布・管理単位。**ライブラリ**は再利用可能な機能に注目した呼称。ライブラリはnpmパッケージとして配布されることが多いが完全同義ではない。例：`react`、`next`、`zod`、`typescript`、`lucide-react`。

**npm**はNode.js周辺のパッケージ管理ツール／CLI・レジストリ等のエコシステム。通常Node.jsの配布物に付属。

```bash
node --version      # Node.jsバージョン
npm --version       # npmバージョン
npm install react   # reactを依存に追加
npm ci              # lockfileに合わせて再現性高くインストール
npm run dev         # package.json scripts内のdevを実行
npm run build       # 同buildを実行
npm audit           # 既知の脆弱性を調査
```

`package.json`にはプロジェクト名、scripts、`dependencies`（実行時等に必要）・`devDependencies`（ビルドやテスト等に必要）などを書く。`package-lock.json`は解決された依存関係のバージョン等を記録する。実体は通常`node_modules`に置かれるため、GitHubからコードを取得後に`npm ci`が必要な場合がある。

### 会話からの疑問：ここでいう「パッケージ」は何？
**短い答え：** パッケージは使い回せるプログラムや設定・メタデータをまとめた「配布の単位」。ライブラリという機能的な呼び方と完全に同じではない。npmはネット上のレジストリから必要なパッケージと依存関係を取得する。

**GitHubからコードを持ってきたのに、なぜ`npm ci`するの？** 通常、`node_modules`の実体はGit管理に含めず、`package.json`と`package-lock.json`などの宣言をもとに再取得するから。パッケージ数が多く見えるのは、直接選んだ部品がさらに別の部品に依存している場合があるため。**`npm audit`で何を調べる？** 既知の脆弱性情報との照合であり、未知の問題まで検出する保証ではない。

## 5. GitHub Actions・CI・CD・ワークフロー
**CI**（Continuous Integration）は変更を継続的に統合し、自動テスト・静的解析・ビルドなどで問題を早期発見する取り組み。**GitHub Actions**はGitHubでワークフローを実行する自動化サービスであり、CI専用ではない。**CD**は継続的デリバリー／継続的デプロイメントの文脈を持ち、配信準備またはデプロイを自動化する。CI成功は本番公開や安全性の完全保証を意味しない。

**ワークフロー**は通常 `.github/workflows/*.yml` にYAMLで書き、イベント（push等）→jobs→stepsを定義する。**ランナー**はジョブを実行するコンピューター／環境で、GitHub提供型とセルフホスト型がある。

```yaml
name: CI
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
      - run: npm ci
      - run: npm test
```

これは説明用。実際には`npm test`の定義、Node版互換性、権限、アクションのバージョン固定、Secrets管理を検討する。pushで別のデプロイ機能が起動する場合もあり、CIとデプロイの結びつきは各サービスの設定次第。

### 会話からの疑問：CIってGitHub Actionsの機能ということ？
**短い答え：** GitHub ActionsはCIを実現できる自動化サービスで、CIそのものの別名ではない。CIとは変更を頻繁に統合・検証する取り組み。Actionsはリポジトリ上のイベント等を契機に、ランナーで手順を実行できる。テスト以外にも定期処理やデプロイを自動化できる。

**では「GitHub Actions」って具体的に何が動くの？** `.github/workflows`のYAMLを読み、`push`などのイベント発生時に指定のジョブをランナーで実行する。実際のテストを設定していなければ、自動的にバグをすべて検査してくれるわけではない。**CIが成功したら本番公開？** 必ずしもそうではない。CDやVercel側のデプロイ条件は別設定である。

## 6. YAMLとJSON
両方とも情報を一定の構造で表現するデータ形式であり、通常の意味でのプログラミング言語ではない。**YAML**は人が編集する設定（Actions、Compose、Kubernetes等）に使いやすく、インデントと`key: value`、`- item`が基本。タブ混在・インデント間違い・暗黙の型解釈に注意。

```yaml
user:
  name: Haruka
  roles:
    - editor
    - reader
```

**JSON**（JavaScript Object Notation）はAPI通信・データ保存・設定でよく使われる。`{}`はオブジェクト、`[]`は配列、`:`はキーと値の境界、`,`は項目区切り。値は文字列、数値、真偽値、null、配列、オブジェクト。標準JSONではキーと文字列をダブルクォートで囲み、コメントは書けない。

```json
{"user":{"name":"Haruka","roles":["editor","reader"],"active":true}}
```

API例：ブラウザが`POST /api/topics`でJSON本文`{"title":"今日のお題"}`を送る→サーバーが認証・検証しDB保存→JSONの成功/失敗を返す。ただしAPIが必ずJSONを使うわけではない。JavaScriptの`JSON.parse()`はJSON文字列から値への変換、`JSON.stringify()`は値からJSON文字列への変換。

### 会話からの疑問：YAMLはどんなときに有効？ 普通の文章ではだめ？
**短い答え：** GitHub Actionsのようなソフトウェアが機械的に解釈でき、かつ人が編集しやすい設定を記述するとき。普通の自然文は「いつ実行するか」「引数は何か」の読み取りが曖昧になりやすい。YAMLでは`on: push`や`runs-on: ubuntu-latest`のようなキーと値、インデントや配列を使う。YAMLそれ自体は処理を実行せず、読み込んだツールが実行する。

### 会話からの疑問：JSONもYAMLと同じなの？ 何に有効？
**短い答え：** どちらも構造化データだが、JSONはブラウザとサーバーのデータ交換（APIの要求・応答）や各種データ保存でよく使う。たとえば`{"topicId":123,"answer":"賛成"}`というJSON本文を送れば、サーバーは項目名と値を一定の形式で取り出せる。JSONは`{}`でオブジェクト、`[]`で配列を表し、標準ではコメントを書けない。YAMLは設定の編集に便利で、JSONはデータ交換に採用されやすいが用途は重なる。

**JSONはJavaScriptなの？** いいえ。JavaScriptから派生した表記だが、言語から独立したデータ形式で、Pythonなどでも読める。JavaScriptでは`JSON.parse`や`JSON.stringify`で変換する。

## 7. よくある疑問
**Q. CLIはアプリ？** A. CLIは操作形態。具体的なCLIプログラム（npm、ghなど）もある。**Q. YAMLで処理が実行される？** A. YAML自体はデータであり、Actions等の読み手が処理する。**Q. パッケージなら安全？** A. 供給元、依存関係、既知の脆弱性を確認する。**Q. Dockerがあれば環境構築不要？** A. Docker自体の用意、外部接続やSecretsの設定は必要。

## 8. 演習問題と解説
1. `npm run dev`は誰が何をする？ → npm CLIが`package.json`の`dev`スクリプトを見て実行する。
2. CIで`npm audit`が成功すれば絶対安全？ → いいえ。チェック対象外や未知の問題がある。
3. GitHub ActionsとCIを同一視してよい？ → いいえ。CIは手法、Actionsは自動化サービス。
4. `24.x`と`24 LTS`は同じ表現？ → 前者はバージョン範囲、後者は24系列のサポート区分。
5. CLI・ターミナル・シェルの役割を説明せよ。 → 操作方式・入出力窓口・命令の解釈実行。

## 関連教材
- [Web・ソフトウェア全体像](web-foundations-and-terminology.md)
- [JavaScript・React・Next.js](javascript-typescript-react-nextjs.md)
- [認証・DB・Docker](web-security-database-docker.md)
- [通信・標準化・CDN](internet-protocols-email-cdn.md)
- [Webアプリ実装とセキュリティ](web-implementation-security-testing.md)

## 参考資料
- Node.js, https://nodejs.org/en/about/previous-releases （リリース系列とLTS）
- npm Docs, https://docs.npmjs.com/cli/ （CLI／パッケージ）
- GitHub Docs, https://docs.github.com/en/actions （Actions）
- YAML 1.2 specification, https://yaml.org/spec/1.2.2/ （YAML構文）
- RFC 8259, https://www.rfc-editor.org/rfc/rfc8259 （JSON）
- Microsoft Learn, https://learn.microsoft.com/en-us/windows/terminal/ （ターミナル）
- 注：参考資料は調査の入口として示す。今回の保存作業では各ページの最新本文を照合していない。

## 改訂履歴
- 2026-10-20：更新された疑問中心の保存ルールを適用。会話で生まれた疑問・再質問・反論と答えを関連する章の直後に補強（既存説明は維持、追加記述は公式一次資料の再検証未実施）。
- 2026-10-18：本会話のCLI、CI、GitHub Actions、YAML/JSON、技術スタック、環境構築、Node.js、npm、パッケージを体系化（一次資料の再検証未実施）。
