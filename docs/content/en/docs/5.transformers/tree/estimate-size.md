---
title: estimateSize
description: Count all nodes in a tree or forest.
seo:
  title: estimateSize
  description: Count all nodes in a tree or forest.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/convert.ts
---

## Usage

Counts every reachable node. Use `Tree.getStats` if you also need depth or leaf counts.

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

console.log(Tree.estimateSize(tree)) // 2
```

## API

`estimateSize<T = any>(tree: TreeNode<T> | TreeNode<T>[], config?: TreeConfigInput): number`{lang="ts-type"}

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
