# 5.1 Template Functions
```C++
template<typename T>
T add(const T& a, const T& b)
{
  return a + b;
}

int n = add(1, 2); // 3
std::string s = add(std::string("abc"), std::string("xyz")); // "abcxyz"
```
* Notice that the template parameter is not explicitly provided. The compiler can deduce what it should be if given enough information. See below:
```C++
double d1 = add(1.1, 2.2);       // OK, 3.3 double result
double d2 = add(1.1, 2);         // ERROR, ambiguous
double d3 = add<double>(1.1, 2); // OK, 3.1 double result
```
* Multiple template types can be provided
```C++
template<typename T1,
         typename T2>
T1 add(const T1& a, const T2& b)
{
  return a + T1(b);
}

double d = add(1.1, 2); // OK, 3.1 double
```

# 5.2 Template Scalability, Code Re-Use and Efficiency
* Templates are not necessarily expanded inline and explicitly declaring them as **inline** will only serve as a recommendation to the compiler.
* Templates are typically efficient constructs due to the types needing to be known at compile time. However, a new object must be created for each type use potentially resulting in code bloat.

# 5.5 Template Default Parameters
```C++
template<typename x_type = std::uint16_t,
         typename y_type = x_type>
class point
{
  // ...
};

point<> pt16_16
{
  // ...
};
```
* If only some of the template parameters have default values, they must be at the end of the parameter list.

# 5.6 Template Specialization
* If certain types of the template parameter need to be handled in a special way, a template specialization can be used.The following example prevents floating type values from being used.
```C++
template<typename T>
T add(const T& a, const T& b)
{
  return a + b;
}

template<>
float add<float>(const float&, const float&)
{
  // explicitly create an erroneous result!
  return 0.0F;
}

template<>
double add<double>(const double&, const double&)
{
  // explicitly create an erroneous result!
  return 0.0;
}

template<>
long double add<long double>(const long double&,
                             const long double&)
{
  // explicitly create an erroneous result!
  return 0.0L;
}
```
* Partial specialization can be done so that only some of the template parameters are specialized.
```C++
template<typename x_type,
         typename y_type>
class point {...};

template<typename y_type>
class point<std::uint8_t, y_type>
{
public:
  std::uint8_t x;
  y_type       y;

  point(const std::uint8_t& x_ = x_type(),
  const y_type&             y_ = y_type()) : x(x_),
                                             y(y_)
  {}
};
```
# 5.9 Variadic Templates
* As of C++ 11 it is actually possible to create an arbitrary amount of template parameters using a new type of operator **...**.
```C++
template<typename type_to_make,
         typename ...parameters>
type_to_make* factory(void* mem,
                      parameters... params)
{
  // Construct a new pointer of kind type_to_make
  // with the placement-new operator
  // and a parameter pack argument.
  type_to_make* p = new(mem) type_to_make(params...);

  return p;
}

class something_else
{
  // ...
};
extern void* pool;
soemthing_else* p_else = factor<something_else>(pool, 12, 34);
```
* The parameter pack is unpacked at compile time trading compilation effort for improved runtime efficiency.

# 5.10 Template Metaprogramming
* Using templates at compile time to do work that may otherwise need to be done during runtime. 
* Classic example is the factorial function: N! = N(N-1) ... 2 * 1.
```C+++
template<const std::uint32_t N>
struct factorial
{
  // Multiply N * (N - 1U) with template recursion
  static constexpr std::uint32_t value = N * factorial<N - 1U>::value;
};

template<>
struct factorial<0U>
{
  // Zero'th specialization terminate teh recursion.
  static constexpr std::uint32_t value = 1U;
};
```

5.11 Tuples and Generic Metaprogramming
* std::tuple is one of the most versatile templates added to the standard library. It's a generalization of std::pair to triple, quadruple, etc.
* Unlike other stl containers, a tuple can contain multiple types of objects.
* Use std::get<0>(tuple_name) to access elements.
* std::tuple_size returns the number of objects in a tuple-type as a compile-time constant.

5.15 Variable templates
* template classes and functions exist in C++11. In C++14 you can also have template variables.
```C++
template<typename T>
T prime_number = T(541);
std::uint16_t p = prime_number<std::uint16_t>;
```