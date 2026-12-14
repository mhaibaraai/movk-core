---
title: validate
description: 检查树中节点的 ID 与子节点结构，返回校验结果和错误列表。
seo:
  title: validate
  description: 检查树中节点的 ID 与子节点结构，返回校验结果和错误列表。
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/validate.ts
---

## 用法

读取 `isValid` 和 `errors` 判断结果。ID 必须是唯一的非空字符串，子节点字段如存在必须是数组。循环中的重复 ID 可能先被报告为重复。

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

console.log(Tree.validate(tree).isValid) // true
const result = Tree.validate([
  { id: 'a' },
  { id: 'a' }
])
console.log(result.isValid, result.errors.length) // false 1
```

## API

`validate<T = any>(tree: TreeNode<T> | TreeNode<T>[], config?: TreeConfigInput): { isValid: boolean, errors: string[] }`{lang="ts-type"}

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

:commit-changelog{prefix="transformers/tree" name="validate"}
