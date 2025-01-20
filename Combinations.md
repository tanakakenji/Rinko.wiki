## 77. 組み合わせ (Combinations)

**問題:**

2つの整数 `n` と `k` が与えられたとき、範囲 `[1, n]` から `k` 個の数値を選択したすべての可能な組み合わせを返します。

答えは任意の順序で返すことができます。

**例 1:**
Use code with caution.
Markdown
入力: n = 4, k = 2
出力: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
説明: 4 個から 2 個を選ぶ組み合わせは全部で 6 つあります。
組み合わせは順序付けられていないことに注意してください。つまり、[1,2] と [2,1] は同じ組み合わせとみなされます。

**例 2:**
Use code [with caution](https://support.google.com/legal/answer/13505487).
入力: n = 1, k = 1
出力: [[1]]
説明: 1 個から 1 個を選ぶ組み合わせは全部で 1 つあります。

**制約:**
Use code with caution.
1 <= n <= 20
1 <= k <= n

**解答:**

```python
class Solution:
    def combine(self, n: int, k: int) -> list[list[int]]:
        result = []

        def backtrack(start, combination):
            if len(combination) == k:
                result.append(combination.copy())
                return

            for i in range(start, n + 1):
                combination.append(i)
                backtrack(i + 1, combination)
                combination.pop()

        backtrack(1, [])
        return result
Use code [with caution](https://support.google.com/legal/answer/13505487).
解説:

初期化:

result = []: 有効な組み合わせをすべて格納するための空のリスト。

backtrack(start, combination) 関数:

これは、さまざまな組み合わせを探索する再帰的なヘルパー関数です。

start: 現在のステップで考慮する開始数値を表す整数。これは、重複した組み合わせを避け、各組み合わせ内で数値が昇順に追加されるようにするのに役立ちます。

combination: 現在構築中の組み合わせを表すリスト。

ベースケース:

if len(combination) == k:: 現在の組み合わせが目的のサイズ k に達した場合、それは有効な組み合わせです。

result.append(combination.copy()): 現在の組み合わせのコピーを result リストに追加します。 combination.copy() を使用することが重要です。そうしないと、同じリストへの参照を追加することになり、その後の combination の変更が result 内の既存のリストに影響を与えてしまいます。

return: この分岐で有効な組み合わせが見つかったため、再帰呼び出しから戻ります。

再帰ステップ:

for i in range(start, n + 1):: start から n までの数値を反復処理します。

combination.append(i): 現在の数値 i を combination に追加します。

backtrack(i + 1, combination): backtrack 関数を再帰的に呼び出します。ここで重要なのは i + 1 です。次の再帰呼び出しを i + 1 から開始することで、現在の数値よりも大きい数値のみを考慮するようにし、[1, 2] や [2, 1] のような重複した組み合わせが別々に生成されるのを防ぎます。

combination.pop(): 再帰呼び出しから戻った後、最後に追加した数値 i を combination から削除します。これはバックトラックのステップであり、以前の選択を「元に戻す」ことで、他の可能な組み合わせを探索できるようにします。

初期呼び出し:

backtrack(1, []): start = 1 (数値の検討を 1 から開始) と初期の組み合わせとして空のリスト [] を渡して、バックトラック処理を開始します。

重複を避ける仕組み:

backtrack 関数の start パラメータは、重複した組み合わせを避けるための鍵となります。内部ループを start から開始することで、各組み合わせ内で数値が常に昇順に追加されるようにします。これにより、[1, 2] のような組み合わせは生成されますが、 [2, 1] が別途生成されることはありません。## 77. 組み合わせ (Combinations)

**問題:**

2つの整数 `n` と `k` が与えられたとき、範囲 `[1, n]` から `k` 個の数値を選択したすべての可能な組み合わせを返します。

答えは任意の順序で返すことができます。

**例 1:**
Use code with caution.
Markdown
入力: n = 4, k = 2
出力: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
説明: 4 個から 2 個を選ぶ組み合わせは全部で 6 つあります。
組み合わせは順序付けられていないことに注意してください。つまり、[1,2] と [2,1] は同じ組み合わせとみなされます。

**例 2:**
Use code with caution.
入力: n = 1, k = 1
出力: [[1]]
説明: 1 個から 1 個を選ぶ組み合わせは全部で 1 つあります。

**制約:**
Use code with caution.
1 <= n <= 20
1 <= k <= n

**解答:**

```python
class Solution:
    def combine(self, n: int, k: int) -> list[list[int]]:
        result = []

        def backtrack(start, combination):
            if len(combination) == k:
                result.append(combination.copy())
                return

            for i in range(start, n + 1):
                combination.append(i)
                backtrack(i + 1, combination)
                combination.pop()

        backtrack(1, [])
        return result
Use code with caution.
解説:

初期化:

result = []: 有効な組み合わせをすべて格納するための空のリスト。

backtrack(start, combination) 関数:

これは、さまざまな組み合わせを探索する再帰的なヘルパー関数です。

start: 現在のステップで考慮する開始数値を表す整数。これは、重複した組み合わせを避け、各組み合わせ内で数値が昇順に追加されるようにするのに役立ちます。

combination: 現在構築中の組み合わせを表すリスト。

ベースケース:

if len(combination) == k:: 現在の組み合わせが目的のサイズ k に達した場合、それは有効な組み合わせです。

result.append(combination.copy()): 現在の組み合わせのコピーを result リストに追加します。 combination.copy() を使用することが重要です。そうしないと、同じリストへの参照を追加することになり、その後の combination の変更が result 内の既存のリストに影響を与えてしまいます。

return: この分岐で有効な組み合わせが見つかったため、再帰呼び出しから戻ります。

再帰ステップ:

for i in range(start, n + 1):: start から n までの数値を反復処理します。

combination.append(i): 現在の数値 i を combination に追加します。

backtrack(i + 1, combination): backtrack 関数を再帰的に呼び出します。ここで重要なのは i + 1 です。次の再帰呼び出しを i + 1 から開始することで、現在の数値よりも大きい数値のみを考慮するようにし、[1, 2] や [2, 1] のような重複した組み合わせが別々に生成されるのを防ぎます。

combination.pop(): 再帰呼び出しから戻った後、最後に追加した数値 i を combination から削除します。これはバックトラックのステップであり、以前の選択を「元に戻す」ことで、他の可能な組み合わせを探索できるようにします。

初期呼び出し:

backtrack(1, []): start = 1 (数値の検討を 1 から開始) と初期の組み合わせとして空のリスト [] を渡して、バックトラック処理を開始します。

重複を避ける仕組み:

backtrack 関数の start パラメータは、重複した組み合わせを避けるための鍵となります。内部ループを start から開始することで、各組み合わせ内で数値が常に昇順に追加されるようにします。これにより、[1, 2] のような組み合わせは生成されますが、 [2, 1] が別途生成されることはありません。