## Safe B-Tree maps and sets

If iterator invalidation would otherwise prevent you from using the B-tree, it may make sense to consider `safe_btree_map` or `safe_btree_set`. These containers keep a generation count, which is incremented every time there is an insertion or deletion. Iterators for these containers keep a copy of their current position's key and the last-valid generation count. When accessed, the iterator will reposition itself using its last-current key.

Safe versions of `btree_multiset` and `btree_multimap` are not provided.

In one common scenario, the only reason to keep an iterator across mutations to the container is to erase elements while performing a sequential scan. For this limited use-case, the `erase()` method returns an iterator at the next position in the tree.

