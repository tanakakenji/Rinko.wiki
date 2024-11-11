ハッシュ テーブル (一般にハッシュ マップと呼ばれる) は、連想配列抽象データ型を実装するデータ構造で、キーを値にマップできる構造です。ハッシュ テーブルは、要素のハッシュ関数を使用して、バケットまたはスロットの配列のインデックス (ハッシュ コードとも呼ばれます) を計算し、そこから目的の値を見つけることができます。検索中に、キーがハッシュされ、結果のハッシュは対応する値が格納されている場所を示します。

ハッシュは、空間と時間のトレードオフの最も一般的な例です。要素が存在するかどうかを判断するために毎回配列を線形検索する代わりに (O(n) の時間がかかります)、配列を 1 回走査してすべての要素をハッシュ テーブルにハッシュできます。要素が存在するかどうかを判断するには、要素をハッシュし、ハッシュ テーブルに存在するかどうかを確認するだけで済みます。平均で O(1) です。

ハッシュ衝突の場合、使用できる衝突解決手法はいくつかあります。面接で衝突解決手法の詳細について質問されることはほとんどありません。

- 個別のチェーン- 各値にリンク リストが使用され、衝突したすべての項目が格納されます。
- オープン アドレス指定- すべてのエントリ レコードはバケット アレイ自体に格納されます。新しいエントリを挿入する必要がある場合、ハッシュされたスロットから始めて、空きスロットが見つかるまで、プローブ シーケンスでバケットが検査されます。

## 学習
読み物
- [Taking Hash Tables Off The Shelf](https://medium.com/basecs/taking-hash-tables-off-the-shelf-139cbf4752f0), basecs
- [Hashing Out Hash Functions](https://medium.com/basecs/hashing-out-hash-functions-ea5dd8beb4dd), basecs
ビデオ
- [Core: Hash Tables](https://www.coursera.org/lecture/data-structures-optimizing-performance/core-hash-tables-m7UuP), University of California San Diego
- [A Brief Guide to Hash Tables](https://www.youtube.com/watch?v=r1XZGP5ppqQ) ([slides](https://samuelalbanie.com/files/digest-slides/2022-09-brief-guide-to-hash-tables.pdf)), Samuel Albanie, University of Cambridge

この表をマークダウン形式に変換します：

## Implementations

| Language | API |
|----------|-----|
| C++ | `std::unordered_map` |
| Java | `java.util.Map`, Use `java.util.HashMap` |
| Python | `dict` |
| JavaScript | `Object` or `Map` |

この表をマークダウン形式に変換します：

## Time complexity

| Operation | Big-O | Note |
|-----------|-------|------|
| Access | N/A | ハッシュコードが不明のためアクセスできません |
| Search | O(1)* | |
| Insert | O(1)* | |
| Remove | O(1)* | |

*これは平均的なケースですが、面接ではハッシュ テーブルの平均的なケースのみを考慮します。


## サンプルクエスチョン

- 最も使用頻度の低いキャッシュの実装と、その big-O 表記について説明します。
- ハッシュ マップのバケットがリンク リストで構成されている、ハッシュ マップと API の統合に関する質問。

## 重要なクエスチョン
このトピックを勉強している場合、これらは練習する必要がある重要な質問です。

- [Two Sum](https://leetcode.com/problems/two-sum)
- [Ransom Note](https://leetcode.com/problems/ransom-note)

## 推奨練習
これらは、トピックについて勉強し、必須の質問を練習した後に練習することを推奨する質問です。
（略）