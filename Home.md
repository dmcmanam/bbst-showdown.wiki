**Implementing AVL trees in Java**

From the [Wikipedia](https://en.wikipedia.org/wiki/AVL_tree) entry for AVL trees, an AVL tree must maintain a balance factor
> BalanceFactor(N) := Height(RightSubtree(N)) - Height(LeftSubtree(N)) 
within a specific range
> BalanceFactor(N) ∈ {–1,0,+1}

Therefore, each node in an AVL tree can either store the height of each subtree and continuously calculate the balance factor during rebalancing or each node can store the result of that calculation (-1,0,+1) and increment or decrement that value as necessary during insertions, deletions and rotations.

As of 2017 there are many c language implementations of AVL trees and few, usually only very similar recursive implementations in Java (the CS textbook version). While the recursive solution is elegant and good for academic purposes, most do not make some optimizations that are simple in an iterative environment (after one single or double rotation on insert rebalancing is complete). 

This project has an AVL tree implementation in Java using **balance factor, parent references and no recursion**.  This implementation follows the style of the red-black tree implementation in OpenJDK's TreeMap() class (parent references, iterative).  The additional complexity from removing recursion yields better performance compared to every recursive implementation I have seen.

**Implementing WAVL trees**

WAVL(Weak-AVL) trees are an attempt to get the best characteristics of both AVL and red-black trees.  This library offers an implementations of WAVL trees.
