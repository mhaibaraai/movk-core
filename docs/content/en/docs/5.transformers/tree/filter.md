---
title: filter
description: Filter a tree by a predicate, keeping matching nodes along with their ancestors so the surviving branches remain navigable.
seo:
  title: filter
  description: Filter a tree by a predicate, keeping matching nodes along with their ancestors so the surviving branches remain navigable.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/transform.ts
---

## Usage

Builds a tree containing matches and their ancestors. Matching a parent does not automatically keep every descendant.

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

const result = Tree.filter(tree, ({ node }) => node.id === 'b')
console.log(result[0]?.id) // 'a'
```

## API

`filter<T = any>(tree: TreeNode<T> | TreeNode<T>[], predicate: TreePredicate<T>, config?: TreeConfigInput): TreeNode<T>[]`{lang="ts-type"}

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

:commit-changelog{prefix="transformers/tree" name="transform"}
