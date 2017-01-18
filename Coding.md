Interesting C++ is_class design:

`template<class T> struct isclass`

`{`

````template<class C> static char test(void (C::*)(void));````

````template<class C> static int test(...);````

````enum { yes = sizeof(test<T>(0)) == 1 ? 1 : 0, no = yes^1 };````

`};`

C::* requires the function pointer to be a member of class C while ... does not require the parameter to be in a class member. So if we call test<T>(0), it will choose test(void(C::*)(void)) over test(...) if T is a class, vise versa.

SFINAE theory:

https://en.wikipedia.org/wiki/Substitution_failure_is_not_an_error

