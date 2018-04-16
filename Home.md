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

## Limitations

As described below, there are a few limitations of the C++ B-tree. 

* Insertions into and deletions from B-tree containers **invalidate** existing iterators. See the discussion of "safe maps" and "safe sets", below. 

* Iterator increment and decrement operations are slightly slower than their standard counterparts. 

* Due to a certain optimization (see the discussion of 3-way compare functions, below), this library depends on `<type_traits>` from the C++11 standard. 

* The C++11 emplace operations are not yet implemented (a TODO).


## Safe B-Tree maps and sets

If iterator invalidation would otherwise prevent you from using the B-tree, it may make sense to consider `safe_btree_map` or `safe_btree_set`. These containers keep a generation count, which is incremented every time there is an insertion or deletion. Iterators for these containers keep a copy of their current position's key and the last-valid generation count. When accessed, the iterator will reposition itself using its last-current key.

Safe versions of `btree_multiset` and `btree_multimap` are not provided.

In one common scenario, the only reason to keep an iterator across mutations to the container is to erase elements while performing a sequential scan. For this limited use-case, the `erase()` method returns an iterator at the next position in the tree.


## Intra-node search

When searching a B-tree container, within each node in the tree there are several approaches taken based on the kind of key and the type of compare function provided.

For integer and floating point keys, we choose **linear search** through the array of keys. Typically, this is faster than binary search due to CPU branch-prediction. For other types of key, we use **binary search** within each node, as you might expect.

Ordinarily, tree searches are performed using **less than**, a boolean function. Some data types (e.g., std::string) provide a natural 3-way compare function, which returns more information and can therefore reduce the number of comparisons needed. C++ B-tree containers support the use of 3-way compare functions by providing a `Compare` class that subclasses `btree_key_compare_to_tag`, for example:

```C++
struct MyStringComparer : public btree_key_compare_to_tag 
{ 
   int operator()(const string &a, const string &b) const 
   { 
      return a.compare( b ); 
   } 
};
```

The user-provided compare function should:

* return less than `0` if `a` is less than `b`,

* return `0` if `a` is equal to `b`, 

* and return greater than `0` if `a` is greater than `b`. 

C++ B-tree automatically configures the use of 3-way compare for std::string keys.


## Biased insertion and deletion

The insertion and deletion routines have special support to avoid unnecessary rebalancing of perfectly full trees.  

* **Biased insertion**: special-case code ensures that when keys are inserted in ascending or descending order, the resulting tree will be completely full. 

* **Biased deletion**: special-case code avoids rebalancing when removing the first or last element.


[More information...](https://code.google.com/archive/p/cpp-btree/wikis/UsageInstructions.wiki)

