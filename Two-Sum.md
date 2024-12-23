**問題:**

整数の配列 `nums` と整数の `target` が与えられたとき、それらを足し合わせると `target` になるような2つの数のインデックスを返してください。

各入力には正確に1つの解が存在すると仮定してよく、同じ要素を2回使用することはできません。

答えは任意の順序で返すことができます。

**例:**

```
Example 1:
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: nums[0] + nums[1] == 9 なので、[0, 1] を返します。

Example 2:
Input: nums = [3,2,4], target = 6
Output: [1,2]

Example 3:
Input: nums = [3,3], target = 6
Output: [0,1]
```

**制約:**

```
2 <= nums.length <= 10^4
-10^9 <= nums[i] <= 10^9
-10^9 <= target <= 10^9
有効な答えは1つだけ存在します。
```

**フォローアップ:** O(n^2) 未満の時間計算量を持つアルゴリズムを考案できますか？

**回答と解説:**

この問題は、配列の中から2つの数を見つけ、それらの合計が指定されたターゲット値になるようにする古典的な「Two Sum」問題です。

**基本的なアプローチ (Brute Force):**

最も簡単なアプローチは、配列内のすべての可能なペアを試すことです。

```python
def twoSum_bruteforce(nums: list[int], target: int) -> list[int]:
    n = len(nums)
    for i in range(n):
        for j in range(i + 1, n):
            if nums[i] + nums[j] == target:
                return [i, j]
    return [] # 解が見つからない場合は空のリストを返す (ただし、問題文では必ず解が存在するとされています)

# 例
nums1 = [2,7,11,15]
target1 = 9
print(twoSum_bruteforce(nums1, target1))  # Output: [0, 1]

nums2 = [3,2,4]
target2 = 6
print(twoSum_bruteforce(nums2, target2))  # Output: [1, 2]

nums3 = [3,3]
target3 = 6
print(twoSum_bruteforce(nums3, target3))  # Output: [0, 1]
```

**時間計算量:** このアプローチでは、ネストされたループを使用しているため、時間計算量は O(n^2) です。

**効率的なアプローチ (ハッシュマップを使用):**

より効率的なアプローチは、ハッシュマップ (辞書) を使用することです。配列を一度だけ反復処理しながら、各数値に対して、ターゲット値に達するために必要な補数がすでにハッシュマップに存在するかどうかを確認します。

```python
def twoSum_hashmap(nums: list[int], target: int) -> list[int]:
    seen = {}  # 数値とそのインデックスを格納するハッシュマップ
    for index, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], index]
        seen[num] = index
    return [] # 解が見つからない場合は空のリストを返す (ただし、問題文では必ず解が存在するとされています)

# 例
nums1 = [2,7,11,15]
target1 = 9
print(twoSum_hashmap(nums1, target1))  # Output: [0, 1]

nums2 = [3,2,4]
target2 = 6
print(twoSum_hashmap(nums2, target2))  # Output: [1, 2]

nums3 = [3,3]
target3 = 6
print(twoSum_hashmap(nums3, target3))  # Output: [0, 1]
```

**解説:**

1. **ハッシュマップ `seen` の初期化:** 空の辞書 `seen` を作成します。この辞書は、すでに反復処理した数値とそのインデックスを格納するために使用されます。

2. **配列の反復処理:** `enumerate` を使用して、配列 `nums` のインデックスと値を同時に反復処理します。

3. **補数の計算:** 現在の数値 `num` に対して、ターゲット値に達するために必要な補数 `complement` を計算します (`complement = target - num`)。

4. **補数の存在確認:** ハッシュマップ `seen` に `complement` がキーとして存在するかどうかを確認します。
   - 存在する場合、それは以前に反復処理した数値の中に、現在の数値と足し合わせると `target` になる数値が存在することを意味します。
   - ハッシュマップから補数のインデックスを取得し、現在の数値のインデックスとともに返します。

5. **ハッシュマップへの追加:** 補数がハッシュマップに見つからない場合、現在の数値 `num` とそのインデックスをハッシュマップ `seen` に追加します。これにより、後続の反復処理でこの数値が補数として必要になった場合に、効率的に検索できます。

**時間計算量:** このアプローチでは、配列を一度だけ反復処理し、ハッシュマップへのアクセスは平均して O(1) の時間で行われるため、全体の時間計算量は O(n) です。

**空間計算量:** ハッシュマップ `seen` には、最悪の場合、配列のすべての要素が格納される可能性があるため、空間計算量は O(n) です。

**フォローアップへの回答:**

はい、効率的なアプローチ (ハッシュマップを使用) は O(n) の時間計算量を持っており、O(n^2) 未満です。これは、フォローアップの要求を満たしています。

このハッシュマップを使用するアプローチは、Two Sum 問題の標準的な効率的な解法として広く知られています。
