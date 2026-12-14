---
title: toList
description: 按深度优先顺序将树转换为扁平数组，去掉子节点字段并保留已有的父节点 ID。
seo:
  title: toList
  description: 按深度优先顺序将树转换为扁平数组，去掉子节点字段并保留已有的父节点 ID。
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/convert.ts
---

## 用法

按深度优先顺序返回记录，去掉子节点字段。已有的父 ID 会保留，缺失的父 ID 不会自动补齐。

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

const rows = Tree.toList(tree)
console.log(rows.map(row => row.id)) // ['a', 'b']
```

## API

`toList<T = any>(tree: TreeNode<T> | TreeNode<T>[], config?: TreeConfigInput): T[]`{lang="ts-type"}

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
