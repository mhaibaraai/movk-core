---
title: findAll
description: 查找并返回所有满足 `predicate` 条件的节点。
seo:
  title: findAll
  description: Find every node in a tree that matches a predicate, returning a flat array of matches across all branches and depth levels.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/query.ts
---

## 用法

返回匹配节点组成的扁平数组。若要保留祖先路径，使用 `Tree.filter`。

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

const matches = Tree.findAll(tree, ({ depth }) => depth > 0)
console.log(matches.map(node => node.id)) // ['b']
```

## API

`findAll<T = any>(tree: TreeNode<T> | TreeNode<T>[], predicate: TreePredicate<T>, config?: TreeConfigInput): TreeNode<T>[]`{lang="ts-type"}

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
