# **using ipfs to link & manage clj code**

Package management has proven one of the harder problems for language design.  It requires central trusted repositories, namespace registration and authentication, system interop, caching, and dependency tree comprehension.  

IPFS solves these problems, almost making package management a non concept.  Abstracted, it provides `data->link` and `link->data`.  While it's trivial to wrap this for runtime linking, we imagine a future clojure that takes advantage of this as a replacement for lein package declaration, reader linking, and ns requires.

# Questions

## keep the ns macro?

### how would relative/local requires work?

* In an active codebase user expects to rapidly iterate code in a `ns` without having to pin and update requires wherever used. 

## how could this be backwards compatible with existing code/libs?

## could top level forms be broken up into individual linked files?

* do dags have arbitrary object order?

## how does the standard lib/compiler/reader fit in?
