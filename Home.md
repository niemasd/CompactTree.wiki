CompactTree is a header-only C++ library for loading and traversing trees. CompactTree is intended for massive trees that can't feasibly fit into memory using other packages (we otherwise recommend [TreeSwift](https://github.com/niemasd/TreeSwift)), and it is intended to be a highly-compact read-only representation of a tree. CompactTree currently only supports trees in the [Newick format](https://en.wikipedia.org/wiki/Newick_format), and it does not support complex annotations (just node labels and edge lengths).

## Usage

Just download [`compact_tree.h`](https://github.com/niemasd/ViralMSA/releases/latest/download/compact_tree.h) into your C++ code base, add `#include "compact_tree.h"` to your code, and use the `compact_tree` class! Here's an example program that loads a Newick file passed as the first command-line argument:

```c++
#include "compact_tree.h"
int main(int argc, char** argv) {
    compact_tree tree(argv[1]);
    return 0;
}
```

This program can be compiled as follows (where `program.cpp` is the name of the C++ source code file, and `program` is the name of the compiled executable):

```bash
g++ -o program program.cpp
```

* Add the `-DCT_NODE_64` compilation flag to represent nodes using 64-bit unsigned integers ([`std::uint64_t`](https://cplusplus.com/reference/cstdint/)) instead of the default of 32-bit unsigned integers ([`std::uint32_t`](https://cplusplus.com/reference/cstdint/))
* Add the `-DCT_LENGTH_DOUBLE` compilation flag to represent edge lengths using `double` instead of the default of `float`

For more examples, take a look at the [Cookbook](./Cookbook). Full documentation can be found at: https://niema.net/CompactTree