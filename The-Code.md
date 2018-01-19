### Build and Understand the Code

The main intention with this section is to help a programmer to build and understand the platform code contained in rx-platform.

So, to start with the main function. This function is actually left out from the repository. It depends on your environment so no projects are uploaded. If you set your working environment correctly you just write the missing main function.

On GNU/Linux machines this is the main function example: 


```cpp
 // this is a gnu/linux platform
 #include "os_itf/linux/rx_linux.h"
 
 // a platform itself
 #include "rx_platform.h"

 // the host
 #include "host/gnu_hosts/rx_gnu_console.h"

 int main(int argc, char* argv[])
 {
	// create the storage
	auto storage = rx_create_reference<gnu::gnu_file_system_storage>();
	// create the host
        gnu::gnu_console_host host(storage);
 	// run console
 	return host.console_main(argc,argv);
 }
```

On Windows machines this is the main function example: 
```cpp
 // this is a windows platform 
 #include "os_itf/windows/rx_win.h"

 // a platform itself
 #include "rx_platform.h"

 // the host
 #include "host/win32_hosts/rx_win32_console.h"

 int main(int argc, char* argv[])
 {
	// create the storage
	auto storage = rx_create_reference<win32::win32_file_system_storage>();
	// create the host
	win32::win32_console_host host(storage);
 	// run console
 	return host.console_main(argc, argv);
 }
```
- [Why another framework? - Home Page of the Project](Home)
- [Smart Pointers in RX Platform](Smart-Pointers)
- [Error Codes](Error-Codes)
- [Threading Model](Threading-Model)