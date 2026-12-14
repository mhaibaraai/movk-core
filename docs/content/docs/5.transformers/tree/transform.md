---
title: transform
description: 遍历树并根据 `transformer` 函数返回一个具有新结构的新树。
seo:
  title: transform
  description: Transform every node of a tree with a mapper function, returning a new tree whose nodes carry reshaped data and the same structure.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/transform.ts
---

## 用法

子节点先转换。回调返回新的节点数据，方法按原有层级重建子节点。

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

const result = Tree.transform(tree, ({ node }) => ({ key: node.id }))
console.log(result[0]?.children?.[0]?.key) // 'b'
```

## API

`transform<T = any, R = any>(tree: TreeNode<T> | TreeNode<T>[], transformer: TreeTransformer<T, R>, config?: TreeConfigInput): TreeNode<R>[]`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  可以传入单个根节点或根节点数组。
  ::

  ::field{name="transformer" type="TreeTransformer<T, R>" required}
  返回新节点的数据，子节点由方法重建。 回调接收 `node`、从零开始的 `depth`、`path` 和同级索引 `index`。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="transform"}
