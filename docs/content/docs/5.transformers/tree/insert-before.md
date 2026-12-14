---
title: insertBefore
description: 在目标节点之前插入一个新节点。 (此方法会**原地修改**传入的树数组)
seo:
  title: insertBefore
  description: Insert a new node immediately before a target node in a tree by id, returning whether the insertion succeeded.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/mutate.ts
---

## 用法

按目标 ID 在同级前方原地插入。成功返回 `true`，未命中返回 `false`。新节点的子节点列表初始化为空。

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

const inserted = Tree.insertBefore(tree, 'b', { id: 'c', name: 'Gamma' })
console.log(inserted) // true
console.log(tree[0]?.children?.map(node => node.id)) // ['c', 'b']
```

## API

`insertBefore<T = any>(tree: TreeNode<T>[], targetId: string, newNode: T, config?: TreeConfigInput): boolean`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T>[]" required}
  根节点数组。
  ::

  ::field{name="targetId" type="string" required}
  目标节点的字符串 ID，按配置的 ID 字段严格匹配。
  ::

  ::field{name="newNode" type="T" required}
  新节点的数据。请使用尚未占用的 ID。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="mutate"}
