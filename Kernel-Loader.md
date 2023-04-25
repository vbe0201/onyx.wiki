The Kernel Loader is a small program that accompanies the Kernel.

Loader is intended to be executed on a single thread with interrupts disabled,
this environment is set up by the Kernel prior to executing it.

The Loader then needs to set up [Address Space Layout Randomization](https://en.wikipedia.org/wiki/Address_space_layout_randomization)
using a cryptographically secure source of randomness for the Kernel before
returning back to the relocated kernel routine which invoked the loader.

ASLR for the kernel is a fundamental guarantee we offer, and as such Onyx
has no interest in running on platforms which fail to satisfy these conditions.