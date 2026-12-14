---
title: insertBefore
description: Insert a new node immediately before a target node in a tree by id, returning whether the insertion succeeded.
seo:
  title: insertBefore
  description: Insert a new node immediately before a target node in a tree by id, returning whether the insertion succeeded.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/mutate.ts
---

## Usage

Inserts a sibling before the target in place. Returns `true` on success and `false` on a miss. The new node starts with empty children.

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

const inserted = Tree.insertBefore(tree, 'b', { id: 'c', name: 'Gamma' })
console.log(inserted) // true
console.log(tree[0]?.children?.map(node => node.id)) // ['c', 'b']
```

## API

`insertBefore<T = any>(tree: TreeNode<T>[], targetId: string, newNode: T, config?: TreeConfigInput): boolean`{lang="ts-type"}

### Parameters

::field-group
  ::field{name="tree" type="TreeNode<T>[]" required}
  Array of root nodes.
  ::

  ::field{name="targetId" type="string" required}
  String ID to match exactly in the configured ID field.
  ::

  ::field{name="newNode" type="T" required}
  Data for the new sibling. Choose an unused ID.
  ::

  ::field{name="config" type="TreeConfigInput"}
  Override any of `id`, `pid` and `children`. Each omitted key defaults to its own name.
  ::
::

## Changelog

:commit-changelog{prefix="transformers/tree" name="mutate"}
