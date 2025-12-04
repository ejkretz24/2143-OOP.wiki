# Inheritance and Multiple Inheritance

## Inheritance

Inheritance allowed one class to use members and functions from another class. You have the base class, and the derived class. The derived class is the lass that is inheriting from the base.

Ex:

```cpp
// Base class
class Vehicle {
  public:
    string brand = "Ford";
    void honk() {
      cout << "Tuut, tuut! \n" ;
    }
};

// Derived class
class Car: public Vehicle {
  public:
    string model = "Mustang";
};

int main() {
  Car myCar;
  myCar.honk();
  cout << myCar.brand + " " + myCar.model;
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

``
