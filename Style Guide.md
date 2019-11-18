# Code Style Guide

## C++ Style Guide
### Table of Contents
*Follow the following guide, and for extra information not found in this readme, refer to the*[Google Style Guide](https://google.github.io/styleguide/cppguide.html)

#### #include Hierarchy
- Standard libraries always on top
- Local includes below

- Space each set of includes by an empty line
- Order by longest include on top
- example
```C++
#include <iostream>
#include <string>

#include "ChannelMonitor.hpp"
#include "Chanel.hpp"
```

#### Tab/Spacing
2 character-long spacing (Indent 2 spaces at a time). No tabbing, make sure your IDE or text-editor or ... is set to emit spaces when you tab.
*example*
```C++
int main(){
  int i;
  for(;;){
    i++
  }
}
```

#### Naming Conventions
- Class Names
  - UpperCamelCase
```C++
class ThisIsAnExample
```
- File Names
  - Files for Class definitions
    - UpperCamelCase for class name
```console
ThisIsAnExample.hpp
ThisIsAnExample.cpp
```
  - Else
    - lowercase underscore spaced
```Console
this_is_another_example.hpp
this_is_another_example.cpp
```
- Functions
  - Lowercase underscore spaced
```C++
void this_is_an_example(){}
```
- Global Variables
  - All caps underscore spaced
```C++
#define THIS_IS_AN_EXAMPLE
```
- Variables
  - lowercase underscore seperated
```C++
int this_is_an_example
```

#### General Notes
- Do not `use` namspaces, explicitly declare them inline
  - DON'T `using namespace std;`
  - DO `std::cout << "Hello" << std::endl;`

## Python Style Guide

### Table of Contents
*Follow the following guide, and for extra information not found in this readme, refer to the*[Google Style Guide](http://google.github.io/styleguide/pyguide.html)

#### import Hierarchy
- Standard libraries always on top
- `from` includes above `imports`
- Local includes below

- Space each set of includes by an empty line
- Order by longest include on top
- example
```Python
from pathlib import Path
from example import A

import opencv
import pyqt

import local.local.local
import other.local
```

#### Tab/Spacing
4 character space tabbing, as required by Python (duh)
*example*
```Python
def main():
    i = 0
    for i in [1, 2, 3]:
        print(i)
```

#### Naming Conventions
- Class Names
  - UpperCamelCase
```Python
class ThisIsAnExample:
```
- File Names
  - Files for Class definitions
    - UpperCamelCase for class name
```console
ThisIsAnExample.py
```
  - Else
    - lowercase underscore spaced
```Console
this_is_another_example.py
```
- Functions
  - Lowercase underscore spaced
```Python
def this_is_an_example:
```
- Global Variables
  - All caps underscore spaced
```Python
THIS_IS_AN_EXAMPLE = 2
```
- Variables
  - lowercase underscore seperated
```C++
this_is_an_example = 1
```
