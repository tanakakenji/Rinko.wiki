# Trie（プレフィックスツリー）実装の詳細解説

## 1. クラス構造

### TrieNode クラス
```cpp
class TrieNode {
public:
    std::unordered_map<char, TrieNode*> children;
    bool isEndOfWord;
    
    TrieNode() : isEndOfWord(false) {}
};
```
- `children`: 子ノードを格納する連想配列。キーは文字、値は子ノードへのポインタ。
- `isEndOfWord`: このノードが単語の終端かどうかを示すフラグ。
- コンストラクタ: `isEndOfWord` を false に初期化。

### Trie クラス
```cpp
class Trie {
private:
    TrieNode* root;

public:
    Trie() : root(new TrieNode()) {}
    // ... メソッド宣言 ...
};
```
- `root`: トライのルートノードへのポインタ。
- コンストラクタ: ルートノードを生成。

## 2. 主要メソッド

### 挿入 (insert)
```cpp
void insert(const std::string& word) {
    TrieNode* current = root;
    for (char c : word) {
        if (current->children.find(c) == current->children.end()) {
            current->children[c] = new TrieNode();
        }
        current = current->children[c];
    }
    current->isEndOfWord = true;
}
```
- 文字列の各文字に対してノードを作成または移動。
- 最後の文字で `isEndOfWord` を true に設定。

### 検索 (search)
```cpp
bool search(const std::string& word) const {
    TrieNode* node = findNode(word);
    return node != nullptr && node->isEndOfWord;
}
```
- `findNode` ヘルパー関数を使用して単語の最後のノードを探す。
- ノードが存在し、単語の終端である場合に true を返す。

### 削除 (remove)
```cpp
void remove(const std strin& word) {
    removeHelper(root, word, 0);
}
```
- 再帰的なヘルパー関数 `removeHelper` を使用。
- 単語を削除し、不要になったノードを清掃。

### 部分文字列の検索 (searchSubstring)
```cpp
bool searchSubstring(const std::string& substring) const {
    return searchSubstringHelper(root, substring, 0);
}
```
- 再帰的なヘルパー関数を使用。
- 部分文字列がトライ内に存在するかを確認。

## 3. 補助メソッド

### 文字列の連結 (concatenate)
```cpp
std::string concatenate(const std::string& str1, const std::string& str2) const {
    return str1 + str2;
}
```
- 単純に2つの文字列を結合。

### スライス (slice)
```cpp
std::string slice(const std::string& str, int start, int end) const {
    return str.substr(start, end - start);
}
```
- 文字列の部分文字列を抽出。

### 分割 (split)
```cpp
std::vector<std::string> split(const std::string& str, char delimiter) const {
    // ... 実装 ...
}
```
- 指定されたデリミタで文字列を分割し、部分文字列のベクターを返す。

### ストリップ (strip)
```cpp
std::string strip(const std::string& str) const {
    auto start = std::find_if_not(str.begin(), str.end(), ::isspace);
    auto end = std std::find_if_not(str.rbegin(), str.rend(), ::isspace).base();
    return (start < end) ? std::string(start, end) : "";
}
```
- 文字列の先頭と末尾の空白を削除。

## 4. 時間複雑度

- 挿入、検索、削除: O(n), n は単語の長さ。
- 部分文字列の検索: O(n・m), n はトライの深さ、m は検索文字列の長さ。
- 文字列の連結: O(n + m), n と m は連結する文字列の長さ。
- スライス: O(m), m はスライスの長さ。
- 分割: O(n + m), n は文字列の長さ、m は分割後の部分文字列の数。
- ストリップ: O(n), n は文字列の長さ。

## 5. 使用例

`main` 関数では、各操作の使用例を示しています。これにより、Trieクラスの各メソッドがどのように機能するかを確認できます。

## 6. 最適化の可能性

- KMPアルゴリズムの実装により、部分文字列検索を最適化できる可能性があります。
- メモリ使用量を削減するために、圧縮プレフィックスツリーを実装することも考えられます。

この実装は、基本的なトライの機能と一般的な文字列操作を組み合わせたものです。実際の使用ケースに応じて、さらなる最適化や機能拡張が可能です。

```
#include <iostream>
#include <unordered_map>
#include <vector>
#include <algorithm>

class TrieNode {
public:
    std::unordered_map<char, TrieNode*> children;
    bool isEndOfWord;
    
    TrieNode() : isEndOfWord(false) {}
};

class Trie {
private:
    TrieNode* root;

public:
    Trie() : root(new TrieNode()) {}

    // 挿入 O(n), n は文字列の長さ
    void insert(const std::string& word) {
        TrieNode* current = root;
        for (char c : word) {
            if (current->children.find(c) == current->children.end()) {
                current->children[c] = new TrieNode();
            }
            current = current->children[c];
        }
        current->isEndOfWord = true;
    }

    // 検索 O(n), n は文字列の長さ
    bool search(const std::string& word) const {
        TrieNode* node = findNode(word);
        return node != nullptr && node->isEndOfWord;
    }

    // アクセス O(1) (root へのアクセス)
    TrieNode* getRoot() const {
        return root;
    }

    // 削除 O(n), n は文字列の長さ
    void remove(const std::string& word) {
        removeHelper(root, word, 0);
    }

    // 部分文字列の検索 O(n・m), n はトライの深さ、m は検索文字列の長さ
    bool searchSubstring(const std::string& substring) const {
        return searchSubstringHelper(root, substring, 0);
    }

    // 文字列の連結 O(n + m), n と m は連結する文字列の長さ
    std::string concatenate(const std::string& str1, const std::string& str2) const {
        return str1 + str2;
    }

    // スライス O(m), m はスライスの長さ
    std::string slice(const std::string& str, int start, int end) const {
        return str.substr(start, end - start);
    }

    // 分割（トークンによる）O(n + m), n は文字列の長さ、m は分割後の部分文字列の数
    std::vector<std::string> split(const std::string& str, char delimiter) const {
        std::vector<std::string> result;
        std::string current;
        for (char c : str) {
            if (c == delimiter) {
                if (!current.empty()) {
                    result.push_back(current);
                    current.clear();
                }
            } else {
                current += c;
            }
        }
        if (!current.empty()) {
            result.push_back(current);
        }
        return result;
    }

    // ストリップ（先頭と末尾の空白を削除）O(n), n は文字列の長さ
    std::string strip(const std::string& str) const {
        auto start = std::find_if_not(str.begin(), str.end(), ::isspace);
        auto end = std::find_if_not(str.rbegin(), str.rend(), ::isspace).base();
        return (start < end) ? std::string(start, end) : "";
    }

private:
    TrieNode* findNode(const std::string& word) const {
        TrieNode* current = root;
        for (char c : word) {
            if (current->children.find(c) == current->children.end()) {
                return nullptr;
            }
            current = current->children[c];
        }
        return current;
    }

    bool removeHelper(TrieNode* node, const std::string& word, size_t index) {
        if (index == word.length()) {
            if (!node->isEndOfWord) {
                return false;
            }
            node->isEndOfWord = false;
            return node->children.empty();
        }

        char c = word[index];
        if (node->children.find(c) == node->children.end()) {
            return false;
        }

        bool shouldDeleteChild = removeHelper(node->children[c], word, index + 1);

        if (shouldDeleteChild) {
            delete node->children[c];
            node->children.erase(c);
            return node->children.empty() && !node->isEndOfWord;
        }

        return false;
    }

    bool searchSubstringHelper(TrieNode* node, const std::string& substring, size_t index) const {
        if (index == substring.length()) {
            return true;
        }

        char c = substring[index];
        if (node->children.find(c) == node->children.end()) {
            return false;
        }

        return searchSubstringHelper(node->children[c], substring, index + 1);
    }
};

// 使用例
int main() {
    Trie trie;

    // 挿入
    trie.insert("hello");
    trie.insert("world");

    // 検索
    std::cout << "Search 'hello': " << (trie.search("hello") ? "Found" : "Not found") << std::endl;
    std::cout << "Search 'world': " << (trie.search("world") ? "Found" : "Not found") << std::endl;
    std::cout << "Search 'hell': " << (trie.search("hell") ? "Found" : "Not found") << std::endl;

    // 部分文字列の検索
    std::cout << "Substring search 'ell': " << (trie.searchSubstring("ell") ? "Found" : "Not found") << std::endl;

    // 文字列の連結
    std::cout << "Concatenate 'hello' and 'world': " << trie.concatenate("hello", "world") << std::endl;

    // スライス
    std::cout << "Slice 'helloworld' (2, 7): " << trie.slice("helloworld", 2, 7) << std::endl;

    // 分割
    std::vector<std::string> splitResult = trie.split("hello,world,cpp", ',');
    std::cout << "Split 'hello,world,cpp' by ',': ";
    for (const auto& s : splitResult) {
        std::cout << s << " ";
    }
    std::cout << std::endl;

    // ストリップ
    std::cout << "Strip '  hello world  ': '" << trie.strip("  hello world  ") << "'" << std::endl;

    // 削除
    trie.remove("hello");
    std::cout << "After removing 'hello', search 'hello': " << (trie.search("hello") ? "Found" : "Not found") << std::endl;

    return 0;
}
```