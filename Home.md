Misc info dump

#### Generating MAME projects for VS

See [here](https://wiki.mamedev.org/index.php/Building_MAME_using_Microsoft_Visual_Studio_compilers) for basic info.

Use the msys command shell: `\Users\Public\msys64\buildtools.bat`, CD to mame folder.

Command line to generate 3 systems, for example:  
`make vs2019 PYTHON_EXECUTABLE=c:/users/public/msys64/mingw64/bin/python.exe SOURCES=src/mame/sord/m5.cpp,src/mame/coleco/coleco.cpp,src/mame/tatung/einstein.cpp`

![cheg-title](https://user-images.githubusercontent.com/14291932/195320087-0517003e-0760-46b9-82f4-36ca2fd2adbd.png)
![cheg-ingame](https://user-images.githubusercontent.com/14291932/195320175-26d95750-adfa-460e-a1fd-9bb1122018e9.png)
