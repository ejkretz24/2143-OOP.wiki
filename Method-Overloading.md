# Method Overloading

Method overloading occurs when functions have the same name, but different signatures. Depending on what is passed through the method when it is called, will determine the method that is utilized.

Ex:
```cpp
class baseClass {
public:
	void add() 
	{
		cout << "nothing to add" << endl;
	}
   
	void add(int a, int b) 
	{
		cout << "Sum: " << a + b << endl;
	}

	void add(int a, int b, double c) 
	{
		cout << "Sum: " << a + b + c << endl;
	}
	
};
```
As you can see, the three member functions of the class baseClass, all have the same name, but different signatures. This is a prime example of method overloading.

Helpful link [Function Overloading](https://www.w3schools.com/cpp/cpp_function_overloading.asp).