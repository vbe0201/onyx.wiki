The Onyx kernel ships in a platform-agnostic binary image format, which is documented here.

# Rationale

The kernel image bundles the Kernel, the Kernel Loader, and a set of Kernel Initial Processes
into a single, self-contained binary which can be executed directly after loading it into memory.

Changes to any of those components therefore require a recompilation of Onyx; hot-swapping
any components in an image is not supported.

This design has a lot of implications on the system and its capabilities, e.g. no requirements
for a stable cross-process ABI for the KIPs.

# Encoding

Every integral type is encoded in the target platform's native endianness.

## Kernel

The following ordered table represents the structure of the image, starting from relative
byte offset 0.

| Type        | Description                                           |
|-------------|-------------------------------------------------------|
| byte[]      | Kernel code entrypoint (start executing here)         |
| char[4]     | "ONYX" ASCII magic (for identification)               |
| usize       | The base address of the Kernel Initial Processes list |
| usize       | The base address of the Kernel Loader program         |
| u32         | Serialized Onyx version constant                      |
| KernelMap   | The Kernel memory map used in this image              |

## Kernel Map

The following ordered table details the layout of the `KernelMap` structure:

| Type | Description                                |
|------|--------------------------------------------|
| u32  | Relative start offset of Kernel .text      |
| u32  | Relative end offset of Kernel .text        |
| u32  | Relative start offset of Kernel .rodata    |
| u32  | Relative end offset of Kernel .rodata      |
| u32  | Relative start offset of Kernel .data      |
| u32  | Relative end offset of Kernel .data        |
| u32  | Relative start offset of Kernel .bss       |
| u32  | Relative end offset of Kernel .bss         |
| u32  | Relative end offset of the Kernel blob     |
| u32  | Relative start offset of Kernel .dynamic   |

## Kernel Initial Processes

| Type       | Description                                                           |
|------------|-----------------------------------------------------------------------|
| char[4]    | "KIP1" ASCII magic                                                    |
| u32        | Total number of KIPs in the segment                                   |
| (u32, u32) | `count` repetitions of offset + size in bytes for each process binary |
