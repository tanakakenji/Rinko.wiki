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

## 4. 実装のポイント

```python
class Node:
    def __init__(self):
        self.children = {}
        self.suffix_link = None

def ukkonen(s):
    root = Node()
    active_node = root
    active_edge = None
    active_length = 0
    remainder = 0
    
    for i in range(len(s)):
        # 拡張フェーズ
        remainder += 1
        last_new_node = None
        
        while remainder > 0:
            if active_length == 0:
                active_edge = i
            
            if s[active_edge] not in active_node.children:
                active_node.children[s[active_edge]] = Node()
                if last_new_node:
                    last_new_node.suffix_link = active_node
                last_new_node = active_node.children[s[active_edge]]
            else:
                next_node = active_node.children[s[active_edge]]
                if walk_down(next_node):
                    continue
                
                if s[next_node.start + active_length] == s[i]:
                    active_length += 1
                    if last_new_node and active_node != root:
                        last_new_node.suffix_link = active_node
                    break
                
                split_node = Node()
                active_node.children[s[active_edge]] = split_node
                split_node.children[s[i]] = Node()
                next_node.start += active_length
                split_node.children[s[next_node.start]] = next_node
                if last_new_node:
                    last_new_node.suffix_link = split_node
                last_new_node = split_node
            
            remainder -= 1
            if active_node == root and active_length > 0:
                active_length -= 1
                active_edge = i - remainder + 1
            else:
                active_node = active_node.suffix_link if active_node.suffix_link else root

    return root

def walk_down(node):
    # 実装省略
    pass
```
# Ukkonenのアルゴリズム コード詳細解説

## 1. Nodeクラス

```python
class Node:
    def __init__(self):
        self.children = {}
        self.suffix_link = None
```

- `children`: 子ノードを格納する辞書。キーは文字、値は対応するNodeオブジェクト。
- `suffix_link`: 接尾辞リンク。効率的な移動を可能にする。

## 2. ukkonenメイン関数

```python
def ukkonen(s):
    root = Node()
    active_node = root
    active_edge = None
    active_length = 0
    remainder = 0
```

- `root`: 接尾辞木のルートノード。
- `active_node`, `active_edge`, `active_length`: アクティブポイントを表す変数。
- `remainder`: 処理すべき残りの接尾辞の数。

## 3. メインループ

```python
for i in range(len(s)):
    remainder += 1
    last_new_node = None
    
    while remainder > 0:
        # ... (内部ロジック)
```

- 文字列`s`の各文字を順に処理。
- `remainder`を増やし、新しい接尾辞の処理を開始。
- `last_new_node`: 最後に作成された新しいノード（接尾辞リンクの更新に使用）。

## 4. 新しいノードの作成

```python
if s[active_edge] not in active_node.children:
    active_node.children[s[active_edge]] = Node()
    if last_new_node:
        last_new_node.suffix_link = active_node
    last_new_node = active_node.children[s[active_edge]]
```

- アクティブノードに新しい子ノードが必要な場合、作成。
- 接尾辞リンクを更新。

## 5. 既存ノードの処理

```python
else:
    next_node = active_node.children[s[active_edge]]
    if walk_down(next_node):
        continue
    
    if s[next_node.start + active_length] == s[i]:
        active_length += 1
        if last_new_node and active_node != root:
            last_new_node.suffix_link = active_node
        break
```

- 既存の子ノードがある場合の処理。
- `walk_down`: 長いエッジを処理するヘルパー関数（実装省略）。
- 文字が一致する場合、アクティブ長を増やして処理を続行。

## 6. ノードの分割

```python
split_node = Node()
active_node.children[s[active_edge]] = split_node
split_node.children[s[i]] = Node()
next_node.start += active_length
split_node.children[s[next_node.start]] = next_node
if last_new_node:
    last_new_node.suffix_link = split_node
last_new_node = split_node
```

- 既存のエッジを分割し、新しいノードを挿入。
- 接尾辞リンクを更新。

## 7. アクティブポイントの更新

```python
remainder -= 1
if active_node == root and active_length > 0:
    active_length -= 1
    active_edge = i - remainder + 1
else:
    active_node = active_node.suffix_link if active_node.suffix_link else root
```

- 処理済みの接尾辞を減らし、アクティブポイントを更新。
- ルートノードの特別な処理。

## 8. walk_down関数

```python
def walk_down(node):
    # 実装省略
    pass
```

- 長いエッジを効率的に処理するためのヘルパー関数。
- 実際の実装では、エッジの長さを考慮してアクティブポイントを適切に移動。

このコードは、Ukkonenのアルゴリズムの核心部分を実装しています。効率的な接尾辞木の構築を可能にし、文字列処理タスクで重要な役割を果たします。

## 5. 応用

- 文字列マッチング
- DNA配列解析
- データ圧縮アルゴリズム

Ukkonenのアルゴリズムは、その効率性と線形時間での構築能力により、大規模な文字列処理タスクで広く使用されています。