#Polymorphism and Virtual Functions

## Polymorphism

Polymorphism allows attributes inherited by a derived class to be utilized in different ways than the original intention. Using the "virtual" keyword, allows a member function to be overridden by a derived class's function with the same name.

Ex:
```cpp
#include<iostream>

using namespace std;

// Base class
class baseClass {
public:
    virtual void function1() 
    {
        cout << "First base class \n";
    }
};


//Derived class
class derivedClass : public baseClass{
public:
    void function1()
    {
		cout << "Function1 overriden in the derived class \n";
	}
};

int main() {
    derivedClass obj;
	obj.function1(); // Calls function from baseClass
    return 0;
}
```

As you can see, we utilized the same function, however it was overridden in the derived class. Allowing it to be utilized in a different way.

## Pure Virtual Functions

Pure Virtual functions are functions that have no implementation and are required to be overridden in a derived class. 

Ex:
```cpp
#include<iostream>

using namespace std;

// Base class
class baseClass {
public:
	virtual void function1() = 0; // Pure virtual function, no implementation
   
};


//Derived class
class derivedClass : public baseClass{
public:
    void function1()
    {
		cout << "Function1 overriden in the derived class \n";
	}
};

int main() {
    derivedClass obj;
	obj.function1(); // Calls function from baseClass
    return 0;
}
```
Helpful links [Polymorphism](https://www.geeksforgeeks.org/cpp/cpp-polymorphism/) and [Virtual Functions](https://www.w3schools.com/cpp/cpp_virtual_functions.asp).