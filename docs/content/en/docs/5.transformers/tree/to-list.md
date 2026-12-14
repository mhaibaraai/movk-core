---
title: toList
description: Flatten nodes in depth-first order, removing the children field and preserving existing parent IDs.
seo:
  title: toList
  description: Flatten nodes in depth-first order, removing the children field and preserving existing parent IDs.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/convert.ts
---

## Usage

Returns records in depth-first order without the children field. Existing parent IDs survive. Missing parent IDs are not inferred.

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

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  A single root node or an array of roots.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="convert"}
