---
title: "私はLeanで定理証明がしたいがすべてが分からん"
date: 2026-12-19
description: 分からんなりにAIに聞いたりして、自分でもちょっとだけ書いてみた。
tags: [Lean, Java, テスト]
---

## Lean、流行ってるらしいじゃん？

なんかよく分からんけど、定理証明？というもので、アプリケーションのバグや法律の不具合を見つけることができるだのなんだの。　をネットニュースで見た。　詳しくは分からん。<br>
SNSでなんやかんや話題になって、数学を理解していないのに、AIにそれを使わせることの是非みたいな話がごく一部で起きてた。<br>
法律のことはもっとよく分からんが、プログラミングのことはある程度知ってる。　だけど数学があまり得意ではない上に、テストコードを書くことすらたまにさぼる私は、完全に蚊帳の外にいる気持ちでいる。


というわけで結論だけ先に書くと、Leanの自動チェックは大変便利で、主要ロジックだけでもLeanの自動チェックをつまみ食いして美味しい思いをしたいけど、「書かれた定義が数学的に正しいかはチェックできる。しかしその定義は私たちが望んだ仕様と一致しているかはチェックしてくれない。」というLeanの特徴を踏まえ、仕様変更の度にLeanのコードもメンテナンス必須であり、Leanのコードも保守しますか？　ということなので付き合い方に気をつけようね。　となりました。

ただ、AIにLean書かせれば万事解決みたいな感じはいやなので、分からんことをAIに相談しながら、ある程度理解を深めることにしました。

## Leanに対する私の理解

事前に知っていたこととして、Leanという言語自体は以前から知っていましたが、本当に名前だけ知ってた程度です。

Leanは、定理証明支援系といった分類の言語に当たるとのこと。

Haskellなどの普通？の関数型言語だと、「入力がIntなら、出力もIntになる」というような型（データの種類）のチェックはめちゃくちゃ強い。<br>
でも「出力は絶対に0以上になる」といった値の中身の仕様までは標準では証明できない。

Lean（定理証明支援系）は、「値の中身の仕様（定理）そのものを『型』として書けるようにした言語」という理解で問題なさそうで、この型を「依存型（Dependent Type）」と言うらしい。<br>
「強力な型チェックで、数学的な証明までもコンパイラでチェックできる関数型言語」という認識で良さそう。

という感じの理解をしております。　間違っててもツッコミは不要です。

## 実際に使ってみた

以前、いろいろあって開発を止めていた占いアプリがPrivateリポジトリにいます。
占いといいながらも裏では、統計的な計算処理や条件分岐が複雑化していました。<br>
この複雑さが開発止めた原因ではなく、利益が出せなさそうという点から止めていたやつです。

開発を止めた時点での、テストケースが以下の通り。

- `Vitest`（`npm test`）: 95ファイル / 1,403テスト（内部ループで10万件超の日付・外部参照を検証）

たかが占いでここまでテストケース書いてるのかと言われると、それぐらいの計算ロジックや条件分岐があるってことです。
で、これらのテストは、オールグリーンでした。

それからLeanで定理証明による不具合検査をはじめて、Leanの証明で直接見つかったものが3件、Lean用の仕様に落とし込む監査の過程で見つかったものが7件あった次第です。<br>
後者はそもそもの仕様の不具合だったりするので、今回の話とは若干ズレているかもしれません。

意外と少ない？と思うかもしれませんが、数回のチェックでこれだけ見つかっており、おそらくまだ出てきそうです。

別のプロジェクトで、ビンパッキング問題向けのアルゴリズムの実装（未完成）に関して、Leanによる不具合探査をやらせてみましたが、こちらはいまのところ不具合を発見できていません。<br>
本当のところはこちらのプロジェクトのほうの不具合を探したかったけれど、探させ方が悪いのかもしれないので、もうちょっと勉強してから改めて探してみようと思っています。


## 不具合が見つかる仕組み

よく書く普通のテストをサンプリングのような抜き打ち検査として例えて考えてみます。

サンプリングは、たとえばリンゴの出荷作業において、たくさんあるリンゴの中から10個程度ランダムに食べ、「10個全部甘かったから出荷OK！」とするやり方です。<br>
この検査、11個目に味の悪いリンゴが混ざっている可能性は、どれだけがんばってもゼロになりません。

Leanの定理証明は、設計図の数学的な完全チェックになります。<br>
「温度や湿度などの環境、土の状態、品種、肥料の配合、収穫の基準など、数値化可能な情報をすべて揃えれば、理論上味の悪いリンゴは1個も生まれない」ことを数式で証明してしまうやり方です。<br>
これならリンゴを1個も食べなくても、無限にあるすべてのケースで味の悪いリンゴがないと言い切れます。<br>
（現実はそんなに甘くねぇよ！　リンゴだけにね！！　ってお怒りの農家の方はごめんなさい、たとえ話です。）


Leanは「証明をする道具」です。これを利用すると「証明しようとして行き詰まった場所 → 不具合が潜んでいる場所」ということが言えてしまうのです。

プログラムの仕様を定理（絶対にこうなるはず）と宣言してパズルを解き始めると、「この条件のとき、証明できないよ？」ということが分かります。<br>
これが、人間が見落としていた計算ミスや条件分岐の漏れ、つまり不具合になります。

## サンプルコードで考えてみる

サンプルコードと言いながら、たとえばJavaで書いたコードそのものをLeanに読み込ませて自動で不具合を見つけるわけではありません。

実務や検証では、モデル化という流れを取ります。

1. Javaプログラムの中から、「不具合を見つけたい核心のロジック」を抜き出す
2. ロジックを、Leanのコード（数式に近い形）にがんばって書き写す
3. 「計算結果は必ず0以上になる」「すべての条件分岐で漏れがない」といった守るべき仕様をLeanで書く
4. Leanにチェックしてもらい仕様を守らない不具合がないか探す
5. 不具合が見つかったら証明できるようになるまでロジックを直す
6. 証明が完了し、安全が確認できたロジックをJavaのコードに反映する

仕様チェッカー、あるいは、既存コードの仕様検査機としてLeanを使うイメージが近そうです。

Leanのコードは、以下のサイトからWeb上で試せるので、試してみると良いかもしれません。

- <a href="https://live.lean-lang.org/" target="_blank">Lean Web</a>

### 「割引後の価格を計算するJavaメソッド」

以下のような仕様で考えてみます。

- 会員（`isMember`）なら500円引き
- さらに、購入金額が3,000円以上なら追加で1,000円引き
- 最終的な価格は絶対0円未満になってはいけない

```java
public class PriceCalculator {
  public static int calcFinalPrice(int price, boolean isMember) {
    int discount = 0;
    if (isMember) {
      discount += 500;
    }
    if (price >= 3000) {
      discount += 1000;
    }
    return price - discount;
  }
}
```

これに対して、これに対して、以下の3つのテストを書いたとします。

- calcFinalPrice(5000, true) → 3500 （OK！）
- calcFinalPrice(2000, false) → 2000 （OK！）
- calcFinalPrice(1000, true) → 500 （OK！）


テストはオールグリーンになります。<br>
でも、`price = 300`、`isMember = true` のとき、結果は`-200円`になってしまいます。

普通に気づきやすい例ではありますが、これからさらにフラグが増えたりして条件が複雑化すると、すべての組み合わせに対してテストケースに書くのはほぼ不可能になってしまいます。<br>
現に上の例でテストケース漏れてますし。

JavaのコードをLeanに書き起こします。

```lean
-- Javaの calcFinalPrice と同じロジック
def calcFinalPrice (price : Int) (isMember : Bool) : Int :=
  let d1 := if isMember then 500 else 0
  let d2 := if price >= 3000 then 1000 else 0
  price - (d1 + d2)

-- 「元の価格が0以上なら、割引後も絶対に0以上になる」という定理
theorem price_is_never_negative (price : Int) (isMember : Bool) (h : price >= 0) :
    calcFinalPrice price isMember >= 0 := by
  -- Leanの自動証明機能（omega）に丸投げ
  unfold calcFinalPrice
  dsimp -- d1, d2 を展開
  -- 2つのif文を全4パターンに分解して、全部まとめてチェック
  split <;> split <;> omega
```

これを実行すると、Leanはエラーを吐いて止まります。<br>
エラーは「isMember = true で price < 500 のとき、price - 500 >= 0 が証明できない」といった内容です。

では、これを修正します。

```lean
def calcFinalPriceFixed (price : Int) (isMember : Bool) : Int :=
  let d1 := if isMember then 500 else 0
  let d2 := if price >= 3000 then 1000 else 0
   -- max 0 を追加
  max 0 (price - (d1 + d2))

theorem price_is_never_negative_fixed (price : Int) (isMember : Bool) (h : price >= 0) :
    calcFinalPriceFixed price isMember >= 0 := by
  -- Leanの自動証明機能（omega）に丸投げ
  unfold calcFinalPriceFixed
  dsimp -- d1, d2 を展開
  -- 2つのif文を全4パターンに分解して、全部まとめてチェック
  split <;> split <;> omega
```

「戻り値を0未満なら0にする」という処理を追加することで、エラーなく証明完了します。

あとはこれをJavaのコードに戻すだけ、ということです。

### 社内ドキュメントの「削除権限」チェック

こんな仕様のメソッドをJavaで作ることになったとします。

- ユーザー種別（Role）：ADMIN（管理者）、USER（一般）、GUEST（ゲスト）
- ドキュメントの状態（Status）：DRAFT（下書き）、PUBLISHED（公開済み）、ARCHIVED（アーカイブ済み）

守るべき仕様を以下に定めます。

- 管理者は基本的に削除できる
- 作成者（`isOwner`）は、「下書き」のときだけ削除できる
- 「後から追加された」横断的な仕様：「アーカイブ済み」のドキュメントは、監査ログとして残すため、管理者であっても絶対に削除できてはいけない

何となくこんな感じで実装してしまったとしましょう。

```java
enum Role { ADMIN, USER, GUEST }
enum DocStatus { DRAFT, PUBLISHED, ARCHIVED }

public class DocumentPermission {
  public static boolean canDelete(Role role, boolean isOwner, DocStatus status) {
    if (role == Role.ADMIN) {
      return true;
    }
    if (isOwner && status != DocStatus.PUBLISHED) {
      return true;
    }
    return false;
  }
}
```

すぐに気付ける不具合ではありますが、以下のような不具合があります。

1. `ADMIN`チェックを先頭に書いたせいで、`ARCHIVED`なのに管理者が削除できてしまう
2. `status != PUBLISHED`と書いたせいで、`ARCHIVED`なのに作成者が削除できてしまう
    - （こういうのは後から`ARCHIVED`ステータスが追加されたときによく起きる事故です）

Leanに書き写しましょう。

```lean
-- Javaの enum と同じ
inductive Role where
  | admin | user | guest
  deriving DecidableEq

inductive DocStatus where
  | draft | published | archived
  deriving DecidableEq

-- 不具合ありのJavaロジックをそのまま移植
def canDelete (role : Role) (isOwner : Bool) (status : DocStatus) : Bool :=
  if role == Role.admin then
    true
  else if isOwner && status != DocStatus.published then
    true
  else
    false

-- archived のときは、誰であっても必ず false になるはず
theorem archived_never_deletable (role : Role) (isOwner : Bool) :
    canDelete role isOwner DocStatus.archived = false := by
  -- すべての role と isOwner の組み合わせを総当たりでチェック
  cases role <;> cases isOwner <;> rfl
```

これをLeanで実行すると、以下のエラーが出ます。


- アーカイブ済みが削除できてしまう全パターン
  + `admin`の2パターン（作成者かどうかにかかわらず削除できてしまう）
  + `user`の作成者（`status != PUBLISHED`をすり抜けて削除できてしまう）
  + `guest`の作成者（`status != PUBLISHED`をすり抜けて削除できてしまう）

`cases`（場合分け）と`rfl`（左右が一致するか確認）で、全組み合わせの中からルール違反のパターンを漏れなく炙り出してくれます。

原因がわかったので、仕様どおりにロジックを直します。

```lean
def canDeleteFixed (role : Role) (isOwner : Bool) (status : DocStatus) : Bool :=
  if status == DocStatus.archived then
    false -- 最初にアーカイブ済みを弾く
  else if role == Role.admin then
    true
  else if isOwner && status == DocStatus.draft then
    true  -- 否定(!=)ではなく、明確に draft だけを許可
  else
    false

theorem archived_never_deletable_fixed (role : Role) (isOwner : Bool) :
    canDeleteFixed role isOwner DocStatus.archived = false := by
  cases role <;> cases isOwner <;> rfl
```

これでエラーが消えれば、あとはこの構造をそのままJavaに書き戻すだけで、事故の心配がないコードになります。

### 仕様変更が起こる度に行うこと

まずは変更された仕様をLeanに書き写す作業を行うと良さそうですね。

あれ？　Leanでのコードも書くということは、メンテナンスするコード、増えてね？？



## ふんわりまとめ

「Leanは数学の知識がないと……」と言われているのを見ましたが、それはそう。　という気持ちがあります。<br>
エラーなくコンパイルできることがつまり、仕様と一致しているというのは保証されないし、なんだかんだでLeanのコードを読まないといけません。

サンプルみたいな簡単なやつでも出てくる言葉が `theorem`（定理）、`lemma`（補題）、`⊢`（ゴール）、`∀`（すべての〜に対して）など、どうしても数学の文化圏の言葉になっていて、私はこの時点で正直近寄り難いと感じました。

かといって、最初にも書いたけど、定理証明による不具合検出は大変魅力的で、AIエージェントにプログラムをほぼ書かせるようになった今では「主要ロジックだけでもLeanの自動チェックをつまみ食いして美味しい思いをしたい」という願望があります。

そもそもLeanは書かれた定義が数学的に正しいかをチェックしてくれますが、「その定義は私たちが望んだ仕様と一致しているか」はチェックしてくれません。<br>
これでは結局今までのやり方とそう変わらんのではないかとまで感じてしまいます。

便利なものは便利に使いたい。　でも過度に期待し過ぎてもダメ、というふわふわスタンスでいればいいかなって思いました。

実際のプロジェクトでは、AIエージェントにLeanでの不具合さがしよろしくね！　をやっていたが、今回ちょっと勉強して、ちょっとだけ理解が進んだ気もするから、よしとしましょう。

詳しいツッコミはやめてね。　なんも分からんので。

