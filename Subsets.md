## 部分集合 (Subsets)

与えられたユニークな整数の配列 `nums` に対して、ありうるすべての部分集合（べき集合）を返す Python コードとその説明です。解の集合に重複した部分集合を含めてはなりません。解は任意の順序で返されます。

**コード:**

```python
def subsets(nums: list[int]) -> list[list[int]]:
    """
    与えられたユニークな整数の配列 nums に対して、ありうるすべての部分集合（べき集合）を返します。

    解の集合に重複した部分集合を含めてはなりません。解は任意の順序で返してください。
    """
    result = []
    n = len(nums)

    # ビット演算を使用して、ありうるすべての組み合わせを反復処理します
    for i in range(1 << n):
        subset = []
        for j in range(n):
            # i の j 番目のビットが設定されている場合、nums[j] を部分集合に含めます
            if (i >> j) & 1:
                subset.append(nums[j])
        result.append(subset)

    return result
Use code with caution.
Markdown
解説:

初期化:

result = []: 生成されたすべての部分集合を格納するための空のリスト。

n = len(nums): 入力配列の要素数を取得します。

組み合わせの反復処理:

for i in range(1 << n):: このループは 0 から 2<sup>n</sup> - 1 まで反復処理します。この範囲の各数値 i は nums からの要素のユニークな組み合わせを表します。ビット演算を使用してこれらの組み合わせを表現します。

1 << n: これは 2<sup>n</sup> と同等です。各要素は部分集合に存在するか存在しないかのどちらかなので、ありうる部分集合は 2<sup>n</sup> 個です。

部分集合の構築:

subset = []: 現在構築中の部分集合のために空のリストを作成します。

for j in range(n):: この内側のループは nums 配列の各要素を反復処理します。

if (i >> j) & 1:: これはビット演算テクニックの核心です。

(i >> j): i のバイナリ表現を j 回右にシフトします。これにより、j 番目のビットが右端の位置に効果的に移動します。

& 1: 1 とのビット単位の AND 演算を実行します。これは右端のビット（元々は i の j 番目のビット）を分離します。

i の j 番目のビットが 1 の場合、nums の j 番目の要素は現在の部分集合に含めるべきであることを意味します。

subset.append(nums[j]): 条件が真の場合、nums の j 番目の要素を subset に追加します。

結果への追加:

result.append(subset): nums のすべての要素を反復処理した後、subset リストには完全な部分集合が含まれています。この subset を result リストに追加します。

結果の返却:

return result: 最後に、ありうるすべての部分集合を含む result リストを返します。

例の分解 (nums = [1, 2, 3]):

i (10進数)	i (2進数)	部分集合
0	000	[]
1	001	[3]
2	010	[2]
3	011	[2, 3]
4	100	[1]
5	101	[1, 3]
6	110	[1, 2]
7	111	[1, 2, 3]
代替アプローチ（再帰／バックトラッキング）：

再帰的なアプローチとバックトラッキングを使用してこれを解決することもできます。

def subsets_recursive(nums: list[int]) -> list[list[int]]:
    result = []
    n = len(nums)

    def backtrack(index, current_subset):
        result.append(list(current_subset))  # 現在の部分集合のコピーを追加

        for i in range(index, n):
            current_subset.append(nums[i])
            backtrack(i + 1, current_subset)
            current_subset.pop()  # バックトラック：最後に追加された要素を削除

    backtrack(0, [])
    return result
Use code with caution.
Python
再帰的アプローチの説明:

backtrack(index, current_subset):

index: 現在検討中の nums 配列内のインデックス。

current_subset: これまでに構築された部分集合。

ベースケース:

result.append(list(current_subset)): 再帰の各ステップで、current_subset は有効な部分集合を表すため、そのコピーを result に追加します。

再帰ステップ:

for i in range(index, n):: index から始まる nums の残りの要素を反復処理します。

current_subset.append(nums[i]): 現在の要素 nums[i] を current_subset に含めます。

backtrack(i + 1, current_subset): 次のインデックス (i + 1) で backtrack を再帰的に呼び出し、さらなる部分集合を探索します。

current_subset.pop(): 最後に追加された要素を削除してバックトラックします。これにより、決定木の他の分岐（つまり、nums[i] を含まない部分集合）の探索が可能になります。

ビット演算と再帰的アプローチはどちらも、部分集合を生成するための一般的で効果的な方法です。ビット演算アプローチはより簡潔に記述できる場合がありますが、再帰的アプローチは一部の人にとっては理解しやすいかもしれません。