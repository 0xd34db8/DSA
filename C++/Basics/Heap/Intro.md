Heap is a **Binary Tree** where:

- every level is filled except possibly the last level
- insertion is done from the left

Heap is also known as **complete BT**

### Insertion Example

**Insertion is done from left to right, without leaving gaps.**

consider inserting `1, 2, 3, 4, 5, 6` into a heap.

After inserting 1, 2, 3

```plaintext
       1
      / \
     2   3
```

After inserting 4

```plaintext
       1
      / \
     2   3
    /
   4
```

After inserting 5

```plaintext
       1
      / \
     2   3
    / \
   4   5
```

After inserting 6

```plaintext
       1
      / \
     2   3
    / \ /
   4  5 6
```

**Notice:**

- The last level is filled from left to right.
- No position is skipped.
- You cannot insert `6` as the right child of `3` while leaving the left child empty.

This is the **Complete Binary Tree** property used by heaps.

### Types of Heaps:

**Max Heap**

parent node is always greater than or equal to its children

Example:

```plaintext
          50
         /  \
       30    40
      / \    /
    10  20  35
```

- Root contains the maximum element (`50`).
- Every parent is greater than or equal to its children.
- The largest element can be accessed in O(1) time.

**Min Heap**

parent node is always smaller than or equal to its children

Example:

```plaintext
          10
         /  \
       20    15
      / \    /
    30  40  25
```

- Root contains the minimum element (`10`).
- Every parent is smaller than or equal to its children.
- The smallest element can be accessed in O(1) time.

**Comparison**

| Property         | Max Heap       | Min Heap       |
| ---------------- | -------------- | -------------- |
| Root             | Maximum        | Minimum        |
| Parent vs Child  | Parent ≥ Child | Parent ≤ Child |
| Access root      | O(1)           | O(1)           |
| Insertion        | O(log n)       | O(log n)       |
| Deletion of root | O(log n)       | O(log n)       |

### Formulas

(0-based indexing)

| Node        | Formula       |
| ----------- | ------------- |
| Node        | `i`           |
| Left Child  | `2 * i + 1`   |
| Right Child | `2 * i + 2`   |
| Parent      | `(i - 1) / 2` |

Where `i` is the index of the current node.

**Note:** Parent formula uses integer division (floor).
