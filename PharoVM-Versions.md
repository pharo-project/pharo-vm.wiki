This repository hosts different versions of the VM.
Each of them applies to different versions of Pharo. 
Each version is handled in a different branch.

## Versions

- pharo: This branch hosts the stable version used by Pharo 7 and Pharo 8.

- dev7: In this branch, we make any change that should be backported to the VM used in Pharo 7 and Pharo 8.

- Cog: This branch is in sync (or tries to be) with the corresponding branch of the Opensmalltalk-vm repository. As this is the main branch in their repository, we use it to fetch and contribute changes.

- headless: This version is an experimental version that removes all event and window handling from the VM and passes it to the image. The image is responsible to open or not a window and to handle the events. 

- feature/cogmt: This version is experimental, it implements the multi-threaded interpreter using a global lock. As only one of the interpreters is running at the time. [Details about the design](https://hal.archives-ouvertes.fr/hal-02379275/document)

