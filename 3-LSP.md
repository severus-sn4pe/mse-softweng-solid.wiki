# Liskov Substitution Principle
The third principle states 
> **Subclasses should be substitutable for their base classes.**

in other words:
> **if class A is a subtype of class B, then we should be able to replace B with A without disrupting the behavior of our program**.

It is based on the concept of **Design by Contract**, which means, that any base class defines functionality, which has to be fullfilled by any implementation of that base class (or interface). Thus, a user of a base class should continue to function properly if a derivative of that base class is passed to it.

Suppose we have an interface named Car with two methods `turnOnEngine()` and `accelerate()`:
```java
public interface Car {

    void turnOnEngine();
    void accelerate();

}
```

An implementation of Car is a MotorCar like the following class:
```java
public class MotorCar implements Car {
	 
    private Engine engine;

    //Constructors, getters + setters

    public void turnOnEngine() {
	//turn on the engine!
	engine.on();
    }

    public void accelerate() {
	//move forward!
	engine.powerOn(1000);
    }
}
```

Now let's say we also have electric vehicles, which are also based on `Car`. Because the EV doesn't have an engine, it doesn't fullfil the contract of Car in the method `turnOnEngine()`.

```java
public class ElectricCar implements Car {
	 
    public void turnOnEngine() {
	throw new AssertionError("I don't have an engine!");
    }

    public void accelerate() {
	//this acceleration is crazy!
    }
}
```
