#Matrix Documentation

##Building Matrix 

1. Clone this repo or download the zipfile
    1. Unzip the downloaded file if any
2. Open console and change directory to where you've got a copy of _Matrix_
3. Change directory to `Matrix-master`: `cd Matrix-master`
4. ~~Generate object files and create a library~~
5. Run tests (optional)
    ```sh
    cd ../Matrix_test
    $CXX -std=c++0x -L ../Matrix -I ../Matrix main.cpp Tests.cpp -o Test -lMatrix
    ```

6. Use _Matrix_ in your project

    All you need are headers called `Matrix.hp`, `Matrix.hxx` and `operators.hxx`.

    Source file

    ```cpp
    // main.cpp
    
    #include <iostream>

    #include "Matrix.hpp" // you still need Matrix.hxx and operators.xx

    
    int main() {
        Matrix<> a;
        a.Random();
    
        std::cout << a << '\n';
   
        return 0;
    }
    ```

    Compile it

    ```sh
    # if you're still in Matrix/Matrix_tests
    cd ..
    $CXX -I Matrix main.cpp -o main
    ```
7. If you still have questions about how to compile _Matrix_ or link with the library, please have a look at the `.travis.yml` file.
