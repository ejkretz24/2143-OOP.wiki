# Composition vs Aggregation

Composition and aggregation are both used to describe the relationship between classes. Composition is a stronger relationship, and entails one class "owning" the other class, while being responsible for it creation/destruction.

Ex:
```cpp
class classOne {

};

//classTwo instantiaties classOne, so it owns it
class classTwo 
{
	classOne a;
};
```

Aggregation is a weaker relationship between classes and entails one class being a container for objects of the other class.

Ex:
```cpp
class classOne {

};

class classTwo {
	vector <classOne> a;
};
```
classOne could still exist independently of classTwo, and classTwo acts as the container for classOne.

Helpful link [Association, Composition, and Aggregation](https://medium.com/design-bootcamp/association-composition-and-aggregation-in-c-3ca70336e992).