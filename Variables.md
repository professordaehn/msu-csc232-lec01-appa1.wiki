A variable, whose name is a C++ identifier, represents a memory location that contains a value of a particular type. For example,

```C++
double radius;
```

declares a variable named radius that can store any value of type `double`.

The above declaration is also a definition in that it assigns memory for the variable `radius`. The memory location however, has no particular initial value and so is said to be uninitialized. _You should avoid uninitialized variables by defining an appropriate initial value_. For example:

```C++
double volume{4 * PI * radius * radius * radius / 3};
```

This assumes, of course, `PI` and `radius` have already been defined.