---
title: transform
description: Transform every node of a tree with a mapper function, returning a new tree whose nodes carry reshaped data and the same structure.
seo:
  title: transform
  description: Transform every node of a tree with a mapper function, returning a new tree whose nodes carry reshaped data and the same structure.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/transform.ts
---

## Usage

Children are transformed first. Return the new node data from the callback. The method rebuilds the child arrays.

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

const result = Tree.transform(tree, ({ node }) => ({ key: node.id }))
console.log(result[0]?.children?.[0]?.key) // 'b'
```

## API

`transform<T = any, R = any>(tree: TreeNode<T> | TreeNode<T>[], transformer: TreeTransformer<T, R>, config?: TreeConfigInput): TreeNode<R>[]`{lang="ts-type"}

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T> | TreeNode<T>[]" required}
  A single root node or an array of roots.
  ::

  ::field{name="transformer" type="TreeTransformer<T, R>" required}
  Return the new node data. The method rebuilds child arrays. The callback receives `node`, zero-based `depth`, `path` and the sibling `index`.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="transform"}
