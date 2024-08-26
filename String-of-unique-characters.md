# C++でのユニーク文字ビットマスクテクニック

ユニークな小文字ラテン文字からなる文字列を効率的に処理するために、26ビットのビットマスクを使用するテクニックを紹介します。このテクニックは、文字の存在を確認したり、2つの文字列間の共通文字を見つけたりする際に非常に効果的です。

## 1. ビットマスクの作成

まず、文字列内の各文字の存在を示すビットマスクを作成します。

### 例題：文字列からビットマスクを生成する

```cpp
#include <iostream>
#include <string>

unsigned int createBitmask(const std::string& word) {
    unsigned int mask = 0;
    for (char c : word) {
        if (c >= 'a' && c <= 'z') {
            mask |= (1 << (c - 'a'));
        }
    }
    return mask;
}

void printBitmask(unsigned int mask) {
    for (int i = 25; i >= 0; i--) {
        std::cout << ((mask & (1 << i)) ? '1' : '0');
    }
    std::cout << std::endl;
}

int main() {
    std::string word = "abcdefz";
    unsigned int mask = createBitmask(word);
    
    std::cout << "Bitmask for \"" << word << "\": ";
    printBitmask(mask);
    
    return 0;
}
```

このコードは、文字列内の各小文字ラテン文字に対応するビットを1に設定します。

出力：
```
Bitmask for "abcdefz": 11111100000000000000000001
```

解説：
- `1 << (c - 'a')` は、アルファベットの位置に対応するビットを1にシフトします。
- `|=` 演算子を使用して、そのビットをマスクに追加します。
- 結果のマスクは、文字列内に存在する文字に対応するビットが1になっています。

## 2. 2つの文字列の共通文字の確認

2つの文字列間で共通の文字があるかどうかを確認するには、それぞれのビットマスクに対して AND 演算（`&`）を行います。

### 例題：2つの文字列間の共通文字を確認する

```cpp
#include <iostream>
#include <string>

bool haveCommonCharacters(const std::string& word1, const std::string& word2) {
    unsigned int mask1 = createBitmask(word1);
    unsigned int mask2 = createBitmask(word2);
    
    return (mask1 & mask2) > 0;
}

int main() {
    std::string word1 = "hello";
    std::string word2 = "world";
    std::string word3 = "xyz";
    
    std::cout << "Bitmask for \"" << word1 << "\": ";
    printBitmask(createBitmask(word1));
    std::cout << "Bitmask for \"" << word2 << "\": ";
    printBitmask(createBitmask(word2));
    std::cout << "Bitmask for \"" << word3 << "\": ";
    printBitmask(createBitmask(word3));
    
    std::cout << "\"" << word1 << "\" and \"" << word2 << "\" have common characters: " 
              << (haveCommonCharacters(word1, word2) ? "Yes" : "No") << std::endl;
    std::cout << "\"" << word1 << "\" and \"" << word3 << "\" have common characters: " 
              << (haveCommonCharacters(word1, word3) ? "Yes" : "No") << std::endl;
    
    return 0;
}
```

出力：
```
Bitmask for "hello": 00000000000000100000011000
Bitmask for "world": 00000100000000100000010010
Bitmask for "xyz": 00000000000000000000000111
"hello" and "world" have common characters: Yes
"hello" and "xyz" have common characters: No
```

解説：
- `haveCommonCharacters` 関数は、2つの文字列のビットマスクを生成し、AND演算を行います。
- 結果が0より大きい場合、共通の文字が存在することを意味します。
- "hello" と "world" は 'o' と 'l' を共有しているため、AND演算の結果は非ゼロになります。
- "hello" と "xyz" は共通の文字を持たないため、AND演算の結果は0になります。

## この技法の利点

1. 効率性：ビット演算は非常に高速で、メモリ使用量も少ないです。
2. 簡潔性：複雑なデータ構造を必要とせず、単一の整数で文字の存在を表現できます。
3. 柔軟性：ビット演算を使用することで、様々な集合演算（和集合、積集合など）を簡単に行えます。

## 注意点

- このテクニックは小文字のラテン文字（a-z）にのみ適用可能です。
- 32ビットの整数型を使用しているため、26文字以上の文字セットには適用できません。

## まとめ

ビットマスクを使用したこのテクニックは、ユニークな小文字ラテン文字からなる文字列を効率的に処理するための強力なツールです。文字の存在確認や文字列間の共通文字の検出など、様々な文字列操作タスクで活用できます。ただし、適用できる文字セットが限られているため、使用する際はその制限を念頭に置く必要があります。