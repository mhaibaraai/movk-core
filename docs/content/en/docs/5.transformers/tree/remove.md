---
title: remove
description: Remove a node from a tree by id and return the removed node, detaching its subtree from the parent in a single call.
seo:
  title: remove
  description: Remove a node from a tree by id and return the removed node, detaching its subtree from the parent in a single call.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/mutate.ts
---

## Usage

Removes the match in place and returns the detached node with its subtree. A miss returns `undefined`.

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

const removed = Tree.remove(tree, 'b')
console.log(removed?.name) // 'Beta'
console.log(Tree.remove(tree, 'b')) // undefined
```

## API

`remove<T = any>(tree: TreeNode<T>[], targetId: string, config?: TreeConfigInput): TreeNode<T> | undefined`{lang="ts-type"}

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T>[]" required}
  Array of root nodes.
  ::

  ::field{name="targetId" type="string" required}
  String ID to match exactly in the configured ID field.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="mutate"}
