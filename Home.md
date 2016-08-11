Welcome to the amilab_engine wiki!

Starting with amilab enginge doc ...

AMILab engine is a scripting language with automatic wrapping feature, so it is somewhat complex.
It currently depends on the following tools:
 * [CMake](http://www.cmake.org): used to compile and install amilab engine
 * the scripting language is built upon [Flex](http://flex.sourceforge.net/) and [Bison](http://www.gnu.org/software/bison/)
 * the program is implemented in C++
 * the automatic wrapping uses [CastXML](https://github.com/CastXML/CastXML)  and [Python](http://python.org)

Let's explain the code based on its folder tree:

  - the [src](src) directory contains all the C++ source code