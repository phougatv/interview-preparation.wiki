## Definition
**Jump search** or **Block search** is a searching algorithm for _sorted_ lists/arrays. The basic idea is to check fewer elements by jumping/skipping a block (of fixed number of elements) and moving to the block where the specified item may exist. Once the execution reaches that block, it then performs a linear search on it.

> `√n` is Math.Sqrt(n)

Time complexity -
- Best case: `1`
- Average case: `O(√n)`
- Worst case: `O(√n)`

Where `n` is the total number of elements in the sorted list and `√n` is the size of the block.

## Optimal block size
In worst case, when element does not exist in the sorted list, we have to do `n / m` jumps to reach to the last block, inside this block we will perform the linear search. Since the element does not exist, we have to do compare all elements in the block (`m - 1` comparisons). Therefore total number of comparisons performed: `((n/m) + m - 1)`. The value of this function will be minimum when `m = √n`, thus it becomes the optimal block size.