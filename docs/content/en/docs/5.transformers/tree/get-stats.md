---
title: getStats
description: Compute statistics for a tree, including total nodes, leaves, branches, and maximum depth, to summarize its size and shape.
seo:
  title: getStats
  description: Compute statistics for a tree, including total nodes, leaves, branches, and maximum depth, to summarize its size and shape.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/validate.ts
---

## Usage

`total` counts nodes, `leaves` counts leaves and `branches` counts nodes with children. `depth` counts levels starting at one for the root.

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

console.log(Tree.getStats(tree)) // { total: 2, leaves: 1, depth: 2, branches: 1 }
```

## API

`getStats<T = any>(tree: TreeNode<T> | TreeNode<T>[], config?: TreeConfigInput): TreeStats`{lang="ts-type"}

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

:commit-changelog{prefix="transformers/tree" name="validate"}
