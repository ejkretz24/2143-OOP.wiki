# Classes, Objects, and Instance Variables

## Classes and Instance Variables

A class is a definition to create an object. They contain member variables and member functions. A class acts as a "recipe", for the object, pre-defining what it will consist of.

Ex:
```cpp

//Defining the class
class recipe{
//Defining a variable
int obj = 1;
recipe();
}

int main()
{
  return 0;
}
```

## Objects

An object is an instance of a class. A class does not exist in memory until it is instantiated somewhere in the code. When the object is instantiated, the recipe is being "cooked" based on the recipe (class definition).

Ex:
```cpp
class recipe{
int obj = 1;
recipe();
}

int main()
{
  //Instantiating the object
  recipe obj1;
  return 0;
}
```
Helpful link [Classes & Objects](https://www.w3schools.com/cpp/cpp_classes.asp).