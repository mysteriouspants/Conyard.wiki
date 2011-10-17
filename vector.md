# Vector

## What?

This is a really cut-down vector implementation in pure C. The objective is a generated vector that is native to a specific type - no crazy `void*` typecasting all over the place.

## Why?

You'll want to use this if you have found yourself in a bottleneck on another data structure, though the most notable culprit would be `NSArray` or `std::vector`. Because this is all pure C, it avoids Objective-C message dispatch and the layers of indirection in both C++ and Objective-C ivar lookups. Plus obfuscating your code with all kinds of über-performant bare C code looks awesome and totally ensures your job security.

## How

Usage: `conyard-vector generate name type file local_headers global_headers`

* `name` is the name of the vector in code.
* `type` is the data type that the vector will contain.
* `file` is the output location of the files to be generated.
* `local_headers` is a comma-separated list of files that will be included using double-quotes, or `nil` for no included headers.
* `global_headers` is a comma-separated list of files that will be included using angle-brackets, or `nil` for no included headers.

So if I ran this:

    conyard-vector generate int_vector int ~/Code/test/int-vector nil nil

What I would get are two files, `~/Code/test/int-vector.gen.h` and `~/Code/test/int-vector.gen.c`. I would use the vector like so:

    #include "int-vector.h"
    // ...
    struct int_vector* v = int_vector_create(10);
    for(int i=0; i<10; ++i)
        int_vector_push_back(v, i);
    // ...
    int_vector_free(v);
    
## Other Notes

This vector is built to be lean and mean. It performs no input sanity checking, and it really doesn't give a crap about what you do to it. Garbage in, garbage out (or possibly a segfault). It also supports `free_with_block` and `remove_range_with_block`, the purpose of which is the ability to `release` Objective-C objects that may be managed by the vector.

I have plans to build add-on generators which will provide fun stuff like searching and sorting.