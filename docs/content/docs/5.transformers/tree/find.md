---
title: find
description: 查找并返回第一个满足 `predicate` 条件的节点。
seo:
  title: find
  description: Find the first tree node that matches a predicate during traversal, returning the node or undefined when nothing matches.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/query.ts
---

## 用法

深度优先查找，首次命中即停止。没有匹配项时返回 `undefined`。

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

console.log(Tree.find(tree, ({ depth }) => depth === 1)?.id) // 'b'
```

## API

`find<T = any>(tree: TreeNode<T> | TreeNode<T>[], predicate: TreePredicate<T>, config?: TreeConfigInput): TreeNode<T> | undefined`{lang="ts-type"}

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

:commit-changelog{prefix="transformers/tree" name="query"}
