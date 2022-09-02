Misc info dump

#### Generating MAME projects for VS

See [here](https://wiki.mamedev.org/index.php/Building_MAME_using_Microsoft_Visual_Studio_compilers) for basic info.

Use the msys command shell: `\Users\Public\msys64\buildtools.bat`, CD to mame folder.

Command line to generate 3 systems, for example:  
`make vs2019 PYTHON_EXECUTABLE=c:/users/public/msys64/mingw64/bin/python.exe SOURCES=src/mame/sord/m5.cpp,src/mame/coleco/coleco.cpp,src/mame/tatung/einstein.cpp`

