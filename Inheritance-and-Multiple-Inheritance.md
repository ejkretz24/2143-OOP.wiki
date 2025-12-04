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



