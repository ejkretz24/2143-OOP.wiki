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
