#Matrix Documentation

##Building Matrix 

1. Clone this repo or download the zipfile
    1. Unzip the downloaded file if any
2. Open console and change directory to where you've got a copy of _Matrix_
3. Change directory to `Matrix-master`: `cd Matrix-master`
4. Generate object files and create a library

    `$CXX` is your C++ compiler. You can do `export CXX=clang` or `export CXX=g++` and then copy and paste these commands.
    ###Linux
    ```sh
    libtool --tag=CXX --mode=compile $CXX -std=c++0x -g -O -c Matrix.cpp
    libtool --tag=CXX --mode=compile $CXX -std=c++0x -g -O -c operators.cpp
    libtool --tag=CXX --mode=link $CXX -std=c++0x -g -O -o libMatrix.a Matrix.lo operators.lo
    ```
    
    ###Mac OS X
    ```sh
    $CXX -c Matrix.cpp -o Matrix.o
    $CXX -c operators.cpp -o operators.o
    libtool -static operators.o Matrix.o -o libMatrix.a
    ```
5. Run tests (optional)
    ```sh
    cd ../Matrix_test
    $CXX -std=c++0x -L ../Matrix -I ../Matrix main.cpp Tests.cpp -o Test -lMatrix
    ```

6. Use _Matrix_ in your project

    All you need is `libMatrix.a` file and a header called `Matrix.hpp`.
    ```sh
    # if you're still in Matrix/Matrix_tests
    cd ..
    $CXX -I Matrix your_files -lMatrix
    ```
7. If you still have questions about how to compile _Matrix_ or link with the library, please have a look at the `.travis.yml` file.

