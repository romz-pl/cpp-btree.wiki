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


