# Welcome to the TransportLayerInterface wiki!

## Introduction to the TransportLayerInterface module

  The TransportLayerInterface acts as an underlying transport mechanism to be implemented with the generic
general purpose TLS api. It is designed to run as a separate thread and to abstract the underlying transport 
mechanism. It utilizes a poling mechanism to pole concurrent threads to see if they are ready to receive or 
send data. Currently TransportLayerInterface utilizes Windows implementation of BerklySockets, WinSock2. 

### DllExport void TransportLyerInterface
The TransportLayerInterface method acts as the entry point for this module. It takes a single argument ```_In_ TlsConnection::PAuxillaryConnectionStateData pAuxConSt```, which in turn contains several structures of use to the TransportLayerInterface function. These are the ```TlsServerInfo ServInf``` structure, ```InterThreadCommunication StVars```, ```TransportLayerInfo TrnsPrtLyrInf```, and ```InterThreadPole IntrThrdPle```. 

ServInf is used to store information about the server, for example IP address or Port number. As with many objects in this inter-thread structure, ServInf members must be accessed with a ```CriticalSection``` to ensure synchronization between asynchronous threads. 

StVars is intended to be used for specific inter-thread communication not relating to other areas. For example the thread carrying the Tls handshake protocol may need to communicate with the Tls application data thread at the end of the Tls handshake. TransportLayerInterface does not currently use this structure and in the future the TransportLayerInterface argument structure may be modified to make a more modular interface. Utilizing a structure which does not contain this member. 

TrnsPrtLyrInf is not yet fully implemented. It's purpose is intended to turn TransportLayerInterface into a module which loads another module which actually implements the transport protocol. In such a case it would read the dll name selected for use from possibly a config file or get it through some other medium, then use it for run time dynamic linking of the module. 

IntrThrdPle is the primary structure used by TransportLayerInterface. It currently contains hard coded threads which pole on if to receive/send data over the transport layer. Any of the threads can hold the TransportLayerInterface by waiting on the pole. In the near future this will change from hard coded 4 threads to an array of threads so that perhaps this module may find use in other application.

###TransportLayerInterface work flow

TransportLayerInterface begins by creating and initializing an ```WinSockApi``` structure which contains Windows sockets implementation specifics (loading dll's etc.). It starts the socket and runs other mechanisms specific to Windows sockets.  Finally it enters a loop and continuously checks the socket, creates connections if needed, holds if server info is changing and if the other threads have poled to receive data or send data it will do so. 