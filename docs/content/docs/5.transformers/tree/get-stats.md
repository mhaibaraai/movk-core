---
title: getStats
description: 获取关于树的统计信息，如总节点数、叶子节点数、深度等。
seo:
  title: getStats
  description: Compute statistics for a tree, including total nodes, leaves, branches, and maximum depth, to summarize its size and shape.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/validate.ts
---

## 用法

`total` 是节点总数，`leaves` 是叶子数，`branches` 是有子节点的节点数。`depth` 是最大层数，根节点算第一层。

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

console.log(Tree.getStats(tree)) // { total: 2, leaves: 1, depth: 2, branches: 1 }
```

## API

`getStats<T = any>(tree: TreeNode<T> | TreeNode<T>[], config?: TreeConfigInput): TreeStats`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  可以传入单个根节点或根节点数组。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="validate"}
