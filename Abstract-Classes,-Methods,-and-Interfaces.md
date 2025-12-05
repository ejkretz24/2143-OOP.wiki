# Abstract Classes, Methods, and Interfaces

## Abstract Methods

An abstract method is a method with no implementation and is required to be overridden in a derived class. It needs to utilize the virtual keyword, and be set to 0.

Ex:

```cpp
// Base class
class baseClass {
public:
	virtual void function1() = 0; // Pure virtual function, no implementation
   
};
```

## Abstract Class

An Abstract Class is a class that has abstract methods and concrete methods (methods that do not require inheritance from a base method and can be implemented). Despite an abstract class having concrete methods, it cannot be instantiated alone and requires a base class to derive from to complete the abstract methods.

Ex:
```cpp
class abstractClass {
private:
	int x;
public:
	abstractClass() {};
	virtual void methodOne() = 0;

	int method()
	{
		cout << "Implementation" << endl;
	}

};
```
## Interfaces

An interface is a class with no implementation, required to overridden by a derived class, and cannot be instantiated.

Ex:
```cpp
class abstractClass {
private:
	int x;
public:

	virtual void methodOne() = 0;

	virtual void methodTwo() = 0;
};
```

Helpful link [Pure Virtual](https://www.geeksforgeeks.org/cpp/pure-virtual-functions-and-abstract-classes/).