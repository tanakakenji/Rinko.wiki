## **1. はじめに：なぜリファクタリングを学ぶのか？**

皆さん、こんにちは。本日の講義では「リファクタリング」について、具体的なコードの例を通して学んでいきます。

教科書的に「リファクタリングとは何か」という原則から説明することもできますが、多くの場合、退屈に感じてしまうものです。そこで、この講義では**まず動いているコードを見て、それを一歩ずつ改善していくプロセスを体験する**ことから始めます。例を見ることで、リファクタリングがなぜ必要なのか、そしてどのように役立つのかを肌で感じることができるでしょう。

## **2. 題材となるプログラムの紹介**

今回、私たちが扱うのは、ある劇団の請求書を作成するプログラムです。

この劇団は、顧客からの依頼に応じて「悲劇」や「喜劇」といった演劇を上演します。料金は、演劇の種類と観客の数によって決まります。また、常連客を増やすために、料金とは別に「ボリューム特典」としてポイントを付与する仕組みもあります。

### **2.1. データ構造**

このプログラムでは、演劇の情報と請求の情報を **JSON** という形式のファイルで管理しています。

> **【初心者向け解説】JSONとは？**
> JSON (JavaScript Object Notation) は、データを表現するための一つの書き方（フォーマット）です。`"key": "value"` のように、項目名と値をペアで記述するのが特徴で、人間にもコンピュータにも分かりやすいことから、広く使われています。

**演劇データ (`plays.json`)**
どの演劇がどんな種類（悲劇か喜劇か）なのかを定義しています。

```json
{
  "hamlet": {"name": "Hamlet", "type": "tragedy"},
  "as-like": {"name": "As You Like It", "type": "comedy"},
  "othello": {"name": "Othello", "type": "tragedy"}
}
```

**請求データ (`invoices.json`)**
どの顧客（`customer`）が、どの演劇（`playID`）を、何人の観客（`audience`）で上演したかの記録です。

```json
[
  {
    "customer": "BigCo",
    "performances": [
      {
        "playID": "hamlet",
        "audience": 55
      },
      {
        "playID": "as-like",
        "audience": 35
      },
      {
        "playID": "othello",
        "audience": 40
      }
    ]
  }
]
```

## **3. リファクタリング前のコード（スタート地点）**

そして、こちらが請求書の内容を文字列として生成するプログラムの全体像です。このコードが私たちの「スタート地点」となります。

> **【初心者向け解説】コードの基本要素**
> *   `function`：特定の処理をまとめたもので、ここでは `statement` という名前の関数です。
> *   `let`, `const`：変数を宣言するためのキーワードです。`let` は後から値を変更できますが、`const` は一度入れた値を変更できません。
> *   `for (let perf of invoice.performances)`：`invoice.performances` というリストの中から、上演記録を一つずつ `perf` という変数に取り出して繰り返し処理を行います。
> *   `switch (play.type)`：`play.type` の値（"tragedy" や "comedy"）によって、処理を分岐させています。
> *   `Intl.NumberFormat(...)`：数値をドル表記のような特定の書式（フォーマット）の文字列に変換するための、JavaScriptの便利な機能です。

```javascript
function statement (invoice, plays) {
  let totalAmount = 0;
  let volumeCredits = 0;
  let result = `Statement for ${invoice.customer}\n`;
  const format = new Intl.NumberFormat("en-US",
                        { style: "currency", currency: "USD",
                          minimumFractionDigits: 2 }).format;

  for (let perf of invoice.performances) {
    const play = plays[perf.playID];
    let thisAmount = 0;

    switch (play.type) {
    case "tragedy":
      thisAmount = 40000;
      if (perf.audience > 30) {
        thisAmount += 1000 * (perf.audience - 30);
      }
      break;
    case "comedy":
      thisAmount = 30000;
      if (perf.audience > 20) {
        thisAmount += 10000 + 500 * (perf.audience - 20);
      }
      thisAmount += 300 * perf.audience;
      break;
    default:
        throw new Error(`unknown type: ${play.type}`);
    }

    // ボリューム特典のポイントを加算
    volumeCredits += Math.max(perf.audience - 30, 0);
    // 喜劇のときは10人につき、さらにポイントを加算
    if ("comedy" === play.type) volumeCredits += Math.floor(perf.audience / 5);

    // 注文の内訳を出力
    result += `  ${play.name}: ${format(thisAmount/100)} (${perf.audience} seats)\n`;
    totalAmount += thisAmount;
  }
  result += `Amount owed is ${format(totalAmount/100)}\n`;
  result += `You earned ${volumeCredits} credits\n`;
  return result;
}
```

このコードを先ほどのデータで実行すると、以下のような請求書が出力されます。正常に動作はしていますね。

```
Statement for BigCo
  Hamlet: $650.00 (55 seats)
  As You Like It: $580.00 (35 seats)
  Othello: $500.00 (40 seats)
Amount owed is $1,730.00
You earned 47 credits
```

## **4. なぜこのコードをリファクタリングするのか？**

「プログラムは動いているのだから、何が問題なの？」と思うかもしれません。

確かに、コンピュータはこのコードを問題なく実行できます。しかし、**このコードを将来変更する必要が出てきたとき、困るのは人間です。**

例えば、次のような変更要求が来たとしましょう。
1.  **請求書をHTML形式で出力したい。**
2.  **「史劇」や「牧歌劇」など、新しい演劇の種類を追加したい。**

現状のコードは、すべての計算ロジックが `statement` という一つの大きな関数に詰め込まれています。この状態で新しい機能を追加しようとすると、コードはさらに複雑になり、どこを変更すればよいか理解するのが難しくなります。その結果、間違えてバグを埋め込んでしまう可能性が非常に高くなります。

> 💡 **構造的に機能を追加しにくいプログラムに新規機能を追加しなければならない場合には、まず機能追加が簡単になるようにリファクタリングをしてから追加すること。**

良いプログラムとは、ただ動くだけでなく、**将来の変更が容易で、人間にとって理解しやすい構造を持っているプログラム**なのです。そのために、私たちはリファクタリングを行います。

## **5. リファクタリングの実践**

### **5.1. 第一歩：テストの準備**

リファクタリングを始めるとき、最初に行うことは常に同じです。それは**「しっかりとしたテスト群を用意すること」**です。

リファクタリングはコードの振る舞いを変えずに内部構造を改善する作業ですが、人間がやる以上、間違いは起こり得ます。変更によって意図せずプログラムを壊してしまう（バグを生む）ことを防ぐために、変更を加えるたびにテストを実行し、何も壊れていないことを確認できるようにします。これが安全にリファeクタリングを進めるための命綱になります。

### **5.2. `statement` 関数の分割：関数の抽出 (Extract Function)**

では、いよいよコードに手を入れていきましょう。最初のステップとして、この巨大な `statement` 関数を、より小さく意味のある単位に分割していきます。

まず、`switch` 文で演目ごとの料金を計算している部分に注目します。この「料金計算」という一つのまとまった処理を、別の関数として切り出してみましょう。この手法を**「関数の抽出 (Extract Function)」**と呼びます。

```javascript
// 【変更前】statement関数の一部
switch (play.type) {
case "tragedy":
  thisAmount = 40000;
  if (perf.audience > 30) {
    thisAmount += 1000 * (perf.audience - 30);
  }
  break;
// ... (以下略)
```

この部分を `amountFor` という新しい関数に切り出します。

```javascript
// 【変更後】amountFor関数として抽出
function amountFor(perf, play) {
  let thisAmount = 0;
  switch (play.type) {
  case "tragedy":
    thisAmount = 40000;
    if (perf.audience > 30) {
      thisAmount += 1000 * (perf.audience - 30);
    }
    break;
  case "comedy":
    thisAmount = 30000;
    if (perf.audience > 20) {
      thisAmount += 10000 + 500 * (perf.audience - 20);
    }
    thisAmount += 300 * perf.audience;
    break;
  default:
    throw new Error(`unknown type: ${play.type}`);
  }
  return thisAmount; // 計算結果を返す
}
```

そして、元の `statement` 関数から、この新しい `amountFor` 関数を呼び出すように変更します。

```javascript
// 【変更後】statement関数
function statement (invoice, plays) {
  // ... (前略)
  for (let perf of invoice.performances) {
    const play = plays[perf.playID];
    // ★★★ ここが変更点 ★★★
    let thisAmount = amountFor(perf, play);
    // ... (後略)
  }
  // ... (後略)
  return result;
}
```

これで、料金計算のロジックが一つの場所にまとまり、`statement` 関数は少しスッキリしました。この小さな変更が終わったら、**すぐにテストを実行**して、何も壊れていないことを確認します。

### **5.3. 可読性の向上：変数名を分かりやすくする**

次に、抽出した `amountFor` 関数をさらに分かりやすくしていきましょう。

プログラミングにおいて、**変数名や関数名はコードの「意図」を伝える非常に重要な要素**です。

> 💡 **コンパイラがわかるコードは誰にでも書ける。すぐれたプログラムは人間にとってわかりやすいコードを書く。**

まず、`amountFor` 関数内の変数 `thisAmount` を `result` に変更します。関数の処理結果を返す変数の名前を `result`（結果）に統一することで、「この変数が関数の返り値だな」と一目でわかるようになります。

```javascript
// 【変更後】変数名をresultに変更
function amountFor(perf, play) {
  let result = 0; // ← thisAmountからresultに変更
  switch (play.type) {
  case "tragedy":
    result = 40000; // ← thisAmountからresultに変更
    // ... (以下、同様にすべてresultに変更)
  }
  return result; // ← thisAmountからresultに変更
}
```

さらに、引数（関数に渡す値）の名前も分かりやすくしましょう。`perf` を `aPerformance` に変更します。`performance` という型（種類）の変数であることが名前に含まれていると、コードを読む人がその変数が何者なのかを理解しやすくなります。

```javascript
// 【変更後】引数名をaPerformanceに変更
function amountFor(aPerformance, play) { // ← perfからaPerformanceに変更
  let result = 0;
  switch (play.type) {
  case "tragedy":
    result = 40000;
    if (aPerformance.audience > 30) { // ← perfからaPerformanceに変更
      result += 1000 * (aPerformance.audience - 30); // ← perfからaPerformanceに変更
    }
    break;
  // ... (以下、同様にすべてaPerformanceに変更)
  }
  return result;
}
```

このような地道な名前の変更が、コードの可読性を大きく向上させます。変更のたびにテストを実行するのを忘れずに。

### **5.4. 依存関係の排除：`play` 変数を削除する**

`amountFor(aPerformance, play)` 関数をもう一度見てみましょう。この関数は `aPerformance` と `play` の二つの情報を必要としています。

しかし、よく考えると `play` の情報は `aPerformance`（上演記録）から取得できます (`plays[aPerformance.playID]`)。つまり、`play` をわざわざ引数として渡す必要はないのです。このように不要な引数は、コードを不必要に複雑にする原因になるため、取り除いていきましょう。

まず、`aPerformance` から `play` を取得するための小さな関数 `playFor` を作ります。

```javascript
// 【新規追加】playを取得するためのヘルパー関数
function playFor(aPerformance) {
  return plays[aPerformance.playID];
}
```

次に、この新しい関数を使って `statement` 関数内の `play` 変数を置き換えます。

```javascript
// 【変更後】statement関数
function statement (invoice, plays) {
  // ... (前略)
  for (let perf of invoice.performances) {
    // ★★★ ここが変更点 ★★★
    const play = playFor(perf); // 新しい関数でplayを取得
    let thisAmount = amountFor(perf, play);
    // ... (後略)
  }
  // ... (後略)
}
```

最後に、`play` 変数そのものをなくしてしまいます（**変数のインライン化**）。`playFor(perf)` を直接 `amountFor` に渡すようにします。

```javascript
// 【変更後】さらにスッキリさせたstatement関数
function statement (invoice, plays) {
  // ... (前略)
  for (let perf of invoice.performances) {
    // ★★★ ここが変更点 ★★★
    let thisAmount = amountFor(perf, playFor(perf)); // play変数をインライン化
    // ... (後略)
  }
  // ... (後略)
}
```

拝見しました。マーティン・ファウラー氏の名著「リファクタリング」の第1章ですね。素晴らしい教材です。

では、前回の講義の続きとして、この本の内容に沿ってリファクタリングのプロセスをさらに進めていきましょう。ボリューム特典の計算部分から始め、最終的に計算と出力のロジックを完全に分離するところまでを解説します。

---

## **【改善・加筆版】リファクタリング講座（続き）**

前回は、巨大な `statement` 関数から料金計算ロジックを `amountFor` 関数として抽出し、依存関係を整理するところまで進みました。今回は、残りの計算ロジックを抽出し、最終的にこのプログラムが抱える根本的な問題である「計算」と「出力」の分離に挑みます。

### **5.6. ボリューム特典ポイント計算の抽出**

`statement` 関数の中には、まだ料金計算以外のロジックが残っています。ボリューム特典のポイントを計算している部分です。これも `amountFor` と同じように、**「関数の抽出 (Extract Function)」**を使って別の関数に切り出しましょう。

```javascript
// 【変更前】statement関数の一部
// ボリューム特典のポイントを加算
volumeCredits += Math.max(aPerformance.audience - 30, 0);
// 喜劇のときは10人につき、さらにポイントを加算
if ("comedy" === aPlay.type) volumeCredits += Math.floor(aPerformance.audience / 5);
```

この部分を `volumeCreditsFor` という新しい関数に切り出します。

```javascript
// 【変更後】volumeCreditsFor関数として抽出
function volumeCreditsFor(aPerformance, aPlay) {
  let result = 0;
  result += Math.max(aPerformance.audience - 30, 0);
  if ("comedy" === aPlay.type) result += Math.floor(aPerformance.audience / 5);
  return result;
}
```

そして、`statement` 関数内のループでこの新しい関数を呼び出すように変更します。

```javascript
// 【変更後】statement関数
function statement (invoice, plays) {
  let totalAmount = 0;
  let volumeCredits = 0;
  // ... (前略) ...
  for (let aPerformance of invoice.performances) {
    const aPlay = playFor(aPerformance, plays);
    let thisAmount = amountFor(aPerformance, aPlay); // 前回までのリファクタリング
    
    // ★★★ ここが変更点 ★★★
    volumeCredits += volumeCreditsFor(aPerformance, aPlay);

    result += `  ${aPlay.name}: ${format(thisAmount/100)} (${aPerformance.audience} seats)\n`;
    totalAmount += thisAmount;
  }
  // ... (後略) ...
}
```

これで `for` ループの中身は、個々の計算を行う関数を呼び出し、その結果を合計していくという、より抽象度の高い処理になりました。一つ一つの計算の具体的な方法は、それぞれの関数を見ればわかるようになっています。

### **5.7. 一時変数の課題とループの分割**

`statement` 関数内には、`totalAmount` と `volumeCredits` という一時変数が存在します。これらの変数はループの中で値を蓄積（+=）していくために使われています。このような変数は、処理が長くなると追跡が難しくなり、バグの原因となりがちです。

そこで、合計金額と合計ポイントを計算するロジックを、それぞれ別の関数にまとめてしまいましょう。

```javascript
// 【新規追加】合計金額を計算する関数
function totalAmount(invoice, plays) {
  let result = 0;
  for (let aPerformance of invoice.performances) {
    const aPlay = playFor(aPerformance, plays);
    result += amountFor(aPerformance, aPlay);
  }
  return result;
}

// 【新規追加】合計ボリューム特典を計算する関数
function totalVolumeCredits(invoice, plays) {
  let result = 0;
  for (let aPerformance of invoice.performances) {
    const aPlay = playFor(aPerformance, plays);
    result += volumeCreditsFor(aPerformance, aPlay);
  }
  return result;
}
```

これらの関数を使うことで、`statement` 関数からループ内で値を蓄積していた変数をなくすことができます。

```javascript
// 【変更後】statement関数
function statement (invoice, plays) {
  let result = `Statement for ${invoice.customer}\n`;
  const format = new Intl.NumberFormat("en-US",
                        { style: "currency", currency: "USD",
                          minimumFractionDigits: 2 }).format;

  for (let aPerformance of invoice.performances) {
    const aPlay = playFor(aPerformance, plays);
    // 注文の内訳を出力
    result += `  ${aPlay.name}: ${format(amountFor(aPerformance, aPlay)/100)} (${aPerformance.audience} seats)\n`;
  }

  // ★★★ ここが変更点 ★★★
  result += `Amount owed is ${format(totalAmount(invoice, plays)/100)}\n`;
  result += `You earned ${totalVolumeCredits(invoice, plays)} credits\n`;
  return result;
}
```

`statement` 関数から合計値を計算する責任が取り除かれ、この関数は主に「請求書の文字列を組み立てる」ことに専念する形に近づきました。

---

## **6. 最大の関門：計算と出力の分離（フェーズの分離 - Split Phase）**

さて、ここからがこのリファクタリングの核心です。
当初の課題を思い出してください。「**請求書をHTML形式で出力したい**」という要求がありました。

現在の `statement` 関数は、「請求に必要なデータを計算する処理」と「そのデータをテキスト形式の文字列に整形する処理」が、`for` ループの中で密接に絡み合っています。このままでは、HTML版を作るには `statement` 関数を丸ごとコピーして `htmlStatement` 関数を作り、文字列の組み立て部分を `<b>` や `<p>` タグに書き換えるしかありません。これはコードの重複を生み、将来の修正を2倍大変にしてしまいます。

この問題を解決する強力な手法が**「フェーズの分離 (Split Phase)」**です。
1.  **第1フェーズ：** 請求書の出力に必要なすべての**データを計算し、中間データ構造にまとめる**。
2.  **第2フェーズ：** その中間データ構造を受け取り、**指定された形式（テキストやHTML）で出力する**。

### **6.1. 中間データ構造を作る**

まず、計算ロジックをすべて詰め込んだ `createStatementData` という関数を作ります。この関数は、`statement` 関数に渡されていた `invoice` と `plays` を受け取り、整形に必要なすべての情報を含んだオブジェクトを返します。

```javascript
function createStatementData(invoice, plays) {
  const statementData = {};
  statementData.customer = invoice.customer;
  statementData.performances = invoice.performances.map(enrichPerformance);
  statementData.totalAmount = totalAmount(statementData);
  statementData.totalVolumeCredits = totalVolumeCredits(statementData);
  return statementData;

  function enrichPerformance(aPerformance) {
    const result = Object.assign({}, aPerformance); // 元のデータを汚さないようにコピー
    result.play = playFor(result, plays);
    result.amount = amountFor(result, result.play);
    result.volumeCredits = volumeCreditsFor(result, result.play);
    return result;
  }
  
  function playFor(aPerformance, plays) { /* ... */ }
  function amountFor(aPerformance, aPlay) { /* ... */ }
  function volumeCreditsFor(aPerformance, aPlay) { /* ... */ }

  function totalAmount(data) {
    return data.performances
      .reduce((total, p) => total + p.amount, 0);
  }
  
  function totalVolumeCredits(data) {
    return data.performances
      .reduce((total, p) => total + p.volumeCredits, 0);
  }
}
```
> **ポイント：**
> * `enrichPerformance` というヘルパー関数を作り、上演情報(`performance`)に演劇情報(`play`)や料金(`amount`)などを追加しています。
> * これまで作ってきたヘルパー関数 (`playFor`, `amountFor` など) をこの `createStatementData` の中で使います。
> * 合計値の計算も、中間データ `statementData` を使って行うように変更しました。

### **6.2. 新しいデータ構造を使って `statement` 関数を書き換える**

計算フェーズが `createStatementData` に完全に分離されたので、元の `statement` 関数は、この関数を呼び出し、返ってきたデータオブジェクトを使って文字列を組み立てるだけの、非常にシンプルな「レンダリング（描画）」関数になります。

```javascript
function statement (invoice, plays) {
  return renderPlainText(createStatementData(invoice, plays));
}

function renderPlainText(data) {
  let result = `Statement for ${data.customer}\n`;
  const format = new Intl.NumberFormat("en-US",
                        { style: "currency", currency: "USD",
                          minimumFractionDigits: 2 }).format;

  for (let aPerformance of data.performances) {
    result += `  ${aPerformance.play.name}: ${format(aPerformance.amount/100)} (${aPerformance.audience} seats)\n`;
  }

  result += `Amount owed is ${format(data.totalAmount/100)}\n`;
  result += `You earned ${data.totalVolumeCredits} credits\n`;
  return result;
}
```

見事に「計算ロジック」と「出力ロジック」が分離できました！

### **6.3. HTML版の請求書を簡単に追加する**

この構造の真価が問われる時です。HTML版の請求書を追加してみましょう。

```javascript
function htmlStatement(invoice, plays) {
  return renderHtml(createStatementData(invoice, plays));
}

function renderHtml(data) {
  let result = `<h1>Statement for ${data.customer}</h1>\n`;
  result += "<table>\n";
  result += "<tr><th>play</th><th>seats</th><th>cost</th></tr>\n";
  const format = new Intl.NumberFormat("en-US",
                        { style: "currency", currency: "USD",
                          minimumFractionDigits: 2 }).format;

  for (let aPerformance of data.performances) {
    result += `  <tr><td>${aPerformance.play.name}</td><td>${aPerformance.audience}</td>`;
    result += `<td>${format(aPerformance.amount/100)}</td></tr>\n`;
  }
  result += "</table>\n";
  result += `<p>Amount owed is <em>${format(data.totalAmount/100)}</em></p>\n`;
  result += `<p>You earned <em>${data.totalVolumeCredits}</em> credits</p>\n`;
  return result;
}
```

どうでしょうか。**計算ロジックである `createStatementData` を一切変更することなく、再利用して**、新しい `renderHtml` 関数を追加するだけで、HTML版の出力機能が実現できました。これこそが、リファクタリングがもたらす「変更のしやすさ」という大きなメリットです。

---
## **7. 最終章：ポリモーフィズムによる条件記述の置き換え**

まだ改善の余地はあります。`amountFor` 関数の中にある `switch` 文です。

```javascript
// amountFor関数の一部
switch (aPlay.type) {
case "tragedy":
  // ...
case "comedy":
  // ...
}
```
新しい演劇の種類（例えば「史劇(history)」）が追加されるたびに、この `switch` 文に `case` を追加しなければなりません。これは変更に対して開いており（修正が必要）、閉じていない（拡張が容易でない）状態です。

この問題を解決するのが**「ポリモーフィズムによる条件記述の置き換え (Replace Conditional with Polymorphism)」**です。演劇の種類ごとに異なる計算ロジックを、それぞれの責務を持つクラスにカプセル化（閉じ込める）します。

1.  演劇の種類ごとに計算を行う `Calculator` クラスを作成する（`TragedyCalculator`, `ComedyCalculator`）。
2.  `createStatementData` の中で、`switch`文の代わりに、演劇の種類に応じた適切な `Calculator` のインスタンスを生成するファクトリ関数を呼び出す。
3.  料金やポイントの計算は、そのインスタンスに任せる。

このリファクタリングを適用すると、新しい演劇の種類が追加されても、`HistoryCalculator` という新しいクラスを追加するだけで済み、既存の `createStatementData` や他のクラスを一切変更する必要がなくなります。

（※この部分はオブジェクト指向設計の深い領域に入るため、本日の講義では「このような次のステップがある」という紹介に留めます。）

## **本日のまとめ**

本日は、リファクタリングの中盤から核心部分を学びました。

1.  **小さな関数の抽出を続ける**: `volumeCreditsFor` のように、責務が明確な部分はどんどん関数に切り出す。
2.  **一時変数をなくす**: ループ内で値を蓄積する変数は、合計値を計算する専用の関数を作ることで排除できる。
3.  **フェーズの分離 (Split Phase)**: これが最も重要です。「計算」と「出力」という２つの異なる関心事を完全に分離することで、コードの再利用性が劇的に向上し、新しい機能（HTML出力）の追加が非常に容易になりました。
4.  **次のステップへの展望**: `switch` 文のような条件分岐は、ポリモーフィズムを使うことで、さらに柔軟で拡張性の高い設計に改善できる。

最初の巨大で変更が困難だった `statement` 関数が、一連の小さなリファクタリングを積み重ねることで、役割分担が明確で、変更に強い構造に生まれ変わっていく過程を体験できたかと思います。これがリファクタリングの力です。