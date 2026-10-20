# JavaScript・TypeScript・React・Next.jsをつなげて理解する

- 分野：科学技術／Web開発
- 作成日：2026-10-16
- 最終更新：2026-10-20
- 情報基準日：2026-10-16
- 学習対象：基礎〜初級
- 完成度：Draft（主要仕様を公式文書で確認、サンプルは説明用）

## この教材でわかること
変数・関数・条件分岐・配列・オブジェクト、TypeScriptの型・interface、Reactのコンポーネントと状態、Next.js App Router、サーバー／クライアントの役割、Hydration、Proxy、Linkをひとつながりに理解する。

## 目次
1. [JavaScriptの基礎](#1-javascriptの基礎)
2. [TypeScriptの型](#2-typescriptの型)
3. [Reactの構成と状態](#3-reactの構成と状態)
4. [Next.jsとApp Router](#4-nextjsとapp-router)
5. [サーバーとブラウザの仕事](#5-サーバーとブラウザの仕事)
6. [画面遷移・イベント・実例](#6-画面遷移イベント実例)
7. [確認問題](#7-確認問題)

### 疑問：JavaScriptは何をしている？ HTML・CSS・TypeScriptと何が違う？
HTMLは見出し・入力欄・ボタン等の**構造**、CSSはそれらの**見た目**、JavaScriptはクリックなどに応じて**動作を変える処理**を担当する。たとえばHTMLで`<button>`を置くだけでは投稿は保存されない。JavaScriptがイベントを受け取り、必要なAPI通信を開始して初めて投稿処理につながる。TypeScriptはそのJavaScriptに型チェックを付ける開発用の言語で、実行される際は一般にJavaScriptに変換する。

### 疑問：変数・関数・条件分岐・配列って、結局何のため？
投稿アプリを想像するとつながる。
- 変数：現在の投稿タイトルやいいね数に名前を付けて扱う（`let title = "学校の思い出";`）。
- 関数：投稿する、挨拶する等の一連の処理を再利用する（`function greet(name) { return "こんにちは"+name; }`）。
- 条件分岐：ログインしている場合と、そうでない場合の表示を変える（`if (loggedIn) { ... } else { ... }`）。重要な権限はサーバーでも確認。
- 配列：複数のお題を一覧として持つ（`["学校", "ゲーム"]`）。`topics[0]`は1件目。
- オブジェクト：一件のお題の`id`、`title`、`likes`などの情報をひとまとめにする。**「投稿オブジェクトの配列」**で投稿一覧を表現できる。

## 1. JavaScriptの基礎
```js
let score = 10;             // 再代入できる変数
score = 20;
const name = "田中";        // 再代入できない束縛

function greet(person) {    // 関数、personは引数
  return "こんにちは、" + person;
}
if (score >= 20) {          // 条件分岐
  console.log(greet(name));
} else {
  console.log("次回挑戦");
}
const topics = ["学校", "ゲーム"]; // 配列：添字は0から
console.log(topics[0]);     // "学校"
```
変数は名前を付けた値への参照／束縛、関数は再利用できる処理、条件分岐は条件に応じて実行先を選ぶこと。配列は順序のある複数の値。オブジェクトは関連する属性を名前付きでまとめる：
```js
const topic = { id: 1, title: "おすすめのゲームは？", likes: 25 };
console.log(topic.title);
const list = [{ id: 1, title: "A" }, { id: 2, title: "B" }];
```
配列とオブジェクトは併用する。クリック・入力を受けるイベント処理は`addEventListener("click", fn)`やReactの`onClick`で定義する。

### 疑問：TypeScriptは別のプログラミング言語？ 何が便利？
JavaScriptに型の仕組みを足した言語。たとえば`let age: number = 20`に文字列を再代入しようとすると、開発中に型エラーを検出できる。文字列は`string`、数字は`number`、真偽値は`boolean`。プログラムが大きくなり、投稿やユーザー情報を多数の関数で扱う際に、間違った種類のデータを渡すミスを発見しやすい。

### 疑問：「interface」と「オブジェクト」は同じ？
**違う。** `const topic = {id: 1, title: "学校"}` は実際のデータを持つオブジェクト。一方、`interface Topic { id: number; title: string; }` は**オブジェクトの形を表す型の設計図**で、実行時のデータそのものではない。型を書くだけで外部入力が安全になるわけではなく、Zod等による実行時のチェックが必要。

## 2. TypeScriptの型
TypeScriptはJavaScriptに型の記述と静的チェックを加えた言語。開発・ビルド段階で型の不整合を見つける。
```ts
let age: number = 19;
// age = "十九";  // numberへstringを代入できない
interface Topic {
  id: number;
  title: string;
  likes: number;
}
const topic: Topic = { id: 1, title: "学校の思い出は？", likes: 3 };
```
`string`文字列、`number`数値、`boolean`真偽値、`string[]`配列。`interface`はオブジェクト型の形を定義する。TypeScriptは型推論もでき、常に注釈が必要ではない。一般的なブラウザ向けビルドでは型注釈を除きJavaScriptへ変換する。**型は実行時の悪意ある入力を自動検証しない**ので、Zodなどが必要になる（後述の関連教材）。

### 疑問：Reactはプログラム？ どうして必要？
ReactはJavaScriptで書かれた**ライブラリ**。同じ構造の投稿カードを何百枚も手作業で書く代わりに`TopicCard`というコンポーネントを作って繰り返し使える。Reactは表示の状態とUIの対応を扱うが、データベースや認証サービスそのものではない。

### 疑問：状態管理とは何を保存すること？
画面が現時点でどうなっているかを保持すること。たとえば`const [likes, setLikes] = useState(25)`なら`likes`が現在値、`setLikes`が更新関数。更新すると表示を変更できる。しかし**Reactの状態はDBの永続保存ではない**。画面をリロードしても保持したい投稿・いいねは別にサーバーへ保存する必要がある。

## 3. Reactの構成と状態
Reactは画面を再利用可能な**コンポーネント**に分けるUIライブラリ。JSXはJavaScriptの中でHTMLに似た構文を書く仕組み。
```tsx
"use client";
import { useState } from "react";
export default function LikeButton() {
  const [likes, setLikes] = useState(25);
  return <button onClick={() => setLikes(n => n + 1)}>いいね {likes}</button>;
}
```
`useState(25)`は現在値と更新関数を返す。更新でReactが必要な表示を更新する。これは画面上の状態であり、データベースへの永続保存ではない。投稿を永続保存するにはAPIやServer Action等とDBが必要。`onChange`は入力イベント、`onClick`はクリックイベント。

### 疑問：App RouterはNext.jsの中の仕組み？
**その通り。** Next.jsはフレームワークで、App Routerはその中の**URLとページ等を結び付ける機能**。ReactやTypeScriptと同格の独立言語ではない。

### 疑問：「ディレクトリ」って何？ なぜURLに関係する？
ディレクトリは普段のWindowsの「フォルダ」に相当する。大学/数学/ノート.pdf のように階層を作れる。`src/app/login/page.tsx`は、`src`フォルダ→`app`フォルダ→`login`フォルダ→`page.tsx`という**ファイルの場所（パス）**。Next.jsが約束したフォルダ構造に従うため、`login/page.tsx`がURLの`/login`に対応する。フォルダ名がすべてURLになるわけではなく、特別な規則もある。`page.tsx`はページの中身、`layout.tsx`は共通レイアウトを表す。

## 4. Next.jsとApp Router
Next.jsはReactを基盤とするWebフレームワーク。**App RouterはNext.jsの機能の一つ**で、URLとフォルダ構造を対応させる。
```text
src/
  app/
    layout.tsx          # 共通レイアウト
    page.tsx            # /
    login/
      page.tsx          # /login
    profile/
      [username]/
        page.tsx        # /profile/任意のユーザー名
```
`app`や`login`は**ディレクトリ＝フォルダ**。スラッシュで区切る`src/app/login/page.tsx`がパス。`page.tsx`はNext.jsがページとして認識するファイル。`layout.tsx`は共有レイアウト。`[username]`は動的セグメント。フォルダだけ作っても必ず公開ページになるわけではない。画像の`alt`属性は代替テキストだが、シーケンス図の`alt`はAlternativeの分岐を示す記号で無関係。

### 疑問：Server ComponentとClient Componentはどう違う？
最初に「どこでどんな仕事ができるか」で考える。Server Componentはサーバー側でデータ取得やUI構造の生成を行う。Client Componentは`useState`、クリック・入力イベントなどブラウザとの対話を実装できる。`"use client"`は境界を指定する宣言。**Client Componentも初回HTML生成にはサーバーが関わる場合がある**ので「絶対にブラウザでしか動かない」は誤り。

### 疑問：「サーバーで表示する」と言うのに、なぜブラウザもレンダリングする？
レンダリングが指す処理段階が違う。サーバーはHTMLなどの表示内容を生成し、ブラウザはその情報を読み取り、画面上の位置・形・色へ描画する。最初はHTMLとして見えていても、Reactのイベントがまだ接続されていない場合がある。**Hydration**は既存HTMLにReactの操作機能を結び付ける過程。`Link`で画面移動すると、共通画面を保ち、必要なRSC Payload等を取りに行くことがある。動作はキャッシュや事前生成によって異なる。

### 疑問：proxy.tsは認証を全部してくれる？
Proxyはリクエストの入口で必要に応じてリダイレクト等を行える仕組み。未ログインらしい利用者を`/login`へ誘導する例がある。ただし**Proxyのチェックや画面遷移だけでは権限の安全性は保証されない**。重要な処理はサーバー・DBでも認証・認可する。

## 5. サーバーとブラウザの仕事
App Routerのページ・レイアウトは既定で**Server Component**。サーバーでデータ取得・レンダリングできる。状態とイベントハンドラ、ブラウザAPIを使いたい部分は**Client Component**にする。`"use client"`が境界の宣言。Client Componentは初回表示用のHTML生成にサーバーも関与し得るため、「ブラウザだけで実行」と断言しない。

初回表示の模式図：
```text
ブラウザがURLへアクセス
  → Next.js（Proxyが対象要求に作用する場合あり）
  → Server Component等の表示処理
  → HTMLとReact用データが届きブラウザで描画
  → JavaScriptを読み込みHydration
  → ボタン・フォームが操作可能になる
```
**Hydration**はサーバーで生成したHTMLにReactのイベント処理等を結び付ける過程。**RSC Payload**はReact Server Componentツリーなどを表現したデータ。`Link`による後続のナビゲーションでは、ページ全体の再読込を避け必要なデータを取得して表示更新できる。データがPrefetch（事前取得）される場合もある。キャッシュ・事前生成・動的処理により詳細は変わる。

**Proxy**：Next.js 16では旧Middlewareの名称がProxyとなった。`src/proxy.ts`などでリクエスト処理前にリダイレクト・ヘッダー変更等を実施できるが、最終的な認証・認可をこれだけに頼らない。**リダイレクト**は例：未ログイン時に`/login`へ移動させる仕組み。**レンダリング**は表示内容を生成すること。

### 疑問：「リダイレクト」「レンダリング」「イベント処理」は何が違う？
ログインしていないユーザーがマイページへ行くとき別のURLに誘導するのが**リダイレクト**。表示内容を生成するのが**レンダリング**。ユーザーのクリックやキー入力など、起こった出来事に応じて関数を実行するのが**イベント処理**。どれもフレームワーク自体ではなく、フレームワークやライブラリの助けを借りて実現する処理・機能。

### 疑問：図の`alt [成功]`や`alt [失敗]`は画像の代替テキスト？
**違う。** UMLのシーケンス図では`alt`はAlternative（代替分岐）で、処理が成功した場合と失敗した場合のように条件別の経路を表す。`if/else`に近い。一方、HTMLの`<img alt="説明文">`は画像を説明するテキスト。同じ表記でも役割は別。

## 6. 画面遷移・イベント・実例
説明用コード：
```tsx
"use client";
import { useState } from "react";
export default function TopicForm() {
  const [title, setTitle] = useState("");
  return <form onSubmit={e => { e.preventDefault(); alert(title); }}>
    <input value={title} onChange={e => setTitle(e.target.value)} />
    <button type="submit">投稿</button>
  </form>;
}
```
この例は送信イベントを受け取りダイアログを出すだけで、投稿保存はしない。本当の投稿なら、入力検証→認証・認可→サーバー処理→DB保存→応答の設計が要る。HTMLの`alt`は画像説明、シーケンス図の`alt [成功]/[失敗]`は条件分岐（`if/else`に近い）。図の`loop`は繰返し、`opt`は条件付き処理、`par`は並行表現。

## 7. 確認問題
1. `app/settings/page.tsx` のURLは？ → `/settings`。
2. `useState`が変えた数値は自動的にDBへ保存される？ → いいえ、別の保存処理が必要。
3. `"use client"`の役割は？ → クライアント側の機能を必要とするコンポーネントの境界を示す。
4. TypeScriptの`interface`を書けば不正なHTTP入力も安全？ → いいえ、実行時の検証が別途必要。
5. HTMLの`alt`とシーケンス図の`alt`は？ → 前者は代替テキスト、後者は代替分岐。

## 関連教材
- [Web・ソフトウェアの全体像](web-foundations-and-terminology.md)：概念の分類とブラウザ。
- [認証・データベース・Docker](web-security-database-docker.md)：投稿保存・ログイン・実行環境。

## 参考文献・検証
- Next.js, [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)（ページ規約；2026-10-16参照）。
- Next.js, [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)（両コンポーネントとHydration、2026-10-16確認）。
- Next.js, [Proxy](https://nextjs.org/docs/app/getting-started/proxy)（Middlewareの改称、用途と制限、2026-10-16確認）。
- React, [Learn](https://react.dev/learn)（コンポーネントとState；関連する一次資料、個々の節を完全には照合していない）。
- TypeScript, [Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)（関連する一次資料、個々の節を完全には照合していない）。

## 改訂履歴
- 2026-10-20：新ルールに合わせて実際の再質問・誤解・「なぜそうなる？」への回答を各章に統合。既存記述は維持し、外部資料の追加検証は未実施。
- 2026-10-16：基礎文法、型、コンポーネント、App Router、描画・Hydration、シーケンス図のaltまで統合。
