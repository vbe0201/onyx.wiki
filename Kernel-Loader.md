The Kernel Loader is a small program that accompanies the Kernel.

Loader is intended to be executed on a single thread with interrupts disabled,
this environment is set up by the Kernel prior to executing it.

The Loader then performs [Address Space Layout Randomization](https://en.wikipedia.org/wiki/Address_space_layout_randomization)
of Kernel segments using a cryptographically secure source of randomness before
returning back to the relocated kernel routine which called the loader.