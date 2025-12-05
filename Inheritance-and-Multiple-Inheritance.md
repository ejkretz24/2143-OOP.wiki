# Inheritance and Multiple Inheritance

## Inheritance

Inheritance allowed one class to use members and functions from another class. You have the base class, and the derived class. The derived class is the lass that is inheriting from the base.

Ex:

```cpp
// Base class
class baseClass {
public:
    void function1() 
    {
        cout << "First base class \n";
    }
};


//Derived class
class derivedClass : public baseClass{};

int main() {
    derivedClass obj;
	obj.function1(); // Calls function from baseClass
    return 0;
}
```

In this example car inherits and utilizes the function "honk" from the base class.

## Multiple Level Inheritance

Multiple level inheritance means one derived class can inherit from multiple base classes.

Ex:
```cpp
#include<iostream>

using namespace std;

// Base class
class firstClass {
public:
    void function1() 
    {
        cout << "First base class \n";
    }
};


//Base class
class secondClass{
public:
    void function2() 
    {
        cout << "Second base class \n";
	}
};


//Derived class
class derivedClass : public secondClass, public firstClass {};

int main() {
    derivedClass obj;
	obj.function1(); // Calls function from firstClass
	obj.function2(); // Calls function from secondClass
    return 0;
}

```
Helpful links [Inheritance}(https://www.w3schools.com/cpp/cpp_inheritance.asp) and [Multiple Inheritance](https://www.w3schools.com/cpp/cpp_inheritance_multiple.asp).