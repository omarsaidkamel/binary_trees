# Binary Trees · C Data Structures

Educational C routines for creating and traversing binary trees, inspecting relationships and calculating structural properties.

## Explore the implementation

- [binary_trees.h](binary_trees.h): node representation and public interfaces.
- [0-binary_tree_node.c](0-binary_tree_node.c): node creation.
- [1-binary_tree_insert_left.c](1-binary_tree_insert_left.c) and [2-binary_tree_insert_right.c](2-binary_tree_insert_right.c): insertion.
- [6-binary_tree_preorder.c](6-binary_tree_preorder.c), [7-binary_tree_inorder.c](7-binary_tree_inorder.c), [8-binary_tree_postorder.c](8-binary_tree_postorder.c): traversals.
- [9-binary_tree_height.c](9-binary_tree_height.c) through the later numbered files: tree measurements and relationships.

Some advanced APIs are declared in the header without corresponding source implementations in this snapshot.

## Build a small driver

Requires Git and GCC on Linux/WSL.

```bash
git clone https://github.com/omarsaidkamel/binary_trees.git
cd binary_trees
cat > /tmp/tree-demo.c <<'EOF'
#include "binary_trees.h"
int main(void)
{
    binary_tree_t *root = binary_tree_node(NULL, 42);
    if (!root)
        return 1;
    binary_tree_print(root);
    binary_tree_delete(root);
    return 0;
}
EOF
gcc -Wall -Wextra -I. /tmp/tree-demo.c 0-binary_tree_node.c 3-binary_tree_delete.c binary_tree_print.c -o /tmp/tree-demo
/tmp/tree-demo
```

This demonstrates allocation, printing and cleanup of a one-node tree. Link only the implementations used by your own driver.

---

<details>
<summary>Original project notes and attribution (historical)</summary>

done

</details>
