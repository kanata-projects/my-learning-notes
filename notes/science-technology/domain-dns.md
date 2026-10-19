# ドメインとDNS：名前からIPアドレスを見つける仕組み

- 分野：科学技術／ネットワーク
- 作成日：2026-10-19
- 最終更新：2026-10-19
- 情報基準日：2026-10-19
- 学習対象：基礎〜初級
- 完成度：Draft（DNSの基本原理はRFC 1034と照合。現行の個別事業者契約・料金の全件調査は未実施）
- 検索語：ドメイン、URL、TLD、SLD、サブドメイン、DNS、リゾルバー、権威DNS、ルート、レジストラ、ICANN

## この教材でわかること
ドメイン名とURL・IPアドレスとの区別、DNSの階層と実際にサーバーが置かれる場所、名前解決の過程、ドメインの登録と費用、管理組織の分担がわかる。家庭からのパケット配送は[通信設備とISP](network-infrastructure-isp.md)を参照。

## 1. 最初に全体像：名前、住所、ページを区別する
- **ドメイン名**：人間が使いやすい階層的な名前。例：`example.com`。
- **IPアドレス**：IPで宛先を表す数値。DNSはA/AAAA等の情報を使って名前とアドレスを対応づける（すべての名前がIPアドレスを持つわけではない）。
- **URL**：取得対象の資源の場所・アクセス方法を表す識別子。例：`https://blog.example.com/articles/123?sort=new`。
- **サーバー**：Webデータを返す機械やソフトウェア。ドメイン自体がデータを保存するわけではない。

URLの`https`はスキーム、`blog.example.com`はホスト名、`/articles/123`はパス、`?sort=new`はクエリ。パスは実ディレクトリとは限らない。Webアプリのルーターが動的に解釈できる。

## 2. ドメインの階層
`www.example.com.`は、右端の見えないことが多い「ルート」を含む名前。
```text
.（DNSルート）
└── com（トップレベルドメイン、TLD）
    └── example（第2レベル）
        ├── www（第3レベル）
        ├── api
        └── blog
```
右から左へ名前が細かくなる。通常`example.com`の管理者は`blog.example.com`などを設定できる。サブドメインごとに別のドメインの登録料が必須というわけではない。さらに別の管理者にサブドメインの管理を委任することもある。

**例外に注意**：`okayama-u.ac.jp`では`jp`がTLD、`ac`が第2レベル、`okayama-u`が第3レベル。`co.jp`や`ac.jp`では利用者が自由に登録する名前の位置・条件が`.com`と異なる。`www.example.com`と`example.com`は別の名前で、同じページになるとは限らない。

## 3. DNSは「層ごとに一台ある」のではない
**DNS**とはDomain Name Systemという分散した名前管理の仕組み。**DNSサーバー**とは、それを実行するコンピューター／ソフトウェア。DNSの階層とは情報の名前空間と管理権限の階層であって、機械が物理的に上へ積まれている意味ではない。サーバーは各国の通信施設やデータセンターにあり、同じゾーンを複数台で提供できる。

- **ルート権威DNS**：TLD（.comなど）を担当するネームサーバーを案内。
- **TLD権威DNS**：example.comなどの管理先を案内。
- **example.comの権威DNS**：自分の管理するゾーンにあるA/AAAA・MX・NS等のレコードを回答。
- **再帰リゾルバー**：利用者の代わりに問い合わせを行い、結果をキャッシュする。ISP、Google Public DNS、Cloudflare DNSなどが提供できる。

`www.example.com`を調べる（キャッシュなしの場合）：
```text
PC → 再帰リゾルバー
          → ルートDNS「.comの担当は？」
          → .comのDNS「example.comの担当は？」
          → example.comの権威DNS「wwwのA/AAAAは？」
PC ← 再帰リゾルバー（結果）
```
実際には権威サーバーへの問い合わせ順や、CNAME、キャッシュ等によって処理は変わる。「権威DNSは正式な情報源」「再帰リゾルバーは利用者に代わって調べる」という区別が肝心。結果には有効期限（TTL）があり、同じ問合せを毎回ルートから始める必要はない。DNSの基礎はMockapetrisのRFC 1034。

## 4. 成立の経緯
初期のARPANETではホスト名と番号の対応をHOSTS.TXTのような中央管理ファイルで配布していた。しかし機器が増え管理・配布が難しくなった。Paul MockapetrisはUSC/ISIで1983年にDNSを提案（RFC 882/883）。1987年のRFC 1034/1035に発展した。Jon Postelは初期の名前・番号の管理で重要な役割を担った。目的は中央で全ホストの一覧を配るのではなく、分散して管理を拡張できるようにすること。

## 5. ドメインは誰が管理し、なぜ料金がある？
| 役割 | 具体例 | 仕事 |
|---|---|---|
| 世界的な識別子の制度調整 | ICANN（1998年設立、非営利） | DNS名・アドレスの重複を避ける制度、レジストリ／レジストラとの契約など |
| IANA機能 | ICANN関連のPTI | ルートゾーン等の調整実務 |
| レジストリ | Verisign（.com/.net）、JPRS（.jp） | 各TLDの登録情報・DNS基盤 |
| レジストラ／販売窓口 | 各ドメイン登録サービス | 利用者の登録・更新手続き |
| DNSホスティング | Cloudflare等 | 利用者のゾーンの権威DNSを運営 |
| Webホスティング | Vercel等 | 実際のWebアプリを配信 |

ドメイン登録は通常、一定期間の独占的な利用を認める登録契約。**文字列の所有権を永久に買うのではない**。料金には登録・維持の実務、DNS基盤、運用費、商業的な価格設定が関係する。`myapp.vercel.app`のようなサブドメインの提供は、サービス側が`vercel.app`を管理するため可能。自分で`myapp.com`を登録することとは違う。

「インターネットを所有する会社」が存在するわけではない。世界共通のDNSルートの調整、TLD運営、実際のサイト運営、ISPの通信設備はそれぞれ別の仕事。独自の閉じたDNSを作ることは技術的には可能だが、世界共通で名前が使えるには運用上の互換性・合意が必要。

## 6. 手元で確かめる
Windows PowerShell：
```powershell
nslookup example.com
nslookup -type=NS example.com
nslookup -type=MX example.com
```
A/AAAAはIPアドレス、NSは権威ネームサーバーの情報、MXはメール配送先についての情報。回答するDNSリゾルバーと、最終的な権威DNSを混同しない。結果は現在の設定によって変わる。

## 7. よくある誤解
1. **DNSはWebサーバー？** いいえ。DNSは名前を解決する。HTTPを処理するWebサーバーとは別の役割。
2. **ドメイン名とIPは1対1？** いいえ。複数のIP・複数の名前・CDNなどがあり得る。
3. **DNSはIPしか返さない？** いいえ。メール用のMXや名前の委任に使うNSなども扱う。
4. **.comを取得すればWebページが完成？** いいえ。Webサイトを配信する仕組みが別に必要。

## 8. 練習問題と解答
- Q: `api.school.example.com`は右から何階層？ A: com（TLD）→example→school→api。右端のルートは省略されやすい。
- Q: 権威DNSと再帰リゾルバーの違い？ A: 前者は担当ゾーンの正式な情報源、後者は利用者に代わって情報を調べる。
- Q: `https://example.com/a`の`/a`はDNSが解決する？ A: しない。DNSが通常扱うのは名前、パスはHTTPを処理するサーバー側の関心。

## 関連教材
- [通信設備・ISP・インターネットの実体](network-infrastructure-isp.md)
- [TCP/IP・HTTP・暗号・Ethernet](tcp-ip-http-tls-ethernet.md)
- [Web・ソフトウェアの全体像](web-foundations-and-terminology.md)

## 参考文献と検証範囲
- P. Mockapetris, RFC 1034, *Domain Names — Concepts and Facilities* (1987), https://www.rfc-editor.org/rfc/rfc1034 （2026-10-19本文確認。階層、委任、分散、キャッシュ、歴史）
- RFC 1035, *Domain Names — Implementation and Specification* (1987), https://www.rfc-editor.org/rfc/rfc1035 （参照先・詳細本文未照合）
- ICANN, https://www.icann.org/ ; IANA https://www.iana.org/ ; JPRS https://jprs.jp/ （機関案内URL、現行の詳細契約・価格未照合）

## 改訂履歴
- 2026-10-19：会話のドメイン構造、DNSの階層と場所、起源、運営主体、料金、URLとの差を体系化。RFC 1034を確認。
