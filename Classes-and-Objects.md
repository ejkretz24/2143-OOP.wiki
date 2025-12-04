# Classes, Objects, and Instance Variables

## Classes and Instance Variables

A class is a definition to create an object. They contain member variables and member functions. A class acts as a "recipe", for the object, pre-defining what it will consist of. An instance variable is a variable that belongs to a class, and is created when the class is called in main.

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
