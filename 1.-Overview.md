Onyx is a modern operating system designed with security and portability in mind.

Onyx consists of a microkernel as well as a small set of baked in initial processes
necessary to boot the system, talk to hardware, and enable executing processes in it.

The kernel is strictly designed to be minimal; what doesn't have to be in the kernel
is not going to be in the kernel. This naturally leads to a very tiny kernel with
only a few responsibilities:

- Virtual memory management and protection.

- A flexible and highly performant IPC model for communication between processes.

- Threads and Process primitives, accompanied by necessary synchronization primitives.

- Debugging capabilities for QEMU and real hardware.