### RX Platform Console Interface


The RX Console is one of the platform interfaces you can easily use to access every part of the RX Platform itself. 


To skip the introduction you can see commands directly
 - 
 - [`ld`,`dir`](dir-rs)
 - [`cd`](cd)
 - [`info`,`code`](info-code)
 - [`pname`](pname)
 - [`host`](host)
 - [`term`](term)

Console is built at lowest engine level so with-it system can be easily configured, tested and administered. There are several ways to access the RX Console. Easiest way to access it is by running an Interactive Console Host.  On Windows Systems just double-click icon _**rx_interactive.exe**_ or start it from console, and on Linux Systems just start _**rx_interactive**_ program. It enables an engine to be tested in an easy way. You can execute program in any terminal emulator and you have interactive server up and running.

```terminal
        ____________________
       / ____     _  __    /\
      / / __ \   | |/ /   / /\
     / / /_/ /   |   /   / /\
    / / _, _/   /   |   / /\
   / /_/ |_|   /_/|_|  / /\
  /___________________/ /\
  \___________________\/\
   \ \ \ \ \ \ \ \ \ \ \

>>>> Running Interactive Console...
=============================================

interactive@RX0001:/_sys/plugins/host>
```
Another way to access the console is terminal access. It is based on telnet protocol so enables the device to open the physically secure connection on hardware COM port. You can also designate some separate Ethernet Card for administration and access it with telnet support. This requires full duplex support on terminal line. Terminal server forces clients to use remote echo for each character so it produces a lot of small network packages and is there-fore not to be used over large network segment. The previous approach enables safer access to server regarding communication errors and other physical factors.

Actually, TCP/IP telnet access to RX Platform is supported only as a replacement for COM port for easier access with Ethernet port, and for testing purposes on local machine or in secure and isolated network surrounding (default port when started as interactive console is 12345, so it’s _**telnet 127.0.0.1 12345**_ and you’ll connect to it):
```terminal
        ____________________
       / ____     _  __    /\
      / / __ \   | |/ /   / /\
     / / /_/ /   |   /   / /\
    / / _, _/   /   |   / /\
   / /_/ |_|   /_/|_|  / /\
  /___________________/ /\
  \___________________\/\
   \ \ \ \ \ \ \ \ \ \ \

>>>> Running Telnet Console...
=============================================

console@127.0.0.1:/world>█
```

The starting point of any console that is new is basic **_help_** command. You can try it and get list of all commands with basic explanation (actually not yet quite sure in **Atom Ver 0.5.13** witch is current version).


### Commands...


There are several groups of commands and most important stuff are exploring commands **ls**, **dir**, **cd**. Using these commands, one can easily explore directories, objects, classes and namespaces. 



Current position inside the Platform can be easily seen in the command prompt line. Command prompt contains three import information: current security context user name, position in a directories/namespaces structure and position inside an object structure (seen as a yellow part of path). 

* ### dir, ls

These commands list content of the current console position. They have the same functionality as in all major operating systems. The command line switches are different:
* **-q** includes quality information
* **-t** includes timestamps
* **-a** includes attributes
* **-c** includes created time
* **-f** includes all above fields and list everything

Also, behavior of ls and dir command is different if executed without the switches. dir command list items as a table that contains name and type column. ls command displays items as a list of names. 

* ### cd 

This command changes current position of a console interface inside the Platform. Root position of the platform is root `/` directory. Position can be changed either as a absolute path `>cd /_sys/bin` or as a relative path from current position `>cd ../objects`.


### Informational commands

Commands from this group enable user to get information about Platform, running environment and items inside the Platform.

* ### pname

This command dumps information about Platform and Hardware Environment

* ### term

This command dumps information about terminal stack of the current console

* ### host 

This command dumps information about hosts stack of the Platform

* ### info,code

These commands dumps general information and code information about specific item in the Platform. Item can be specified using either absolute or using relative path from the current console position `>info /_sys/objects/io_pool` `>code /_sys/objects/io_pool`.




