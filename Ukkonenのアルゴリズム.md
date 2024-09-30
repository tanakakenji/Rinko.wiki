# Ukkonenのアルゴリズム解説

Ukkonenのアルゴリズムは、1995年にEsko Ukkonenによって発表された、文字列の接尾辞木を線形時間で構築するアルゴリズムです。

## 1. 基本概念

- **オンライン性**: 文字列を左から右へ1文字ずつ処理し、各段階で部分文字列の接尾辞木を維持します。
- **アクティブポイント**: 現在の部分木に挿入すべき最短の接尾辞を示すポインタ。
- **末尾トリック**: 共通の末尾を持つ接尾辞をまとめて処理することで効率化を図ります。

## 2. 主要なステップ

1. **拡張**: 新しい文字を追加し、既存の接尾辞木を更新します。
2. **分岐**: 必要に応じて新しい分岐を作成します。
3. **リンク付け**: 接尾辞リンクを更新して、次の処理を効率化します。

## 3. アルゴリズムの特徴

- **時間複雑度**: O(n)（nは文字列の長さ）
- **空間複雑度**: O(n)

ご指摘ありがとうございます。確かに説明が早すぎましたね。もう少しゆっくりと、各行の意味を詳しく解説していきましょう。また、`#include <unordered_map>`についても説明します。

## 4. 解説

まず、ヘッダーファイルから始めましょう：

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <unordered_map>
```

これらは、C++のライブラリをプログラムに含める指示です。

- `<iostream>`: 入出力操作のためのライブラリです。例えば、`cout`を使って画面に文字を表示できます。
- `<string>`: 文字列を扱うためのライブラリです。
- `<vector>`: 動的配列を使うためのライブラリです。
- `<unordered_map>`: ハッシュテーブルを使うためのライブラリです。キーと値のペアを格納でき、高速な検索が可能です。

特に`<unordered_map>`について詳しく説明しましょう。これは、キーと値のペアを保存するデータ構造です。例えば、文字（キー）と対応するノードへのポインタ（値）を関連付けて保存したい場合に使います。通常の配列と違い、キーを使って直接値にアクセスできるので、子ノードの検索が高速になります。

次に、`Node`クラスの定義を見ていきましょう：

```cpp
class Node {
public:
    std::unordered_map<char, Node*> children;
    Node* suffix_link;
    int start;
    int* end;

    Node(int start, int* end) : start(start), end(end), suffix_link(nullptr) {}
};
```

ここでは、接尾辞木のノードを表現するクラスを定義しています。一行ずつ見ていきましょう：

1. `std::unordered_map<char, Node*> children;`
   - これは子ノードを格納するためのハッシュテーブルです。
   - キーは文字（`char`）で、値は子ノードへのポインタ（`Node*`）です。
   - これにより、特定の文字に対応する子ノードを素早く見つけられます。

2. `Node* suffix_link;`
   - これは接尾辞リンクを表すポインタです。
   - 効率的な移動のために使用されます。

3. `int start;`
   - このノードが表す部分文字列の開始位置です。

4. `int* end;`
   - 部分文字列の終了位置へのポインタです。
   - ポインタを使用することで、複数のノードで同じ終了位置を共有できます。

5. `Node(int start, int* end) : start(start), end(end), suffix_link(nullptr) {}`
   - これはコンストラクタです。ノードを作成する時に呼び出されます。
   - `start`と`end`を初期化し、`suffix_link`を`nullptr`（何も指していない状態）に設定します。

次に、`SuffixTree`クラスの冒頭部分を見ていきましょう：

```cpp
class SuffixTree {
private:
    std::string text;
    Node* root;
    Node* active_node;
    int active_edge;
    int active_length;
    int remaining;
    int leaf_end;
    int* root_end;
    int* split_end;
    std::vector<Node*> nodes;

public:
    SuffixTree(const std::string& str) : text(str), active_node(nullptr), 
                                         active_edge(-1), active_length(0), 
                                         remaining(0), leaf_end(-1) {
        root_end = new int(-1);
        split_end = new int(-1);
        root = new Node(-1, root_end);
        active_node = root;
        for (int i = 0; i < text.length(); i++) {
            extend_suffix_tree(i);
        }
    }

    // ... (他のメソッドはここに実装します)
};
```

このクラスは接尾辞木全体を管理します。メンバ変数を一つずつ見ていきましょう：

1. `std::string text;`
   - 接尾辞木を構築する元の文字列です。

2. `Node* root;`
   - 接尾辞木のルートノードへのポインタです。

3. `Node* active_node;`
   - 現在のアクティブノードを指すポインタです。

4. `int active_edge;`
   - アクティブエッジを表す索引です。

5. `int active_length;`
   - アクティブ長さを表します。

6. `int remaining;`
   - まだ処理していない接尾辞の数です。

7. `int leaf_end;`
   - 葉ノードの終了位置です。

8. `int* root_end;`と`int* split_end;`
   - ルートと分割ノードの終了位置へのポインタです。

9. `std::vector<Node*> nodes;`
   - 作成したすべてのノードへのポインタを保存するベクターです。

コンストラクタでは、これらの変数を初期化し、接尾辞木の構築を開始します。`extend_suffix_tree`メソッドを文字列の各文字に対して呼び出すことで、木を徐々に構築していきます。

ありがとうございます。それでは、`extend_suffix_tree`メソッドの実装を詳しく見ていきましょう。このメソッドは、Ukkonenのアルゴリズムの核心部分です。

```cpp
void extend_suffix_tree(int pos) {
    leaf_end = pos;
    remaining++;
    Node* last_new_node = nullptr;

    while (remaining > 0) {
        if (active_length == 0) {
            active_edge = pos;
        }

        // ... (続く)
```

1. `leaf_end = pos;`
   - 現在の位置を葉の終端として設定します。これにより、すべての葉ノードが自動的に拡張されます。

2. `remaining++;`
   - 処理すべき接尾辞の数を増やします。新しい文字が追加されたので、新しい接尾辞が生まれます。

3. `Node* last_new_node = nullptr;`
   - 最後に作成された新しいノードを追跡するためのポインタです。接尾辞リンクの設定に使用します。

4. `while (remaining > 0) {`
   - 処理すべき接尾辞がある限り、ループを続けます。

5. `if (active_length == 0) { active_edge = pos; }`
   - アクティブ長さが0の場合、新しい文字位置をアクティブエッジとして設定します。

続いて、新しいノードを作成するか、既存のノードを拡張するかを判断します：

```cpp
        if (active_node->children.find(text[active_edge]) == active_node->children.end()) {
            // 新しい葉ノードを作成
            active_node->children[text[active_edge]] = new Node(pos, &leaf_end);
            nodes.push_back(active_node->children[text[active_edge]]);

            // 接尾辞リンクを更新
            if (last_new_node != nullptr) {
                last_new_node->suffix_link = active_node;
                last_new_node = nullptr;
            }
        } else {
            // 既存のノードの処理（後で詳しく説明します）
        }
```

6. `if (active_node->children.find(text[active_edge]) == active_node->children.end()) {`
   - アクティブノードに、現在の文字（`text[active_edge]`）に対応する子ノードがあるかチェックします。

7. 新しい葉ノードを作成：
   - `active_node->children[text[active_edge]] = new Node(pos, &leaf_end);`
     新しい葉ノードを作成し、アクティブノードの子として追加します。
   - `nodes.push_back(active_node->children[text[active_edge]]);`
     作成したノードをノードリストに追加します（メモリ管理のため）。

8. 接尾辞リンクの更新：
   - 前回作成したノード（`last_new_node`）がある場合、その接尾辞リンクを現在のアクティブノードに設定します。
   - `last_new_node`をリセットします。

既存のノードを処理する部分を見ていきましょう：

```cpp
        } else {
            Node* next = active_node->children[text[active_edge]];
            if (walk_down(next)) {
                continue;
            }
            // 既存のエッジで文字が一致する場合
            if (text[next->start + active_length] == text[pos]) {
                active_length++;
                // 接尾辞リンクを更新して終了
                if (last_new_node != nullptr && active_node != root) {
                    last_new_node->suffix_link = active_node;
                    last_new_node = nullptr;
                }
                break;
            }
```

9. `Node* next = active_node->children[text[active_edge]];`
   - 既存の子ノードを取得します。

10. `if (walk_down(next)) { continue; }`
    - `walk_down`関数（実装は省略）は、現在のエッジが処理中の文字列よりも長い場合に、アクティブポイントを適切に調整します。

11. 文字の一致をチェック：
    - 既存のエッジの文字と新しい文字が一致する場合、アクティブ長さを増やし、必要に応じて接尾辞リンクを更新して、このイテレーションを終了します。

最後に、ノードの分割が必要な場合の処理を見ていきましょう：

```cpp
            // 分岐が必要な場合
            *split_end = next->start + active_length - 1;
            Node* split = new Node(next->start, split_end);
            nodes.push_back(split);
            active_node->children[text[active_edge]] = split;
            split->children[text[pos]] = new Node(pos, &leaf_end);
            nodes.push_back(split->children[text[pos]]);
            next->start += active_length;
            split->children[text[next->start]] = next;

            // 接尾辞リンクを更新
            if (last_new_node != nullptr) {
                last_new_node->suffix_link = split;
            }
            last_new_node = split;
        }

        remaining--;
        // アクティブポイントの更新（詳細は省略）
    }
}
```

12. ノードの分割：
    - 新しい分割ノードを作成し、既存のエッジを2つに分割します。
    - 新しい葉ノードを作成し、分割ノードの子として追加します。
    - 既存のノードの開始位置を調整し、分割ノードの子として再配置します。

13. 接尾辞リンクの更新：
    - 前回作成したノードがある場合、その接尾辞リンクを新しい分割ノードに設定します。
    - 現在の分割ノードを`last_new_node`として記録します。

14. `remaining--;`
    - 処理した接尾辞の数を減らします。

15. アクティブポイントの更新：
    - ルートノードや接尾辞リンクを使用して、次の処理のためにアクティブポイントを適切に移動します。

このように、Ukkonenのアルゴリズムは複雑ですが、各ステップで効率的に接尾辞木を構築しています。アクティブポイントの概念と接尾辞リンクを使うことで、線形時間での構築を実現しています。

いかがでしょうか？各部分の役割がより明確になりましたか？何か質問や、さらに詳しく知りたい部分はありますか？