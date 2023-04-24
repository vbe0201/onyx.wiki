Onyx is an object-based kernel.

When userspace interacts with the kernel, it almost exclusively does so through handles to
kernel objects that are scoped to specific system resources.

## Object lifetimes

Onyx implements [reference-couting](https://en.wikipedia.org/wiki/Reference_counting) where
an object is destroyed and its resources released only when it is not in use anymore (i.e.
the refcount drops to `0`).

This is an automatic process; it ensures objects live as long as they are needed and prevents
resource leaks of any form by design.

## Handles

TODO

## Capabilities

TODO
