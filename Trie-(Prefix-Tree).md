# トライ（プレフィックスツリー）の解説とC++実装

## 1. トライとは？

トライ（Trie）は、文字列の集合を格納するためのツリー構造のデータ構造です。「プレフィックスツリー」とも呼ばれ、効率的な文字列検索を可能にします。

主な特徴：
- 共通のプレフィックス（接頭辞）を持つ文字列を同じパスで表現
- 文字列の検索を高速に行える
- 辞書やオートコンプリートなどの機能に適している

## 2. トライの基本構造

トライは、以下の要素で構成されます：

1. ノード：文字を表す
2. エッジ：文字間のつながりを表す
3. ルートノード：空の文字を表す特別なノード

各ノードは、次の情報を持ちます：
- 子ノードへのポインタ（通常、配列や連想配列で管理）
- 単語の終端を示すフラグ

## 3. C++でのトライの実装

まず、トライのノードを表すクラスを定義します：

```cpp
class TrieNode {
public:
    std::unordered_map<char, TrieNode*> children;
    bool isEndOfWord;
    
    TrieNode() : isEndOfWord(false) {}
};
```

次に、トライ全体を管理するクラスを定義します：

```cpp
class Trie {
private:
    TrieNode* root;

public:
    Trie() : root(new TrieNode()) {}

    // 文字列の挿入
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

    // 文字列の検索
    bool search(const std::string& word) const {
        TrieNode* node = findNode(word);
        return node != nullptr && node->isEndOfWord;
    }

    // プレフィックス検索
    bool startsWith(const std::string& prefix) const {
        return findNode(prefix) != nullptr;
    }

private:
    TrieNode* findNode(const std::string& str) const {
        TrieNode* current = root;
        for (char c : str) {
            if (current->children.find(c) == current->children.end()) {
                return nullptr;
            }
            current = current->children[c];
        }
        return current;
    }
};
```

## 4. トライの操作の解説

### 4.1 挿入（insert）

1. ルートノードから開始します。
2. 文字列の各文字について：
   - その文字に対応する子ノードが存在しなければ、新しいノードを作成します。
   - 対応する子ノードに移動します。
3. 最後の文字に到達したら、そのノードを単語の終端としてマークします。

例：「cat」と「car」を挿入する場合

```
     root
      |
      c
     / \
    a   a
   / \   \
  t   r   t
```

### 4.2 検索（search）

1. ルートノードから開始します。
2. 文字列の各文字について：
   - その文字に対応する子ノードが存在しなければ、検索失敗です。
   - 対応する子ノードに移動します。
3. 最後の文字に到達したら、そのノードが単語の終端としてマークされているか確認します。

### 4.3 プレフィックス検索（startsWith）

検索と同様ですが、最後のノードが単語の終端である必要はありません。

## 5. トライの利点と欠点

利点：
- 文字列の検索が高速（最大でO(m)、mは文字列の長さ）
- プレフィックスベースの検索が効率的
- 辞書やオートコンプリートに適している

欠点：
- メモリ使用量が大きい（特に文字セットが大きい場合）
- 挿入と削除の操作が比較的遅い

## 6. 使用例

```cpp
int main() {
    Trie trie;

    // 単語の挿入
    trie.insert("cat");
    trie.insert("car");
    trie.insert("dog");

    // 検索
    std::cout << "Search 'cat': " << (trie.search("cat") ? "Found" : "Not found") << std::endl;
    std::cout << "Search 'ca': " << (trie.search("ca") ? "Found" : "Not found") << std::endl;

    // プレフィックス検索
    std::cout << "Starts with 'ca': " << (trie.startsWith("ca") ? "Yes" : "No") << std::endl;
    std::cout << "Starts with 'do': " << (trie.startsWith("do") ? "Yes" : "No") << std::endl;

    return 0;
}
```

出力：
```
Search 'cat': Found
Search 'ca': Not found
Starts with 'ca': Yes
Starts with 'do': Yes
```

この例では、「cat」「car」「dog」をトライに挿入し、完全一致検索とプレフィックス検索を行っています。

## まとめ

トライは、文字列の効率的な格納と検索を可能にするデータ構造です。特に、多数の文字列から共通のプレフィックスを持つものを高速に検索する必要がある場合に有用です。ただし、メモリ使用量が大きいという欠点もあるため、使用する状況に応じて適切なデータ構造を選択することが重要です。