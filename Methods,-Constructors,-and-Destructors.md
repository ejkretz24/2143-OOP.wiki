# Methods, Constructors, and Destructors

## Methods

Methods are functions that are a part of a class definition or otherwise linked to a class. They can be utilized to act on private member variables of the class. Two common examples of methods are setters and getters. Setters can change member private variables whereas getters can retrieve them.

Ex:

```cpp
class recipe {

private:
	int obj;

public:

	recipe() {};
        //Creating a setter
	void setObj(int x) 
	{
		obj = x;
	};
        //Creating a getter
	int getObj() 
	{
		return obj;
	};
};
```

## Constructors

Constructors are utilized to set variables and run different operations as soon as the object is instantiated. In order for a constructor to be defined, it has to be named the same as the class.

Ex:

```cpp
class recipe {

private:
	int obj;

public:

	recipe() {
	
		obj = 0;
	};
}
```

This example automatically sets the integer obj to 0 upon class creation and does not require anything to be passed through. However, we can also utilize parametrized constructors, to set things to specifically what we want when they are called.

Ex:
```cpp
class recipe {

private:
	int obj;

public:

	recipe() {
	
		obj = 0;
	};
        //This constructor will pass through an integer upon instantization and set obj = to the value.
	recipe(int val) {

		obj = val;
	};
}
```

## Destructors

Destructors are called when an object is destroyed, they are utilized for cleaning up the memory used by the object. They are named the same as the class and are preceded with a ~.

Ex:

```cpp
class recipe {

private:
	int obj;

public:

	recipe() {
	
		obj = 0;
	};

        ~recipe(){};
}
```
Helpful links [Methods](https://www.w3schools.com/cpp/cpp_class_methods.asp), [Constructors](https://www.w3schools.com/cpp/cpp_constructors.asp) and [Destructors](https://www.geeksforgeeks.org/cpp/destructors-c/).
