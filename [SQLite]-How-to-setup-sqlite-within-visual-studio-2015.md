This site is describing step by step, how the VS2015 project can be set up to use sqlite within a c++ console application:

1. Create a SQLite folder, e.g. "C:\sqlite" [64-Bit: "C:\sqlite64"]
2. Download "sqlite-dll.zip" [32-Bit or 64-Bit] and "sqlite-amalgamation.zip" from the [SQLite Download Page](http://www.sqlite.org/download.html) into the created folder.
3. Unzip both packages to the created SQLite folder
4. Open the "Developer Command Prompt for VS2015"
5. Navigate (cd C:\sqlite [64-Bit: "cd C:\sqlite64"]) into the folder, you have unzipped "sqlite-dll.zip". This folder should contain this two files (check with dir): "sqlite3.def", "sqlite3.dll".
6. Create a .lib file based on the .def file (lib /DEF:"sqlite3.def" /MACHINE:"x86" /OUT:"sqlite3.lib" [64-Bit: lib /DEF:"sqlite3.def" /MACHINE:"x64" /OUT:"sqlite3.lib"]). This will create this two files (check with "dir"): "sqlite3.lib", "sqlite3.exp". If successful, the "Developer Command Prompt for VS2015" can be closed.
7. Open VS 2015
8. Right click on the Project -> Project Properties [64-Bit: Change configuration to 64-Bit] -> Linker -> Additional Libraries Directories and add the path to the directory which includes the sqlite3.lib file you have created (e.g. "C:\sqlite").
9. Project Properties -> C/C++ -> Additional Include Directories and add the path to the directory which includes the sqlite3.h file from the amalgamation package (e.g. "C:\sqlite\sqlite-amalgamation-3160100").
11. Copy the sqlite3.dll file into the project source directory
10. Rebuild the project should now run without errors.

[64-Bit: To build for both machines within one project it is necessary to copy the machine specific sqlite3.dll file into the project source directory before build]