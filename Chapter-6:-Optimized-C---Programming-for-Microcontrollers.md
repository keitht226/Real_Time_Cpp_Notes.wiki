# Various ways to optimize and improve your code
* -O2 / -O3 / -Os is a balancing act between speed and code size. -O2 is likely a healthy middle ground but it depends on the hardware used and needs of the project.
* Know an Algorithm's Complexity
* Use Assembly listings and map files to understand how efficient your C++ code is and how it gets laid out in memory.
  * Note that naming will be mangled but can be unmangled using c++filt
* Know when to Use Assembly and when not to. 
  * Assembly can be called inline: `inline void enable_all() { asm volatile("sei"); }`
  * Particularly useful for things that are called very frequently
* Use comments sparingly
  * Assumes you write clear and concise code.
  * Comments should be used to explain non-bvoius algorithm details or illuminate the obscure meaning of register bit assignments.
* Simplify code with typedef
* Use native integer types
  * signed, unsigned int will produce much smaller code size than stricter typing!
  * If a 32-bit machine is forced to unnecessarily use a 8-bit integer, a lot of extra code has to be generated.
  * std::uint_fast8_t says that the type is **at least** 8 bits in size depending on the architecture.
* Use scaling with powers of two (allows optimization of multiply and divide to left / right shifts by the compiler)
  * Most compilers are very good at determining if shift and add operations will be faster than a multiply and vice versa. Check assembly listing to be sure.
* Consider ROM-Ability
  * For many microcontrollers RAM is a very limited resource. Things that can be guaranteed to be known at compile time, constexpr, should be preferred. See the following example:
```C++
namespace
{
  // std::string is a complex object involving runtime initialization with a constructor and memory allocation.
  // it cannot be placed in ROM.
  const std::string version_string1("1.23");

  // std::array can be placed in ROM
  constexpr std::array<char, 5u> version_string
  {
    { '1', '.', '2', '3', '\0' }
  };
}
```
* Avoid complicated ISRs, especially non-inline function calls.
* Use the STL consistently. It's typically more readable, briefer, and more optimized than custom code.
* Use lambda expressions. 
  * Lambda expressions offer the compiler more opportunities to optimize by making the function, its iterator range and its parameters visible to the compiler within a single block of code. In this way, the compiler has access to a richer set of register combinations, merge possibilities, etc. and it can do a better optimization.
* Use Templates and Scalability
* Use Metaprogramming to Unroll Loops (how?)
