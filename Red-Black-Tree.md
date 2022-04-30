## What is RB-Tree?
A Red-Black tree is a self-balancing binary search tree. Each node stores an extra bit representing **_color_** (🔴 or ⚫), used to ensure that the tree remains balanced during insertions and deletions. In .NET [SortedSet](https://github.com/microsoft/referencesource/blob/master/System/compmod/system/collections/generic/sortedset.cs) is implemented using RB-tree.

## Properties of RB-tree to balance its height:
✔️ Every node is either 🔴 or ⚫  
✔️ Root is ⚫ and leaves (NIL's) is ⚫  
✔️ If a node is 🔴, then its parent and both its children are ⚫  
✔️ All simple paths from any node _x_ to a descendant leaf have the same number of ⚫ nodes = black-height(x);

## Applications
✔️ Act as building blocks in other data structures used in [computational geometry](https://en.wikipedia.org/wiki/Computational_geometry).  
✔️ Used to construct [associative arrays](https://en.wikipedia.org/wiki/Associative_array) and [sets](https://en.wikipedia.org/wiki/Set_(computer_science)).  
✔️ [CFS (Completely Fair Scheduler)](https://en.wikipedia.org/wiki/Completely_Fair_Scheduler) used in current Linux kernels.  
✔️ [`epoll`](https://en.wikipedia.org/wiki/Epoll) system call implementation

## Comparison with AVL Tree
AVL Trees are more rigidly balanced and hence provide faster lookups. Thus for a lookup intensive task use an AVL tree.