---
title: forEach
description: Traverse a tree and run a visitor callback on every node, an easy way to collect, log, or mutate nodes across all depths.
seo:
  title: forEach
  description: Traverse a tree and run a visitor callback on every node, an easy way to collect, log, or mutate nodes across all depths.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/traverse.ts
---

## Usage

Visits nodes depth first. Returning `false` stops the entire traversal. Other results continue it.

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

const visited: string[] = []
Tree.forEach(tree, ({ node }) => {
  visited.push(node.id)
  return false
})
console.log(visited) // ['a']
```

## API

`forEach<T = any>(tree: TreeNode<T> | TreeNode<T>[], visitor: TreeVisitor<T>, config?: TreeConfigInput): void`{lang="ts-type"}

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  A single root node or an array of roots.
  ::

  ::field{name="visitor" type="TreeVisitor<T>" required}
  Called for each visited node. Return `false` to end the traversal. The callback receives `node`, zero-based `depth`, `path` and the sibling `index`.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="traverse"}
