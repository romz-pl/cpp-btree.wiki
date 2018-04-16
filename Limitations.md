## Limitations

As described below, there are a few limitations of the C++ B-tree. 

* Insertions into and deletions from B-tree containers **invalidate** existing iterators. See the discussion of "safe maps" and "safe sets", below. 

* Iterator increment and decrement operations are slightly slower than their standard counterparts. 

* Due to a certain optimization (see the discussion of 3-way compare functions, below), this library depends on `<type_traits>` from the C++11 standard. 

* The C++11 emplace operations are not yet implemented (a TODO).
