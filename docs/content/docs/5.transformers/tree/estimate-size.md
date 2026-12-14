---
title: estimateSize
description: 统计树中所有可达节点的数量。
seo:
  title: estimateSize
  description: 统计树中所有可达节点的数量。
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/convert.ts
---

## 用法

遍历所有可达节点并返回数量。只需要节点数时使用此方法，统计深度和叶子数请用 `Tree.getStats`。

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

console.log(Tree.estimateSize(tree)) // 2
```

## API

`estimateSize<T = any>(tree: TreeNode<T> | TreeNode<T>[], config?: TreeConfigInput): number`{lang="ts-type"}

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

:commit-changelog{prefix="transformers/tree" name="convert"}
