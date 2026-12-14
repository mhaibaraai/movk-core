---
title: remove
description: 根据 `id` 从树中移除一个节点及其所有子节点。 (此方法会**原地修改**传入的树数组)
seo:
  title: remove
  description: Remove a node from a tree by id and return the removed node, detaching its subtree from the parent in a single call.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/mutate.ts
---

## 用法

原地移除匹配节点，返回被移除的节点及其子树。找不到 ID 时返回 `undefined`。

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

const removed = Tree.remove(tree, 'b')
console.log(removed?.name) // 'Beta'
console.log(Tree.remove(tree, 'b')) // undefined
```

## API

`remove<T = any>(tree: TreeNode<T>[], targetId: string, config?: TreeConfigInput): TreeNode<T> | undefined`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T>[]" required}
  根节点数组。
  ::

  ::field{name="targetId" type="string" required}
  目标节点的字符串 ID，按配置的 ID 字段严格匹配。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="mutate"}
