---
title: updateNode
description: 按 id 不可变地更新树中的节点，仅重建从根到目标的路径。
seo:
  title: updateNode
  description: Immutably update a tree node by id, rebuilding only the path from root to target while keeping untouched branches by reference.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/update.ts
navigation.badge: v1.3.1
---

## 用法

返回新数组，仅重建命中节点及其祖先。找不到 ID 时返回原数组。回调要保留仍需使用的字段和子节点。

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

const next = Tree.updateNode(tree, 'b', ({ node }) => ({ ...node, name: 'New' }))
console.log(Tree.findById(next, 'b')?.name) // 'New'
console.log(Tree.findById(tree, 'b')?.name) // 'Beta'
```

## API

`updateNode<T = any>(tree: TreeNode<T>[], targetId: string, updater: TreeTransformer<T, T>, config?: TreeConfigInput): TreeNode<T>[]`{lang="ts-type"}

### 参数

::field-group
  ::field{name="tree" type="TreeNode<T>[]" required}
  根节点数组。
  ::

  ::field{name="targetId" type="string" required}
  目标节点的字符串 ID，按配置的 ID 字段严格匹配。
  ::

  ::field{name="updater" type="TreeTransformer<T, T>" required}
  返回替换目标节点的完整对象。要保留子树，请保留原节点的子节点字段。 回调接收 `node`、从零开始的 `depth`、`path` 和同级索引 `index`。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="update"}
