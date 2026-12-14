---
title: filter
description: 根据 `predicate` 过滤树，只保留满足条件的节点及其所有父节点。
seo:
  title: filter
  description: Filter a tree by a predicate, keeping matching nodes along with their ancestors so the surviving branches remain navigable.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/transform.ts
---

## 用法

返回新树，保留命中的节点和通向它们的祖先。父节点命中不会自动保留全部子节点。

```ts [example.ts]
import { Tree } from '@movk/core'

const tree = [
  {
    id: 'a',
    name: 'Alpha',
    children: [
      { id: 'b', name: 'Beta' }
    ]
  }
]

const result = Tree.filter(tree, ({ node }) => node.id === 'b')
console.log(result[0]?.id) // 'a'
```

## API

`filter<T = any>(tree: TreeNode<T> | TreeNode<T>[], predicate: TreePredicate<T>, config?: TreeConfigInput): TreeNode<T>[]`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  可以传入单个根节点或根节点数组。
  ::

  ::field{name="predicate" type="TreePredicate<T>" required}
  返回 `true` 表示当前节点匹配。 回调接收 `node`、从零开始的 `depth`、`path` 和同级索引 `index`。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="transform"}
