# 3.1: Declare Locals When Used
Unlike C, variables do not have to be declared after the opening brace of the scope. Variables should be declared where they are first used to improve readability and facilitate compiler optimization.

# 3.2 Fixed-Size Integer Types
Fixed-size integer types have  been available in the C header file <stdint.h> since C99 (in the global namespace) and in the C++ header file <stdint> since C++11 (in both the global namespace as well as in namespace std).
```C++
#include <cstdint>

std::uint16_t variable_name = 0;
```

# 3.3: The bool type
C++ includes a built-in Boolean type **bool** that has 2, and only 2, possible values: **true** or **false**. The size of bool is implementation defined but typically 1 Byte.

# 3.4 Organization with Namespaces
Prevents name mangling and helps organization. Unnamed namespaces can be used for file-level localization.
```C++
namespace mcal
{
  void init();

  namespace gpt
  {
    void init();
    ...
  }

  namespace adc
  {
    void init();
    ...
  }
}

void mcal::init()
{
  mcal::gpt::init();
  mcal::adc::init();
}

namespace
{
  // local to this file
  unsigned local_counter;
}
```

# 3.5: Basic Classes
```C++
#include <cstdint>

class point
{
public:
  std::unit8_t x;
  std::uint8_t y;
  
  point(const std::uint8_t x_ = UINT8_C(0),
        const std::uint8_t y_ = UINT8_C(0)) : x(x_),
                                            y(y_)
  {}

  std::uint16_t squared_euclidean_distance() const
  {
    const std::uint16_t x2 = std::uint16_t(x) * x;
    const std::uint16_t y2 = std::uint16_t(y) * y;

    return x2 + y2;
  }
};

point p1;

point p2
{
  UINT8_C(31),
  UINT8_C(47)
};

std::uint16_t d1 = p1.squared_euclidean_distance();
std::uint16_t d2 = p2.squared_euclidean_distance();
```

# 3.6: Basic Templates
Templates help with scalability and reduce code upkeep and redundant sources of error. 
```C++
template<typename T>
T add(const T& a, const T& b)
{
  return a + b;
}
```

# 3.7: nullptr Replaces NULL
Since C++11 **nullptr** exists and eliminates the need for redundant and potentially conflicting definitions of NULL.

# 3.8: Generalized Constant Expressions with constexpr
**constexpr** was added in C++11 and largely does what (the older) **const** did. The constexpr keyword can make compile-time constants from a wider variety of things than the original const keyword.

# 3.9: static_assert
The C++ compiler can perform checks on Boolean expressions that are known at compile time using the **static_assert** facility.
```C++
constexpr unsigned int version = 3U;

static_assert(version >= 2U, "Version is too low!");
```

# 3.10: Using <limits>
Helps verify length of types, max value of types, conformity to IEE standards, etc. See book for specific examples.

# 3.11: std::array
Can be used as a drop-in replacement for C-style arrays. Provides the comfort of a sequential container while simultaneously reducing concerns about potential memory fragmentation from dynamic memory allocation and the complexity of allocators.
```C++
#include <array>
#include <cstdint>

constexpr std::array<std::uint8_t, 3U> login_key
{
  {
    UINT8_C(0x01),
    UINT8_C(0x02),
    UINT8_C(0x03)
  }
};
```
# 3.12: Basic STL Algorithms
Various commonly used functions that save code development time and help prevent errors that would occur in hand-written code. Includes std::min()   std::max()   std::fill()   std::copy()   std::all_of()   std::for_each()   etc.

# 3.13 <numeric>
Contains useful math functions like std::accumulate() and std::inner_product()

# 3.13 atomic_load() and atomic_store()
The C++ standard library includes a collection of safe and portable atomic operations in its <atomic> library. atomic_load() for example, could be used to perform a consistent read of a 32-bit system-tick even if the value is modified in a timer interrupt service routine.

# 3.15 Digit Separators
Single quotes can be used for separating groups of digits in numeric literals as of C++14.
```C++
constexpr std::uint64_t one_trillion = UINT64_C(1'000'000'000'000);
```

# 3.16 Binary Literals
Binary literals are numeric literals written in binary form using nay of the prefixes 0b, 0B, b, or B. Binary literals were introduced with C++14.

# 3.17 User-Define LIterals
A syntax for applying custom suffixes to literal values. Standard user-defined literals were added in C++14 and include:
* s: string
* h: hours
* min: minutes
* s: seconds
* ms: milliseconds
* us: microseconds
* ns: nanoseconds
```C++
#include <string>
#include <chrono>

std::string str = "creativity"s;
std::chrono::duration time_span = 10ms;
