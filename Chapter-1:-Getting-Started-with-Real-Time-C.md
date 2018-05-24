# 1.3 Class Types
Constructor consists of input arguments : constructor initialization list
```C++
led(const port_type p,
    const bval_type b) : port(p),
                         bval(b)
{
  ...
}
```
* Constant members _must_ be initialized in the constructor initialization list. Non-constant member variables should be.
* Order of variables should be identical to their order of appearance in the class definition because the compiler initializes them in that order.
* A constructor initialization list **must** be used for the following:
1. Initialization of non-static const data members
2. Initialization of reference members
3. Initialization of member objects which don't have a default constructor
4. Initialization of bass class members
5. When the constructor's name is the same as a data member
6. For performance reasons  
[[ https://www.geeksforgeeks.org/when-do-we-use-initializer-list-in-c/ ]]

Scope resolution operator (::) is new to C++. In this case it would be used if the class definition is placed in a separate file (such as the cpp file).
```C++
// led.h
class led
{
public:
  led(const port_type p,
      const bval_type b);

  void toggle() const;
  ...

// led.cpp
#include "led.h"

led::led(const port_type p,
         const bval_type b) : port(p),
                              bval(b)
{
...
}
```
* Including implementation details directly in the class definition can improve optimization via inlining. _inline_ does not need to be explicitly recommended to the compiler because a function implemented directly in the class declaration is per default inline. Short, non-virtual subroutines that require the utmost performance may be implemented in the class definition. Longer and polymorphic functions should generally be localized int eh source file.

# 1.4 Members
Member functions that have _const_ following the function name do not alter any member variables unless such variables are explicitly defined as _mutable_.
```C++
void function_name() const
{
}
```
Three levels of control are provided: Public, Protected, and Private. Generally they should be coded from top to bottom in that order. 
* Public members are the user interface
* Private can only be accessed by the class itself and its _friends_
* Protected members are useful for code re-use via inheritance.

# 1.5 Objects and Instances
C++11 introduced the _uniform initialization syntax_ which can initialization just about anything
```C++
const led led_b5
{
  port_value,
  bit_value
}
```
* Constructor initialization for static variables is resolved in the _startup code_ which occurs before the execution of main.

# 1.6 Includes
* Angled brackets #include <> are used for files that are in the compiler's default include paths.
* Quotation marks are used to delimit the names of user-defined include files.

# 1.7 Namespaces
* Prevent name-mangling
* Namespace members are accessed with the aforementioned scope resolution operator ::
* Unnamed namespaces, or _anonymous_ namespaces, are used to limit the scope of anything within to file-level. Similar to static variables/functions in C but is considered the superior method for C++.
* using namespace blah; can be used to avoid explicitly typing the namespace repeatedly for each member, but is considered bad practice.

# 1.10 Low-Level Register Access
_reinterpret\_cast_ is a casting operator used for casting integral types to pointers and back.
```C++
// C++ register access.
*reinterpret_cast<volatile bval_type*>(port) ^= bval;

// C equivalent
*((volatile bval_type*) port) ^= bval;
```
# 1.11 Compile-time constant
_constexpr_ is used for a generalized constant expression and is considered superior to #define macros as it contains explicit data type information. _constexpr_ denoted variables are guaranteed to be compile-time constant and help to optimize code.