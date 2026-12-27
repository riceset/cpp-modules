<h1 align="center">C++ Modules</h1>

<p align="center"><b><i>C++98 exercises from the 42 curriculum, from classes to algorithms.</i></b></p>

<p align="center"><img src="docs/assets/demo.png" alt="Actual output from the compiled C++98 megaphone exercise." width="760"></p>

*Actual output from the compiled C++98 megaphone exercise. Terminal transcript rendered as PNG.*


## Structure

The repository contains the ten modules of the C++ track. Each exercise has its own source files and Makefile.

| Module | Focus |
| --- | --- |
| [00](module_00/) | Classes, instances and basic C++ syntax |
| [01](module_01/) | Memory allocation, references and pointers |
| [02](module_02/) | Operator overloading and canonical classes |
| [03](module_03/) | Inheritance |
| [04](module_04/) | Polymorphism and abstract classes |
| [05](module_05/) | Exceptions |
| [06](module_06/) | C++ casts |
| [07](module_07/) | Templates |
| [08](module_08/) | Templated containers and algorithms |
| [09](module_09/) | STL-based exercises and sorting |

## Build an exercise

```sh
git clone https://github.com/riceset/cpp-modules.git
cd cpp-modules
cd module_00/ex00
make
./megaphone "hello from C++"
```

Actual output from the compiled exercise:

```text
HELLO FROM C++
```

The exercise converts each character with `std::toupper`, casting to `unsigned char` before conversion:

```cpp
for (int j = 0; argv[i][j] != '\0'; ++j) {
    argv[i][j] = std::toupper(static_cast<unsigned char>(argv[i][j]));
}
```

Source: [module_00/ex00/megaphone.cpp](module_00/ex00/megaphone.cpp).

The exercise Makefiles use C++98 and strict compiler warnings. Build each exercise independently; there is no single root executable. See the [Makefile example](module_00/ex00/Makefile).

Coursework intended as a personal learning record; please follow your school's academic integrity rules.
