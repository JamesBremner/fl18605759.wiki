These instructions build boost v1.63 using the compiler packaged with codeblocks v17.  ( The latest boost version does not support the codeblocks v17 compiler )

1 Download and unzip boost_1_63_0.7z to boost_folder\v1_63\  ( Here and below select an appropriate path for boost_folder on your system )

2 Open cmd window

3 Type `PATH=C:\Program Files (x86)\CodeBlocks17\MinGW\bin`

4 Type `cd boost_folder\v1_63\tools\build`

5 Type `bootstrap gcc`

6 Type `.\b2.exe install toolset=gcc --prefix=boost_folder\v1_63\b2_for_mingw`

7 Type `cd boost_folder\v1_63`

8 Type `PATH=%PATH%;boost_folder\v1_63\b2_for_mingw`

9 Type `b2 -j4 --toolset=gcc stage  ( Assumes you have a CPU with 4 threads )`

10 Set codeblocks global variables as:

<pre>
boost         boost_folder\v1_63
boost.include boost_folder\v1_63
boost.lib     boost_folder\v1_63\stage\lib
</pre>