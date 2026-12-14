---
title: findAll
description: Find every node in a tree that matches a predicate, returning a flat array of matches across all branches and depth levels.
seo:
  title: findAll
  description: Find every node in a tree that matches a predicate, returning a flat array of matches across all branches and depth levels.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/query.ts
---

## Usage

Returns a flat array of matching nodes. Choose `Tree.filter` to retain ancestors.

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

const matches = Tree.findAll(tree, ({ depth }) => depth > 0)
console.log(matches.map(node => node.id)) // ['b']
```

## API

`findAll<T = any>(tree: TreeNode<T> | TreeNode<T>[], predicate: TreePredicate<T>, config?: TreeConfigInput): TreeNode<T>[]`{lang="ts-type"}

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  A single root node or an array of roots.
  ::

  ::field{name="predicate" type="TreePredicate<T>" required}
  Return `true` to match the current node. The callback receives `node`, zero-based `depth`, `path` and the sibling `index`.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="query"}
