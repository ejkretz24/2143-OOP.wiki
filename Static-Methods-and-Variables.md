# Static Methods and Variables

## Static Methods

Static methods are similar to regular methods; however static methods can be called without the class being instantiated into an object.

Ex:

```cpp
class recipe {

private:
	int obj;

public:

	recipe() {
	
		obj = 0;

	};

	static int mult(int x) {

		return x * 2;
	};

};


int main()
{
        //Utilizing the mult function without instantiating recipe class
	cout << recipe::mult(5) << endl;

	return 0;
}
```

This will output the number 10. Despite never creating an object we were able to utilize the function.

## Static Members

Static members are initialized only one time while the program is running and are shared throughout all instances of the class.

Ex:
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

This section of code will output the number three twice, despite each instance being changed to different numbers.

Helpful link [Static Members](https://www.geeksforgeeks.org/cpp/static-member-function-in-cpp/).