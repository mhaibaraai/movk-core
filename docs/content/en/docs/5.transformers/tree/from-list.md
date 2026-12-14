---
title: fromList
description: Convert a flat array into a nested tree using configurable id, parent id, and children fields, the core of tree-structured data.
seo:
  title: fromList
  description: Convert a flat array into a nested tree using configurable id, parent id, and children fields, the core of tree-structured data.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/convert.ts
---

## Usage

Children can precede parents. A missing, unmatched or falsy parent ID (including numeric zero) creates a root. Use unique IDs of the same type. Existing children are rebuilt.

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

### Parameters

::field-group
  ::field{name="list" type="T[]" required}
  Flat records. Normalize the types of node and parent IDs before conversion.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="convert"}
