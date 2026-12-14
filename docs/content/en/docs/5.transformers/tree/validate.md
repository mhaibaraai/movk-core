---
title: validate
description: Check tree IDs and children and return a validation result with errors.
seo:
  title: validate
  description: Check tree IDs and children and return a validation result with errors.
links:
  - label: GitHub
    icon: i-lucide-github
    to: https://github.com/mhaibaraai/movk-core/blob/main/src/transformers/tree/validate.ts
---

## Usage

Inspect `isValid` and `errors`. IDs must be unique nonempty strings. If present, children must be an array. A cycle can surface as a duplicate ID.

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

console.log(Tree.validate(tree).isValid) // true
const result = Tree.validate([
  { id: 'a' },
  { id: 'a' }
])
console.log(result.isValid, result.errors.length) // false 1
```

## API

`validate<T = any>(tree: TreeNode<T> | TreeNode<T>[], config?: TreeConfigInput): { isValid: boolean, errors: string[] }`{lang="ts-type"}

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
