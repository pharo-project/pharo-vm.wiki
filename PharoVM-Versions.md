This repository hosts different versions of the VM.
Each of them applies to different versions of Pharo. 
Each version is handled in a different branch.

## Versions

- pharo: This branch hosts the stable version used by Pharo 7 and Pharo 8.

- dev7: In this branch, we make any change that should be backported to the VM used in Pharo 7 and Pharo 8.

- Cog: This branch is in sync (or tries to be) with the corresponding branch of the Opensmalltalk-vm repository. As this is the main branch in their repository, we use it to fetch and contribute changes.

- headless: under development version. It removes all event and window handling from the VM and lets the image manages it. The image is responsible to open or not a window and to handle the events. It uses SDL20 for now. Check the documentation page if you want to experiment with it. 

- idle: under development version. It adds an interruptible idle loop to the VM. This reduces the active checking time done by the VM to handle sockets and events. When a socket or an event arrives the VM is wakened up.  Also, the socket and file implementation has been unified in all platforms.

- feature/cogmt: Experimental version. It implements the multi-threaded interpreter using a global lock. As only one of the interpreters is running at the time. [Details about the design](https://hal.archives-ouvertes.fr/hal-02379275/document)

## Flavors

Additionally the headless, and idle versions support different flavors for the generation of the VM.

The accepted flavours for the moment are as follows:

- *StackVM*: VM with context to native stack mapping, without JIT
- *CoInterpreter*: VM with JIT
- *CoInterpreterMT*: VM with JIT + Multi-Threaded FFI callouts (non-blocking)
- *CoInterpreterWithQueueFFI*: VM with JIT + Queue Based FFI callouts (non-blocking) and callbacks

All of them have Spur as the memory model. 
