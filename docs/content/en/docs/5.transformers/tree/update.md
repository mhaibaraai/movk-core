---
title: updateNode
description: Immutably update a tree node by id, rebuilding only the path from root to target while keeping untouched branches by reference.
seo:
  title: updateNode
  description: Immutably update a tree node by id, rebuilding only the path from root to target while keeping untouched branches by reference.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/update.ts
navigation.badge: v1.3.1
---

## Usage

Rebuilds only the matching node and its ancestors. A miss returns the original array. Preserve any needed fields and children in the callback.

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

const next = Tree.updateNode(tree, 'b', ({ node }) => ({ ...node, name: 'New' }))
console.log(Tree.findById(next, 'b')?.name) // 'New'
console.log(Tree.findById(tree, 'b')?.name) // 'Beta'
```

## API

`updateNode<T = any>(tree: TreeNode<T>[], targetId: string, updater: TreeTransformer<T, T>, config?: TreeConfigInput): TreeNode<T>[]`{lang="ts-type"}

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T>[]" required}
  Array of root nodes.
  ::

  ::field{name="targetId" type="string" required}
  String ID to match exactly in the configured ID field.
  ::

  ::field{name="updater" type="TreeTransformer<T, T>" required}
  Return the complete replacement node. Preserve its children field to keep the subtree. The callback receives `node`, zero-based `depth`, `path` and the sibling `index`.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="update"}
