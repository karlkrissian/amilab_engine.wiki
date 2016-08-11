
In the _src_ directory, the CMakeLists.txt file defines the CMake compilation rules, and the file amilab_engine.cpp contains the main() function.

Here is a list of all the FIND_PACKAGE() commands in all the CMakeLists.txt files:
  * FIND_PACKAGE(Subversion)
  * FIND_PACKAGE( GCCXML REQUIRED)
  * FIND_PACKAGE( PythonInterp REQUIRED)
  * FIND_PACKAGE( Boost ${BOOST_RELEASE} REQUIRED COMPONENTS date_time filesystem  system iostreams  regex )
  * FIND_PACKAGE(Curses)
  * FIND_PACKAGE( Pthreads)
  * FIND_PACKAGE(BISON)
  * FIND_PACKAGE(FLEX)
  * FIND_PACKAGE(NewNLMeans)
  * FIND_PACKAGE( OpenMP)

Note that some of them are optional or deprecated.