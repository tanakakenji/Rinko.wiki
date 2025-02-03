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