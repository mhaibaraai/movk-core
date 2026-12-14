---
title: findById
description: Find a single tree node by its id using the configured id field, returning the node or undefined when no match exists.
seo:
  title: findById
  description: Find a single tree node by its id using the configured id field, returning the node or undefined when no match exists.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/query.ts
---

## Usage

Uses strict equality with a string ID. Normalize IDs before building the tree. A miss returns `undefined`.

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

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  A single root node or an array of roots.
  ::

  ::field{name="id" type="string" required}
  The string ID to look up.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="query"}
