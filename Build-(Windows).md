These instructions describe how to build greenthumb using Microsoft Visual Studio 2015.

You'll need to build the Betfair client [greentop](https://github.com/captain-igloo/greentop); follow the instructions [here](https://github.com/captain-igloo/greentop/wiki/Build-(Windows)).  In C:\projects you should now have three directories:
* curl-7.59.0
* greentop
* jsoncpp-1.8.4

Greenthumb needs sqlite, download the [latest version](https://www.sqlite.org/2018/sqlite-amalgamation-3230100.zip) and unpack to C:\projects\sqlite-amalgamation-3230100.  Pre-compiled binaries are available for windows, download the [latest version](https://www.sqlite.org/2018/sqlite-dll-win32-x86-3230100.zip) and unpack to the same directory.  So in C:\projects\sqlite-amalgamation-3230100 you should have sqlite3.dll, sqlite3.def and sqlite3.h.  Open Developer Command Prompt for VS2015 (this should be in your start menu) and make the corresponding sqlite3.lib:
```
cd C:\projects\sqlite-amalgamation-3230100
lib /def:sqlite3.def /OUT:sqlite3.lib
```

Next let's build [soci](http://soci.sourceforge.net/), the database abstraction layer.
