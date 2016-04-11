# How to test #

Currently it's broken:
```
$ git branch -v
* master 44672a3 Improve parser

$ make
luarocks make
gcc -O2 -fPIC -I/usr/include/lua5.1 -c call.c -o call.o -Idynasm
gcc -O2 -fPIC -I/usr/include/lua5.1 -c ctype.c -o ctype.o -Idynasm
gcc -O2 -fPIC -I/usr/include/lua5.1 -c ffi.c -o ffi.o -Idynasm
gcc -O2 -fPIC -I/usr/include/lua5.1 -c parser.c -o parser.o -Idynasm
gcc -shared -o ffi.so -L/usr/local/lib call.o ctype.o ffi.o parser.o
gcc -O2 -fPIC -I/usr/include/lua5.1 -c test.c -o test.o
gcc -shared -o ffi/libtest.so -L/usr/local/lib test.o
Updating manifest for /usr/local/lib/luarocks/rocks
luaffi scm-1 is now built and installed in /usr/local (license: BSD)

$ ./test_includes.sh
cc   test.o   -o test
/usr/lib/gcc/x86_64-linux-gnu/4.9/../../../x86_64-linux-gnu/crt1.o: In function `_start':
/build/buildd/glibc-2.21/csu/../sysdeps/x86_64/start.S:114: undefined reference to `main'
collect2: error: ld returned 1 exit status
<builtin>: recipe for target 'test' failed
make: *** [test] Error 1

$ luajit test.lua
Running test
luajit: test.lua:237: invalid value near ':' at line 95
stack traceback:
        [C]: in function 'cdef'
        test.lua:237: in main chunk
        [C]: at 0x00404760
```

**TODO:** please update this with the correct instructions. *(Sorry for posting this here, but I imagine this would trigger a proper update on this page.)*