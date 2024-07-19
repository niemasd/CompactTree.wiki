This page contains many examples of CompactTree usage. Rather than showing complete programs (which would require the boilerplate code of the `#include` statement, function header(s), and function return value(s), these examples will be short self-contained code snippets that can be incorporated into larger functions. In all of the examples below, `tree` is a `compact_tree` object.

## Loading a Tree

A tree can be loaded from a Newick file as follows, where `newick_filename` is a variable containing the filename of the tree:

```c++
compact_tree tree(newick_filename);
```

The `compact_tree` constructor TODO