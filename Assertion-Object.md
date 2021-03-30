If you want to assert property values of an object altogether, it can be done with the AssertionObject as follows;

1. creates the class inherited from the AssertionObject class.
1. defines properties you want to assert in it and specifies the AssertionPropertyAttribute attribute for them.
1. creates each instance from an expected and an actual values, and asserts them.

```c#
class User
{
    public string FirstName { get; }
    public string LastName { get; }
    public int Age { get; }
}
```
```c#
class UserAssertion : AssertionObject
{
    [AssertionProperty]
    public string FirstName { get; }
    [AssertionProperty]
    public string LastName { get; }
    [AssertionProperty]
    public int Age { get; }

    private UserAssertion(string firstName, string lastName, int age)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }

    public static UserAssertion Of(string firstName, string lastName, int age) => new UserAssertion(firstName, lastName, age);
    public static UserAssertion Of(User user) => new UserAssertion(user.FirstName, user.LastName, user.Age);
}
```
```c#
ExpectedUser = UserAssertion.Of("John", "Smith", 32);
When("to retrieve a user", () => User = UserRepository.GetById(1));
Then($"the user should be as follows:{ExpectedUser.ToDescription()}", () => UserAssertion.Of(User) == ExpectedUser);
```

If the ToDescription method defined in the AssertionObject class is called in a description for a step as above, the description is output as follows;
```
When to retrieve a user
Then the user should be as follows:
       FirstName: John
       LastName: Smith
       Age: 32
```

If you want to change the label of the property, the Description property of the AssertionPropertyAttribute attribute is specified.

```c#
[AssertionProperty("First Name")]
public string FirstName { get; }
```

If you want to do an assertion that is other than an equality for example not equal, less than, or etc., you define the property with the class inherited from the AssertionProperty class.

For example, an assertion that an age of a user is greater than or equal to 20 is defined as follow;

```c#
class UserAssertion : AssertionObject
{
    [AssertionProperty]
    public string FirstName { get; }
    [AssertionProperty]
    public string LastName { get; }
    AssertionProperty<int> Age { get; }

    private UserAssertion(string firstName, string lastName, AssertionProperty age)
    {
        FirstName = firstName;
        LastName = lastName;
        Age = age;
    }

    public static UserAssertion Of(string firstName, string lastName, int age) => new UserAssertion(firstName, lastName, new GreaterThanOrEqualAssertion<int>(age));
    public static UserAssertion Of(User user) => new UserAssertion(user.FirstName, user.LastName, new ActualValueProperty<int>(user.Age));
}
```
```c#
ExpectedUser = UserAssertion.Of("John", "Smith", 20);
When("to retrieve a user", () => User = UserRepository.GetById(1));
Then($"the user should be as follows:{ExpectedUser.ToDescription()}", () => UserAssertion.Of(User) == ExpectedUser);
```

Then the description is as follows;

```
When to retrieve a user
Then the user should be as follows:
       FirstName: John
       LastName: Smith
       Age: greater than or equal 20
```

Note: when the type of the assertion property is the type inherited from the AssertionProperty class, the AssertionPropertyAttribute attribute does not have to be specified except to have to specify the description.

The classes inherited from the AssertionProperty class defined provided by the Carna are as follows;

|class|description|
|---|---|
|EqualAssertionProperty|asserts whether a value is equal to an actual value.|
|NotEqualAssertionProperty|asserts whether a value is not equal to an actual value.|
|LessThanAssertionProperty|asserts whether a value is less than an actual value.|
|LessThanOrEqualAssertionProperty|asserts whether a value is less than or equal to an actual value.|
|GreaterThanAssertionProperty|asserts whether a value is greater than an actual value.|
|GreaterThanOrEqualAssertionProperty|asserts whether a value is greater than or equal to an actual value.|
|EnumerableAssertionProperty|asserts whether an enumerable is sequence equal to an actual enumerable.|
|ActualValueProperty|uses to specify an actual value and can't assert any other assertion properties.|