# Operator Overloading

Operator overloading gives you the ability to override the different operators (+, -, *, =, etc.) to tailor them for a different intention. 

Ex:
```cpp
class classOne {
private:
	int x;
public:
	classOne(int y)
	{
		x = y;
	}
        //Overloading the + operator
	classOne operator +(const classOne& y)
	{
		return classOne(this->x + y.x);
	}
	
	int getX()
	{
		return x;
	}
};

int main() {
	classOne obj1(1);
	classOne obj2(2);

	classOne obj3 = obj1 + obj2;

	cout << obj1.getX() << endl;
	cout << obj2.getX() << endl;
	cout << obj3.getX() << endl;
}
```

The first one will output 1, the second 2, and the third will be 3. Illustrating the overloading of the + operator to add to object instances together.

Helpful link [Operator Overloading](https://www.geeksforgeeks.org/cpp/operator-overloading-cpp/). 