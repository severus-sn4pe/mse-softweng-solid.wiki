# Open Closed Principle (OCP)

> A module should be open for extension but closed for modification.

Meaning: We should write our modules so that they can be extended, without requiring them to be modified. **Abstraction is key to the OCP**. By conforming to the OCP, we create modules that are extensible, without being changed. That means, we can add new features to existing code, without changing existing code and by only adding new code. 

## Example

### The Problem
In the following code snipped, we have a Customer class with a variable `Type`. Based on the value of Type, the functionality in `Add()` changes.

Everytime, we modify `Type`, we have to update the Method `Add()`. Suppose we extend our software to have more than 2 possible values of Type, we have to update the If else statement in Add, thus we are required to touch existing code.

```c#
class Customer
{
    int Type;

    void Add(Database db)
    {
        if (Type == 0)
        {
            db.Add();
        }
        else
        {
            db.AddExistingCustomer();
        }
    }
}
```


### The Solution
The following snippet shows a better version of the Customer from above. By using a base class with the default implementation of a regular Customer and an extension `ExistingCustomer`, we can override the behaviour of `Add()` if needed.

If we want to add another Customer Type (like `AnotherCustomer`), we can simply create another Subclass. The existing code requires no changes and keeps working as before.

```c#
class Customer
{
    void Add(Database db)
    {
        db.Add();
    }
}

class ExistingCustomer : Customer
{
    override void Add(Database db)
    {
        db.AddExistingCustomer();
    }
}

// let's add another customer type:
class AnotherCustomer : Customer
{
    override void Add(Database db)
    {
        db.DoSomethingVerySpecial();
    }
}
```

The OCP cannot always be fully achieved, but evven partial OCP compliance can make dramatic improvements in the structure of an application. It is always better if changes do not propagate into existing code that already works. **If you don't have to change working code, you are less likely to break it. **