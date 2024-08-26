# 文字列操作ガイド（C++とPython例付き）

## 目次
1. [はじめに](#はじめに)
2. [一般的なデータ構造](#一般的なデータ構造)
3. [一般的な文字列アルゴリズム](#一般的な文字列アルゴリズム)
4. [時間複雑度](#時間複雑度)
5. [別の文字列を含む操作](#別の文字列を含む操作)
6. [面接時に注意すべきこと](#面接時に注意すべきこと)
7. [テクニック](#テクニック)
   7.1. [文字のカウント](#文字のカウント)
   7.2. [ユニークな文字の文字列](#ユニークな文字の文字列)
   7.3. [アナグラム](#アナグラム)
   7.4. [回文](#回文)

## 1. はじめに
文字列は文字の配列です。配列に適用される多くのヒントは文字列にも適用されます。このページを読む前に、配列に関するページを読むことをお勧めします。

## 2. 一般的なデータ構造
文字列の検索に使用される一般的なデータ構造：
- トライ（プレフィックスツリー）
- サフィックスツリー

## 3. 一般的な文字列アルゴリズム
- Rabin-Karp：ローリングハッシュを使用した効率的な部分文字列検索
- KMP：効率的な部分文字列検索

## 4. 時間複雑度
文字列は文字の配列なので、基本的な文字列操作の時間複雑度は配列操作のそれと密接に関連しています。

| 操作 | ビッグO表記 |
|------|------------|
| アクセス | O(1) |
| 検索 | O(n) |
| 挿入 | O(n) |
| 削除 | O(n) |

## 5. 別の文字列を含む操作
ここでは、もう一方の文字列の長さをmとします。

| 操作 | ビッグO表記 | 注釈 |
|------|------------|------|
| 部分文字列の検索 | O(n・m) | これは最も単純な場合。KMPアルゴリズムなど、より効率的な文字列検索アルゴリズムがあります |
| 文字列の連結 | O(n + m) | |
| スライス | O(m) | |
| 分割（トークンによる） | O(n + m) | |
| ストリップ（先頭と末尾の空白を削除） | O(n) | |

## 6. 面接時に注意すべきこと
入力文字セットと大文字小文字の区別について尋ねましょう。通常、文字はaからzの小文字のラテン文字に限定されています。

### コーナーケース

文字列処理アルゴリズムやデータ構造を設計・実装する際、様々な入力ケースを考慮することが重要です。ここで挙げられているコーナーケースは、多くの文字列処理タスクで特別な注意が必要な状況を示しています。

#### 1. 空の文字列

##### 意図：
空の文字列（長さが0の文字列）は、多くのアルゴリズムで特別な扱いが必要になることがあります。

##### 例と注意点：
- 検索アルゴリズム: 空の文字列を検索パターンとして使用した場合、全ての位置にマッチする可能性があります。
- 部分文字列操作: 空の文字列から部分文字列を抽出しようとすると、範囲外アクセスのエラーが発生する可能性があります。

##### コード例（C++）:
```cpp
std::string text = "";
if (text.empty()) {
    std::cout << "文字列が空です" << std::endl;
}
```

#### 2. 1文字または2文字の文字列

##### 意図：
非常に短い文字列は、一部のアルゴリズムで特別な処理が必要になることがあります。

##### 例と注意点：
- パターンマッチング: KMPアルゴリズムなどで、パターンが1文字や2文字の場合、前処理が不要になる可能性があります。
- 文字列の回転: 1文字の文字列を回転させても変化がありません。

##### コード例（C++）:
```cpp
std::string s = "a";
if (s.length() <= 2) {
    std::cout << "文字列が1文字または2文字です" << std::endl;
}
```

#### 3. 繰り返し文字を含む文字列

##### 意図：
同じ文字が連続して繰り返される文字列は、一部のアルゴリズムで最悪のケースを引き起こす可能性があります。

##### 例と注意点：
- 単純な文字列マッチング: "aaaaa"のような文字列で多数の比較が発生する可能性があります。
- 圧縮アルゴリズム: ランレングス符号化などで特に効果的に圧縮できる可能性があります。

##### コード例（C++）:
```cpp
std::string repeated = "aaaaaa";
char first = repeated[0];
bool allSame = std::all_of(repeated.begin(), repeated.end(), 
                           [first](char c) { return c == first; });
if (allSame) {
    std::cout << "全ての文字が同じです" << std::endl;
}
```

#### 4. 異なる文字のみで構成される文字列

##### 意図：
全ての文字が異なる文字列は、一部のアルゴリズムで特別な振る舞いをする可能性があります。

##### 例と注意点：
- ハッシュベースのアルゴリズム: コリジョンが発生しにくくなる可能性があります。
- 圧縮アルゴリズム: 効果的な圧縮が難しくなる可能性があります。

##### コード例（C++）:
```cpp
std::string unique = "abcdefg";
std::set<char> charSet(unique.begin(), unique.end());
if (charSet.size() == unique.length()) {
    std::cout << "全ての文字が異なります" << std::endl;
}
```


## 7. テクニック

### 7.1. 文字のカウント
文字列内の文字の頻度をカウントする必要がある場合が多くあります。最も一般的な方法は、ハッシュテーブル/マップを使用することです。

#### C++例:
```cpp
#include <unordered_map>
#include <string>

std::unordered_map<char, int> countCharacters(const std::string& str) {
    std::unordered_map<char, int> charCount;
    for (char c : str) {
        charCount[c]++;
    }
    return charCount;
}
```

#### Python例:
```python
from collections import Counter

def count_characters(s):
    return Counter(s)
```

注意：ラテン文字の文字列のカウンターに必要なスペースの複雑さはO(n)ではなくO(1)です。これは、上限が文字の範囲（通常26の固定定数）だからです。

### 7.2. ユニークな文字の文字列
ユニークな文字で構成される文字列の文字をカウントするための巧妙な方法として、26ビットのビットマスクを使用して、どの小文字のラテン文字が文字列内にあるかを示すことができます。

#### C++例:
```cpp
#include <string>

int createBitmask(const std::string& word) {
    int mask = 0;
    for (char c : word) {
        mask |= (1 << (c - 'a'));
    }
    return mask;
}
```

#### Python例:
```python
def create_bitmask(word):
    mask = 0
    for c in word:
        mask |= (1 << (ord(c) - ord('a')))
    return mask
```

2つの文字列に共通の文字があるかどうかを判断するには、2つのビットマスクに対して「&」演算を実行します。結果が0でない場合、2つの文字列には共通の文字があります。

### 7.3. アナグラム
アナグラムは単語の並べ替えや言葉遊びです。元の単語やフレーズのすべての文字を1回ずつ使用して、新しい単語やフレーズを作成することです。

2つの文字列がアナグラムであるかどうかを判断する方法：

#### C++例 (ソートを使用):
```cpp
#include <algorithm>
#include <string>

bool isAnagram(std::string s1, std::string s2) {
    if (s1.length() != s2.length()) return false;
    std::sort(s1.begin(), s1.end());
    std::sort(s2.begin(), s2.end());
    return s1 == s2;
}
```

#### Python例 (文字カウントを使用):
```python
from collections import Counter

def is_anagram(s1, s2):
    if len(s1) != len(s2):
        return False
    return Counter(s1) == Counter(s2)
```

### 7.4. 回文
回文は、前から読んでも後ろから読んでも同じ語句になる単語、フレーズ、数字、またはその他の文字の並びです。

#### C++例 (2ポインタ法):
```cpp
#include <string>

bool isPalindrome(const std::string& s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s[left] != s[right]) return false;
        left++;
        right--;
    }
    return true;
}
```

#### Python例 (文字列スライスを使用):
```python
def is_palindrome(s):
    return s == s[::-1]
```

回文の数を数える問題では、中央から外側に向かって移動する2つのポインタを使用するのが一般的なテクニックです。回文は偶数または奇数の長さである可能性があることに注意してください。

#### C++例 (回文の部分文字列をカウント):
```cpp
#include <string>

int countPalindromes(const std::string& s) {
    int count = 0;
    for (int i = 0; i < s.length(); i++) {
        // 奇数長の回文
        for (int j = 0; i-j >= 0 && i+j < s.length() && s[i-j] == s[i+j]; j++) {
            count++;
        }
        // 偶数長の回文
        for (int j = 0; i-j >= 0 && i+j+1 < s.length() && s[i-j] == s[i+j+1]; j++) {
            count++;
        }
    }
    return count;
}
```

#### Python例 (回文の部分文字列をカウント):
```python
def count_palindromes(s):
    count = 0
    for i in range(len(s)):
        # 奇数長の回文
        count += expand_around_center(s, i, i)
        # 偶数長の回文
        count += expand_around_center(s, i, i+1)
    return count

def expand_around_center(s, left, right):
    count = 0
    while left >= 0 and right < len(s) and s[left] == s[right]:
        count += 1
        left -= 1
        right += 1
    return count
```

これらの例は、部分文字列の場合を示しています。部分列の場合は、重複する部分問題があるため、動的プログラミングを使用する必要があります。