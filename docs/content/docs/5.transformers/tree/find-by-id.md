---
title: findById
description: 通过节点 id 在树形结构中快速查找并返回匹配节点，未找到时返回 undefined。
seo:
  title: findById
  description: Find a single tree node by its id using the configured id field, returning the node or undefined when no match exists.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/query.ts
---

## 用法

严格比较字符串 ID，未命中返回 `undefined`。请在构建树之前统一字段类型。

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

console.log(Tree.findById(tree, 'b')?.name) // 'Beta'
```

## API

`findById<T = any>(tree: TreeNode<T> | TreeNode<T>[], id: string, config?: TreeConfigInput): TreeNode<T> | undefined`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  可以传入单个根节点或根节点数组。
  ::

  ::field{name="id" type="string" required}
  要查找的字符串 ID。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="query"}
