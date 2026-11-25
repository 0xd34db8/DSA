# Code

```cpp

node* deleteBST(node* root, int val){
    // base case
    if(root == nullptr)
        return root;

// =========================== Found ========================
    if(root->val == val){

        // no child
        if(root->left == nullptr && root->right == nullptr){
            delete root;
            return nullptr;
        }

        /*==1 child==*/
        //                   left
        if(root->left != nullptr && root->right == nullptr){
            node* temp = root->left;
            delete root;
            return temp;
        }
        //                  right
        if(root->right != nullptr && root->left == nullptr){
            node* temp = root->right;
            delete root;
            return temp;
        }
        /*===========*/


        // 2 child
        if(root->left != nullptr && root->right != nullptr){
            int minNode = minBST(root->right) -> val;
            root->val = minNode;
            root->right = deleteBST(root->right, minNode);
            return root;
        }

        return root;
    }

// =========================Not Found========================

    // go left
    else if(root->val > val){
        root->left = deleteBST(root->left, val);
        return root;
    }

    // go right
    else{
        root->right = deleteBST(root->right, val);
        return root;
    }

}

```

# Explanation

### No Child

Just delete the node
and return nullptr (so the parent's pointer is cleared)

### 1 Child

<img src="./images/1_child.png" alt="1_child" width="400">

For any child:

- Store the Left/Right child in temp
- Delete Root
- Return temp

The deleted node is bypassed, and its child takes its place.

### 2 Child

<img src="./images/2_child.png" alt="2_child" width="400">

Suppose you're deleting 50 from this BST:

```plaintext
          50
        /    \
      30      70
     / \     / \
   20  40   60  80
```

`50` has two children, so if you just delete it, you'd have two separate subtrees. You need to reconnect them while preserving the BST property.

=> You find the smallest node in the right subtree of the node you're deleting.

In this example, the right subtree is:

```plaintext
       70
      / \
     60  80
```

The smallest value in it is `60`.

Because `60` is the `next greater value` after `50` in BST order:

- Everything in the left subtree of `50` is smaller than `50`.
- Everything in the right subtree of `50` is greater than `50`.
- `60` is the smallest of those greater values.

  So `60` can safely replace `50` without breaking the BST ordering.

  => Replace the value, not the node `root->val = minNode;`

  ```plaintext
  Before:                  After:

       50                     60
      /  \                   /  \
    30    70               30    70
         / \                     / \
        60  80                  60  80
  ```

Notice how there are two 60s now. That's temporary. You haven't finished deleting yet.

Delete the duplicate from the right subtree: `root->right = deleteBST(root->right, minNode);`

- You recursively go into the right subtree and delete the `original 60` that you copied.

- Since that `original 60` was the minimum node in the right subtree, it `cannot have a left child`.

So the `original 60` will have either:

- `No children` → simply deleted.
- `One right child` → replaced with its right child.

Both cases are already handled by your existing deletion logic.

Now the BST is valid, and the `original 50` is effectively gone:

```plaintext
        60
      /    \
    30      70
   / \       \
 20  40      80
```

Now `return root;` Because the original node hasn't been deleted. You only changed its value and removed the duplicate successor from the right subtree.

The root of this subtree is still valid, so you return it to the parent (or back to the caller if this was the main root).

The entire logic in one sentence

> Replace the node with the smallest value in its right subtree (its inorder successor), then recursively delete that original value from the right subtree.

The two-child case basically converts a difficult deletion into an easier one-child-or-no-child deletion.
