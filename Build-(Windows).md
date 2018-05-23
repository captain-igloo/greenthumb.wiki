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

Next let's build [soci](http://soci.sourceforge.net/), the database abstraction layer.  Download the [latest version](https://sourceforge.net/projects/soci/files/latest/download?source=files) and unpack to C:\projects\soci-3.2.3.  We'll need to tweak the source code since it's not compatible with Visual Studio 2015 and later.  Open core\soci-platform.h and remove `#define snprintf _snprintf` at line 27.  Open Developer Command Prompt and build:
```
cd C:\projects\soci-3.2.3
mkdir build
cd build
cmake -G "Visual Studio 14" -DWITH_BOOST=OFF -DWITH_DB2=OFF -DWITH_FIREBIRD=OFF -DWITH_MYSQL=OFF -DWITH_ODBC=OFF -DWITH_ORACLE=OFF -DWITH_POSTGRESQL=OFF -DWITH_SQLITE3=ON -DSQLITE3_INCLUDE_DIR=C:\projects\sqlite-amalgamation-3230100 -DSQLITE3_LIBRARY=C:\projects\sqlite-amalgamation-3230100\sqlite3.lib  ..
msbuild SOCI.sln /p:Configuration=Release /p:Platform=Win32
```
In build\lib\Release you should now have libsoci_core_3_2.lib and libsoci_sqlite3_3_2.lib.

The last dependency is wxWidgets, download the [latest version](https://github.com/wxWidgets/wxWidgets/releases/download/v3.0.4/wxWidgets-3.0.4.zip) and unpack to C:\projects\wxWidgets-3.0.4. Open build\msw\wx_vc12.sln in Visual Studio, select "Release" and "Win32" configuration.  Select Build -> Build Solution to build.

Finally we need to build greenthumb itself.  Clone the repository:
```
cd C:\projects
git clone https://github.com/captain-igloo/greenthumb.git
```
Open C:\projects\greenthumb\greenthumb.sln in Visual Studio and select "Release" and "Win32" configuration.  Select Build -> Build Solution to build.
