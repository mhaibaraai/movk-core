---
title: fromList
description: 将一个扁平的、包含父子关系（通过 `pid`）的数组转换为树形结构。
seo:
  title: fromList
  description: Convert a flat array into a nested tree using configurable id, parent id, and children fields, the core of tree-structured data.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/convert.ts
---

## 用法

父节点可以排在子节点之后。父 ID 缺失、找不到或为数字 0 时，该项成为根节点。先保证 ID 唯一且类型一致。原有子节点会被重新构建。

```ts [example.ts]
import { Tree } from '@movk/core'

const list = [
  { key: 'b', parent: 'a' },
  { key: 'a', parent: null }
]
const tree = Tree.fromList(list, { id: 'key', pid: 'parent' })
console.log(tree[0]?.children?.[0]?.key) // 'b'
```

## API

`fromList<T = any>(list: T[], config?: TreeConfigInput): TreeNode<T>[]`{lang="ts-type"}

### 参数

::field-group
  ::field{name="list" type="T[]" required}
  待转换的扁平记录。先统一节点与父节点的 ID 类型。
  ::

  ::field{name="config" type="TreeConfigInput"}
  按需指定 `id`、`pid`、`children` 字段名，未指定的字段使用同名默认值。
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="convert"}
