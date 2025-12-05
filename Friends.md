# Friends

The friend keyword in C++ allows methods and other classes to access the private members of another class. Members that they would normally not have access too.

Ex:

```cpp
class classOne {
private:
	int x;

public:

	void getX()
	{
		cout << x;
	};

	//Friended method that exists outside of class
	friend void setX(classOne & a);
};

void setX(classOne & a)
{
	a.x = 10;
}

int main() 
{
	classOne a;
	setX(a);
	a.getX();
}
```

Helpful link [C++ Friend Keyword](https://www.w3schools.com/cpp/cpp_friend_function.asp).