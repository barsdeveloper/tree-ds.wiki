**TreeDS** library is a C++ header only library that provides a [tree](https://en.wikipedia.org/wiki/Tree_%28data_structure%29) data structure. This is the most generic possible type of tree where every node can have an arbitrary number of children (a limit to the number of children can't be set).
To start using the the library you just have to:

    #include <TreeDS/tree.h>

## Create container
You can create a tree type container like any other STL one:
    tree<Type> myTree;