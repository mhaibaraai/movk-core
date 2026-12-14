---
title: forEach
description: 遍历树中的每一个节点，并执行 `visitor` 函数。`visitor` 函数可以返回 `false` 来提前终止整个遍历。
seo:
  title: forEach
  description: Traverse a tree and run a visitor callback on every node, an easy way to collect, log, or mutate nodes across all depths.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/traverse.ts
---

## 用法

以深度优先顺序访问节点。返回 `false` 停止整个遍历，其他返回值继续遍历。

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

const visited: string[] = []
Tree.forEach(tree, ({ node }) => {
  visited.push(node.id)
  return false
})
console.log(visited) // ['a']
```

## API

`forEach<T = any>(tree: TreeNode<T> | TreeNode<T>[], visitor: TreeVisitor<T>, config?: TreeConfigInput): void`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  可以传入单个根节点或根节点数组。
  ::

  ::field{name="visitor" type="TreeVisitor<T>" required}
  对每个节点调用。返回 `false` 可提前结束遍历。 回调接收 `node`、从零开始的 `depth`、`path` 和同级索引 `index`。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="traverse"}
