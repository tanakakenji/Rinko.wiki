# KMP (Knuth-Morris-Pratt) アルゴリズムの解説とC++実装

## 1. KMPアルゴリズムとは？

KMP (Knuth-Morris-Pratt) アルゴリズムは、文字列内の部分文字列（パターン）を効率的に検索するためのアルゴリズムです。1977年にDonald Knuth、Vaughan Pratt、James H. Morrisによって開発されました。

主な特徴：
- パターンの接頭辞情報を利用して不要な比較をスキップ
- 線形時間複雑度 O(n + m)
- テキストを後戻りせずに一度だけ走査

ここで、n はテキストの長さ、m はパターンの長さです。

## 2. アルゴリズムの基本的な考え方

1. パターンの接頭辞情報を事前に計算し、失敗関数（または部分一致テーブル）を作成
2. テキストとパターンを左から右へ比較
3. 不一致が発生した場合、失敗関数を使用して次の比較位置にジャンプ
4. テキストを一度だけ走査して検索を完了

KMPの鍵となるアイデアは、パターン自身の情報を利用して、不一致が発生した際に効率的にスキップすることです。

## 3. C++でのKMPアルゴリズムの実装

以下に、KMPアルゴリズムのC++実装を示します：

```cpp
#include <iostream>
#include <vector>
#include <string>

class KMP {
private:
    std::vector<int> computeLPS(const std::string& pattern) {
        int m = pattern.length();
        std::vector<int> lps(m, 0);
        int len = 0;
        int i = 1;

        while (i < m) {
            if (pattern[i] == pattern[len]) {
                len++;
                lps[i] = len;
                i++;
            } else {
                if (len != 0) {
                    len = lps[len - 1];
                } else {
                    lps[i] = 0;
                    i++;
                }
            }
        }
        return lps;
    }

public:
    std::vector<int> search(const std::string& text, const std::string& pattern) {
        std::vector<int> result;
        int n = text.length();
        int m = pattern.length();

        std::vector<int> lps = computeLPS(pattern);

        int i = 0;  // テキストのインデックス
        int j = 0;  // パターンのインデックス

        while (i < n) {
            if (pattern[j] == text[i]) {
                i++;
                j++;
            }

            if (j == m) {
                result.push_back(i - j);
                j = lps[j - 1];
            } else if (i < n && pattern[j] != text[i]) {
                if (j != 0) {
                    j = lps[j - 1];
                } else {
                    i++;
                }
            }
        }

        return result;
    }
};
```

## 4. アルゴリズムの詳細な解説

### 4.1 失敗関数（LPS: Longest Proper Prefix which is also Suffix）の計算

失敗関数（またはLPS）は、パターン内の各位置において、その位置までの部分文字列の最長の接頭辞であり、同時に接尾辞でもある部分の長さを格納します。

```cpp
std::vector<int> computeLPS(const std::string& pattern) {
    int m = pattern.length();
    std::vector<int> lps(m, 0);
    int len = 0;
    int i = 1;

    while (i < m) {
        if (pattern[i] == pattern[len]) {
            len++;
            lps[i] = len;
            i++;
        } else {
            if (len != 0) {
                len = lps[len - 1];
            } else {
                lps[i] = 0;
                i++;
            }
        }
    }
    return lps;
}
```

この関数は、パターン自身を利用して効率的にLPSテーブルを構築します。

### 4.2 検索プロセス

1. テキストとパターンを左から順に比較します。
2. 文字が一致する場合、両方のインデックスを進めます。
3. 不一致が発生した場合：
   - パターンのインデックスが0でない場合、LPSテーブルを使用して次の比較位置にジャンプします。
   - パターンのインデックスが0の場合、テキストのインデックスを1つ進めます。
4. パターン全体が一致した場合、結果に追加し、次の潜在的な一致を探すためにパターンのインデックスをジャンプさせます。

## 5. 使用例

```cpp
int main() {
    KMP kmp;
    std::string text = "ABABDABACDABABCABAB";
    std::string pattern = "ABABCABAB";
    
    std::vector<int> positions = kmp.search(text, pattern);
    
    if (positions.empty()) {
        std::cout << "Pattern not found." << std::endl;
    } else {
        std::cout << "Pattern found at positions: ";
        for (int pos : positions) {
            std::cout << pos << " ";
        }
        std::cout << std::endl;
    }
    
    return 0;
}
```

出力：
```
Pattern found at positions: 10
```

この例では、テキスト "ABABDABACDABABCABAB" 内でパターン "ABABCABAB" を検索しています。アルゴリズムは正しく位置 10 を見つけ出しています。

## 6. KMPアルゴリズムの利点と欠点

利点：
- 線形時間複雑度 O(n + m)
- テキストを一度だけ走査
- 大きなテキストや長いパターンに対して効率的

欠点：
- 実装がやや複雑
- 短いパターンや小さなアルファベットに対しては、単純な文字列検索アルゴリズムの方が実際には速い場合がある

## まとめ

KMPアルゴリズムは、パターンの自己情報を利用して効率的な文字列検索を実現します。特に長いテキストや頻繁に繰り返されるパターンを含むテキストに対して有効です。アルゴリズムの鍵となる部分は失敗関数（LPS）の計算と、それを利用した効率的なスキップです。

KMPアルゴリズムは、その効率性と線形時間複雑度のため、多くの文字列処理タスクで重要な役割を果たしています。ただし、実装の複雑さや、短いパターンに対する実際の性能を考慮し、使用ケースに応じて適切なアルゴリズムを選択することが重要です。