# 4.1: Object Oriented Programming
```C++
class led_base
{
public:
  virtual void toggle() = 0;
  virtual ~led_base(){}

  bool state_is_on() const { return is_on; }

protected:
  bool is_on;

  led_base() : is_on(false){}
private:
  // private non-implemented copy constructor
  led_base(const led_base&) = delete;
  // private non-implemented copy assignment operator
  const led_base& operator=(const led_base&) = delete;
};

class led_port : public led_base
{
public:
  typedef std::uint8_t port_type;
  typedef std::uint8_t bval_type;

  led_port(const port_type p,
           const bval_type b) : port(p),
                                bval(b)
  {}
  
  virtual ~led_port(){}

  virtual void toggle()
  {
    // toggle the led
    *reinterpret_cast<volatile bval_type*>(port) ^= bval;

    // toggle the is_on indication flag
    is_on = !is_on;
  }

private:
  const port_type port;
  const bval_type bval;
};
```
* Virtual functions are override functions that can have different implementations in each child class.
* In general, the destructor of a derived class should be virtual. This ensures that the proper derived class destructor is called when destroying an object via a base class pointer.
* The constructor here is protected. As such it cannot be called from any other parts of the program except classes derived from led_base. This makes sense because led_base is intended to be just that, a base class. No one is actually supposed to create instances of led_base. Even if someone tried, the compiler would forbid it.
* The child classes do not need to explicitly state the derived virtual functions are virtual (ie; **virtual** is needed in the base class but not the child classes). Leaving it in doesn't hurt anything and is a stylistic choice. Some see it as redundant, others see it as more readable.

```C++
class led_pwm : public led_base
{
public:
  explicit led_pwm(pwm* p) : my_pwm(p){}
  virtual ~led_pwm(){}
  ...
}
```
* The **explicit** keyword on the constructor ensures that the constructor can only be used if the input parameters are supplied and prevents potential unintended automatic compiler conversion of the class to another type.

# 4.3 Inheritance
```C++
class led_port : public led_base
{
  // ...
}
```
* A derived class inhertis data members and methods from the base class and can use them subject to access control (public / protected is ok. Private is not visible).

# 4.4 Dynamic Polymorphism
```C++
void led_toggler(led_base* led)
{
  // use dynamic polymorphism to toggle a base class pointer
  led->toggle();
}

void do_something()
{
  led_toggler(&led0); // Toggle an led_port
  led_toggler(&led1); // Toggle an led_port
  led_toggler(&led2); // Toggle an led_pwd
  led_toggler(&led3); // Toggle an led_pwd
}
```
* 