# はじめに
ソート（整列）とは、数値または辞書式順序に基づいて、また昇順または降順に、シーケンス内の要素を並べ替える行為を指します。

基本的なアルゴリズムの中には、O(n²) の時間計算量で動作するものがあり、面接で使用すべきではありません。アルゴリズムの面接では、ソートアルゴリズムをゼロから実装する必要はほとんどなく、代わりに、言語に組み込まれたデフォルトのソート関数を使って入力をソートし、その後で二分探索などを利用するのが一般的です。

ソートされた配列では、その整列された特性を利用することで、二分探索を用いて O(n) よりも高速に探索を行うことができます。二分探索は、ターゲットの値を配列の中央の要素と比較し、その比較結果からターゲットが左半分にあるのか右半分にあるのかを判断し、ターゲットが見つかるか、残りの半分が空になるまでこの操作を繰り返します。

# 学習リソース
面接でソートアルゴリズムをゼロから実装することはあまり求められないものの、各ソートアルゴリズムの時間計算量の違いを理解しておくことは有用です。

## Readings
* [Sorting Out The Basics Behind Sorting Algorithms](https://medium.com/basecs/sorting-out-the-basics-behind-sorting-algorithms-b0a032873add), basecs
* [Binary Search](https://www.khanacademy.org/computing/computer-science/algorithms/binary-search/a/binary-search), Khan Academy

## Additional (only if you have time)
* [Exponentially Easy Selection Sort](https://medium.com/basecs/exponentially-easy-selection-sort-d7a34292b049), basecs
* [Bubbling Up With Bubble Sorts](https://medium.com/basecs/bubbling-up-with-bubble-sorts-3df5ac88e592), basecs
* [Inching Towards Insertion Sort](https://medium.com/basecs/inching-towards-insertion-sort-9799274430da), basecs
* [Making Sense of Merge Sort (Part 1)](https://medium.com/basecs/making-sense-of-merge-sort-part-1-49649a143478), basecs
* [Making Sense of Merge Sort (Part 2)](https://medium.com/basecs/making-sense-of-merge-sort-part-2-be8706453209), basecs
* [Pivoting To Understand Quicksort (Part 1)](https://medium.com/basecs/pivoting-to-understand-quicksort-part-1-75178dfb9313), basecs
* [Pivoting To Understand Quicksort (Part 2)](https://medium.com/basecs/pivoting-to-understand-quicksort-part-2-30161aefe1d3), basecs
* [Counting Linearly With Counting Sort](https://medium.com/basecs/counting-linearly-with-counting-sort-cd8516ae09b3), basecs
* [Getting To The Root Of Sorting With Radix Sort](https://medium.com/basecs/getting-to-the-root-of-sorting-with-radix-sort-f8e9240d4224), basecs

## Videos
* [Heapsort](https://youtu.be/ryRfapIQHW0) ([slides](https://samuelalbanie.com/files/digest-slides/2022-12-brief-guide-to-heapsort-and-binary-heaps.pdf)), Samuel Albanie, University of Cambridge
* [Quicksort](https://youtu.be/kbiKn1K08RM) ([slides](https://samuelalbanie.com/files/digest-slides/2023-01-brief-guide-to-quicksort.pdf)), Samuel Albanie, University of Cambridge
* [Lower bounds for comparison sorts](https://www.youtube.com/watch?v=JWSiXs9aB5U) ([slides](https://samuelalbanie.com/files/digest-slides/2023-01-brief-guide-to-comparison-sorting-lower-bounds.pdf)), Samuel Albanie, University of Cambridge
* [Counting sort](https://www.youtube.com/watch?v=0aMcZpAySjw) ([slides](https://samuelalbanie.com/files/digest-slides/2023-01-brief-guide-to-counting-sort.pdf)), Samuel Albanie, University of Cambridge
* [Radix sort](https://www.youtube.com/watch?v=HzPbzQi9404) ([slides](https://samuelalbanie.com/files/digest-slides/2023-01-brief-guide-to-radix-sort.pdf)), Samuel Albanie, University of Cambridge
* [Bucket sort](https://www.youtube.com/watch?v=mz2fBJyoEVc) ([slides](https://samuelalbanie.com/files/digest-slides/2023-01-brief-guide-to-bucket-sort.pdf)), Samuel Albanie, University of Cambridge

# 時間計算量

| アルゴリズム           | 時間計算量         | 空間計算量       |
|------------------------|--------------------|------------------|
| バブルソート           | O(n²)              | O(1)             |
| 挿入ソート             | O(n²)              | O(1)             |
| 選択ソート             | O(n²)              | O(1)             |
| クイックソート         | O(n log(n))        | O(log(n))        |
| マージソート           | O(n log(n))        | O(n)             |
| ヒープソート           | O(n log(n))        | O(1)             |
| 計数ソート             | O(n + k)           | O(k)             |
| 基数ソート             | O(nk)              | O(n + k)         |

| アルゴリズム           | Big-O              |
|------------------------|--------------------|
| 二分探索               | O(log(n))          |

# メリット・デメリット

## 1. バブルソート

- **仕組み**  
  隣り合う要素を順番に比べ、順序が逆なら交換していきます。まるで泡が上がるように（＝バブル）整列していくイメージです。

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F44288%2F883b7528-faf6-2d22-7c9c-fad496380114.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=a50e6f887cdff65d1044aa811c0b75e1)

- **計算量とメモリ**  
  - 時間計算量: O(n²)
  - 空間計算量: O(1)

- **メリット**  
  - コードがシンプルで学習しやすい  
  - ほぼ整列済みの場合、早期終了の工夫で少し速くなることもある

- **デメリット**  
  - データが多いと非常に遅くなる

- **使うケース**  
  - 小さなデータセットのソートや、アルゴリズムの基本を学ぶときに最適です

---

## 2. 挿入ソート

- **仕組み**  
  カードを手札に並べるように、新しい要素をすでに整列された部分に「挿入」していきます。

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F44288%2Fcf7945e7-ed0a-3629-6616-a8c9d234b5c6.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=16b137eeea89ed065027be2219d7e7ba)

- **計算量とメモリ**  
  - 時間計算量: O(n²)（ただし、ほぼ整列済みの場合は高速）  
  - 空間計算量: O(1)

- **メリット**  
  - 理解しやすく実装がシンプル  
  - ほぼ整列済みのデータにはとても速い  
  - 安定ソート（同じ値の順番がそのまま保たれる）

- **デメリット**  
  - データがランダムな場合は遅くなる

- **使うケース**  
  - データ数が少ない場合や、リアルタイムにデータが追加されるシチュエーションに適しています

---

## 3. 選択ソート

- **仕組み**  
  未整列部分から一番小さい（または大きい）要素を見つけて、順番に前に出していきます。

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F44288%2F7111a984-d9d7-3e98-3db5-734fb1da5a92.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&w=1400&fit=max&s=1cfc3747ee7ab009d62c4a3c07e935de)

- **計算量とメモリ**  
  - 時間計算量: O(n²)  
  - 空間計算量: O(1)

- **メリット**  
  - 実装がとても簡単  
  - 交換操作の回数はできるだけ少なくなる

- **デメリット**  
  - 比較回数が多く、全体の処理速度は低い  
  - 安定性がない（場合によっては同じ値の順序が変わる）

- **使うケース**  
  - データ数が非常に少ない場合や、交換のコストが高い状況で使われます

---

## 4. クイックソート

- **仕組み**  
  「ピボット」と呼ばれる基準の値を選び、ピボットより小さいものと大きいものに分割して再帰的に整列します。

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F44288%2Fc3d2a2c3-2c79-0a1e-d753-e73346406be3.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=d47ec454a812d21b5e7ba26eb4d0394e)

- **計算量とメモリ**  
  - 時間計算量: 平均 O(n log(n))、ただし最悪の場合は O(n²)  
  - 空間計算量: O(log(n))（再帰呼び出し分）

- **メリット**  
  - 一般的に非常に速い（平均的な性能が良い）  
  - 大きなデータセットでも効率的に動作する

- **デメリット**  
  - ピボットの選び方次第で最悪ケースに陥るリスクがある  
  - 安定ソートではない

- **使うケース**  
  - 普段のアプリケーションや大量のデータのソートに広く利用されます

---

## 5. マージソート

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F44288%2F2955b3da-ca94-9bbb-2547-72b3afdf86f8.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=ff827a409d0132623b022ae1528891a1)

- **仕組み**  
  データを半分に分割し、それぞれを再帰的にソートした後、整列しながら統合（マージ）していきます。

- **計算量とメモリ**  
  - 時間計算量: O(n log(n))（常に一定の性能）  
  - 空間計算量: O(n)（追加メモリが必要）

- **メリット**  
  - 安定した性能で、どんな場合でも一定の速さを発揮する  
  - 安定ソートなので、同じ値の順序が守られる

- **デメリット**  
  - 追加のメモリが必要になる

- **使うケース**  
  - 安定性が求められる状況や、外部記憶（ディスクなど）を使うソートに適しています

---

## 6. ヒープソート

- **仕組み**  
  ヒープという木構造を利用して、データを整列する方法です。

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F44288%2F91b76d64-816b-0a53-d29f-9b1db21450dd.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=61ab1a16c090a0eb83a2eaf84d98db30)

- **計算量とメモリ**  
  - 時間計算量: O(n log(n))  
  - 空間計算量: O(1)

- **メリット**  
  - 最悪の場合でも安定した性能  
  - 追加のメモリをほとんど使わない

- **デメリット**  
  - 安定ソートではないため、同じ値の順序が崩れることがある  
  - クイックソートに比べて平均速度がやや劣る場合がある

- **使うケース**  
  - メモリリソースが限られている環境や、最悪時の性能を保証する必要がある場合

---

## 7. カウンティングソート

- **仕組み**  
  各要素の出現回数を数え、その情報をもとに整列する方法です。

![](https://media1.tenor.com/m/zswbYsLbYqEAAAAd/counting-sort.gif)

- **計算量とメモリ**  
  - 時間計算量: O(n + k)（kは要素が取りうる値の範囲）  
  - 空間計算量: O(k)

- **メリット**  
  - キーの範囲が狭い場合、非常に速く動作する  
  - 安定なソートが可能

- **デメリット**  
  - キーの取りうる範囲が広いとメモリ消費が多くなる  
  - 数値など、特定のデータ型にしか使えない

- **使うケース**  
  - 点数や年齢など、値の範囲が限られたデータのソートに適しています

---

## 8. 基数ソート

- **仕組み**  
  数字や文字列の各桁（または各文字）ごとにソートを行います。

![](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F44288%2F05377b84-5f9e-ac90-1216-e2bf5dbb5431.gif?ixlib=rb-4.0.0&auto=format&gif-q=60&q=75&s=f98ddc058c5c173bd169ae3f553c7aa7)

- **計算量とメモリ**  
  - 時間計算量: O(nk)（kは桁数）  
  - 空間計算量: O(n + k)

- **メリット**  
  - キーの桁数が少ない場合、効率的にソートできる  
  - 安定ソートとして利用可能

- **デメリット**  
  - 桁数や基数が大きくなるとパフォーマンスが低下する  
  - 適用できるデータ型が限られる

- **使うケース**  
  - 固定長の整数や文字列など、桁ごとの処理が可能な場合に効果的

---

## まとめ

- **学習や小さなデータの場合**  
  - **バブルソート**、**挿入ソート**、**選択ソート**がシンプルで理解しやすいです。

- **大量のデータや高速な処理が必要な場合**  
  - **クイックソート**、**マージソート**、**ヒープソート**が効率的です。

- **特定の条件（整数や固定長文字列など）の場合**  
  - **計数ソート**や**基数ソート**がとても効果的です。

- **データの検索が目的の場合**  
  - **二分探索**は、ソート済みのデータから高速に目的の値を探せます 。

各アルゴリズムの特徴を理解することで、実際のアプリケーションや問題に合わせて最適な方法を選ぶことができます。まずはシンプルなものから学び、徐々に効率的なアルゴリズムへとステップアップしていくと良いでしょう。

# 面接で注意すべき点
使用している言語のデフォルトソートアルゴリズムの時間計算量と空間計算量を把握しておくことが重要です。多くの場合、時間計算量はほぼ確実に O(n log(n)) となります。さらに、ソートの種類の名前が分かると尚良いでしょう。例えば、Pythonでは **Timsort**、Javaではオブジェクトのソートに **Timsort**、プリミティブ型のソートには **Dual-Pivot Quicksort** が使用されます。

# コーナーケース
- 空のシーケンス
- 要素が1つのシーケンス
- 要素が2つのシーケンス
- 重複する要素を含むシーケンス

# テクニック

## ソートされた入力
シーケンスが昇順または降順でソートされている場合、二分探索を最初に思い浮かべるべきです。

## 範囲が限定された入力のソート
事前に値の範囲が分かっている場合、非比較型のソートである **計数ソート** を使用することができます。例：H-Index

# 必須の練習問題
このトピックの学習のために、以下の基本的な問題に取り組むことを推奨します。

- 二分探索
- 回転済みソート済み配列での探索

# 推奨練習問題
トピックの学習と必須問題の練習後に、さらに以下の問題に取り組むと良いでしょう。

- ソート済み行列の中で k 番目に小さい要素
- 2次元行列の探索
- 配列内の k 番目に大きい要素
- 回転済みソート済み配列における最小値の探索
- 2つのソート済み配列の中央値の探索