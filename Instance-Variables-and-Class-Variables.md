# Instance Variables and Class Variables

## Instance Variables

Instance variables belong to each independent object belonging to a class, and each one can have a different value. 

Ex:

```cpp
//Defining the class
class recipe{
public: 
//Defining a variable
int obj = 1;
recipe();
}

int main()
{
  recipe first;
  recipe second;

  second.obj = 3;

  cout << first.obj << " " << second.obj;
  return 0;
}
```

This will output the numbers 1 and 3. Displaying how each instance of the class recipe has their own copy of the integer obj.

## Class Variables

Class variables belong to all instances of a defined class. The variable will share the same memory space across all the copies. 

```cpp
Ex:
//Defining the class
class recipe {
public:
	//Defining a variable
	int static obj;
	recipe() {}
};

int recipe::obj;

int main()
{
	recipe first;
	recipe second;

	first.obj = 1;
	second.obj = 3;

	cout << first.obj << " " << second.obj;
	return 0;
}
```

This will output the integer 3 twice, since it was the last time the integers data was changed. Displaying how with class variables, the integer is shared between all instances of the class.

Helpful link [Instance and Class variables](https://www.geeksforgeeks.org/dsa/difference-between-instance-variable-and-class-variable/).