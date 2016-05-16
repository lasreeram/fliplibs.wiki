Welcome to the fliplibs wiki!
This is an attempt to create a set of C++ libraries for doing common things on *nix based platforms. The code is POSIX compliant but have not checked on platforms other than Linux.

The different libraries are 

debug_lib - An error handling library. Support for multi-threaded applications is available
sockets_lib - A socket library for TCP and UDP sockets with classes for select/poll, SSL sockets 
ipc_lib - An IPC mechanism using system V shared memory  
threads_lib - A library for POSIX threads 