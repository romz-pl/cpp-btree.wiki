# Introduction

C++ B-tree containers have the same interface as the standard C++ containers, so it is relatively simple to replace `map` with `btree_map`, and `set` with `btree_set`, and `multimap` with `btree_multimap`, and `multiset` with `btree_multiset`. All the standard features (e.g., forward and reverse iterators) and operations (e.g., find, insert, add, lower_bound, upper_bound) are supported.

These containers take the same template parameters as the STL containers: the `Key` type, the `Data` type (for maps), a `Compare` function (optional), and an `Allocator` (optional). They take one additional template parameter, suggesting its node size. Based on experimental results for a variety of data types, the node size is set by default to 256 bytes, around the size of one or two L2 cache lines on most modern processors. The node size is the 4th template parameter for sets and the 5th template parameter for maps. All types are declared in the `btree` namespace:

```C++
namespace btree { 
   template < 
      typename Key, 
      typename Value,
      typename Compare = std::less< Key >,
      typename Alloc = std::allocator< std::pair< const Key, Value > >,
      int TargetNodeSize = 256 > 
   class btree_map; 
} 
```




## Biased insertion and deletion

The insertion and deletion routines have special support to avoid unnecessary rebalancing of perfectly full trees.  

* **Biased insertion**: special-case code ensures that when keys are inserted in ascending or descending order, the resulting tree will be completely full. 

* **Biased deletion**: special-case code avoids rebalancing when removing the first or last element.


[More information...](https://code.google.com/archive/p/cpp-btree/wikis/UsageInstructions.wiki)

