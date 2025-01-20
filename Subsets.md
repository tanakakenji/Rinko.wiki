# 部分集合 (Subsets)

## 問題

与えられたユニークな整数の配列 `nums` に対して、ありうるすべての部分集合（べき集合）を返す問題である。解の集合に重複した部分集合を含めてはならず、解は任意の順序で返すことができる。

## ビット演算によるアプローチ

### 実装コード

```python
def subsets(nums: list[int]) -> list[list[int]]:
    result = []
    n = len(nums)
    # ビット演算を使用して、ありうるすべての組み合わせを反復処理
    for i in range(1 << n):
        subset = []
        for j in range(n):
            # i の j 番目のビットが設定されている場合、nums[j] を部分集合に含める
            if (i >> j) & 1:
                subset.append(nums[j])
        result.append(subset)
    return result
```

### アルゴリズムの解説

#### 初期化
- result = []は生成されたすべての部分集合を格納するための空のリストである。
- n = len(nums)は入力配列の要素数を取得する。

#### 組み合わせの反復処理
- for i in range(1 << n)は0から2^n - 1まで反復処理を行う。
- この範囲の各数値iはnumsからの要素のユニークな組み合わせを表す。
- 1 << nは2^nと同等である。各要素は部分集合に存在するか否かの2択であるため、ありうる部分集合は2^n個となる。

#### 部分集合の構築
1. subset = []で現在構築中の部分集合のために空のリストを作成する。
2. for j in range(n)でnums配列の各要素を反復処理する。
3. if (i >> j) & 1はビット演算の核心部分である：
   - (i >> j)はiのバイナリ表現をj回右にシフトする。
   - & 1は1とのビット単位のAND演算を実行する。
   - iのj番目のビットが1の場合、numsのj番目の要素を現在の部分集合に含める。

### 例の分解 (nums = [1, 2, 3])

| i (10進数) | i (2進数) | 部分集合    |
|------------|-----------|-------------|
| 0          | 000       | []          |
| 1          | 001       | [3]         |
| 2          | 010       | [2]         |
| 3          | 011       | [2, 3]      |
| 4          | 100       | [1]         |
| 5          | 101       | [1, 3]      |
| 6          | 110       | [1, 2]      |
| 7          | 111       | [1, 2, 3]   |

## 再帰的アプローチ

### 実装コード

```python
def subsets_recursive(nums: list[int]) -> list[list[int]]:
    result = []
    n = len(nums)
    
    def backtrack(index, current_subset):
        result.append(list(current_subset))  # 現在の部分集合のコピーを追加
        for i in range(index, n):
            current_subset.append(nums[i])
            backtrack(i + 1, current_subset)
            current_subset.pop()  # バックトラック
    
    backtrack(0, [])
    return result
```

### アルゴリズムの解説

#### backtrack関数の定義
- index: 現在検討中のnums配列内のインデックス
- current_subset: これまでに構築された部分集合

#### ベースケース
result.append(list(current_subset))は再帰の各ステップで、current_subsetは有効な部分集合を表すため、そのコピーをresultに追加する。

#### 再帰ステップ
1. for i in range(index, n)でindexから始まるnumsの残りの要素を反復処理する。
2. current_subset.append(nums[i])で現在の要素nums[i]をcurrent_subsetに含める。
3. backtrack(i + 1, current_subset)で次のインデックスでbacktrackを再帰的に呼び出す。
4. current_subset.pop()で最後に追加された要素を削除してバックトラックする。

## アプローチの比較

ビット演算と再帰的アプローチはどちらも部分集合を生成するための効果的な方法である。ビット演算アプローチはより簡潔に記述できる一方、再帰的アプローチは理解しやすい側面がある。選択は実装の要件や個人の好みによって決定することができる。