This attribute specifies a class as a context fixture.

A fixture specified by this attribute is a container fixture. When a container fixture has another one, a container fixture does not run any fixture methods. Therefore, if a fixture is defined as follows,
```c#
[Context]
class Context01
{
    [Context]
    class SubContext01 {}

    [Example]
    void Ex01() {}

    [Example]
    void Ex02() {}
}
```
the Ex01 and Ex02 methods are not run.

Carna does not search a class (not a nested class) specified by this attribute as a fixture to be run. It can be searched when the member (property or field) is defined using its type.

The available properties are as follows.

Property|Description
--------|-----------
Description|Specifies a description of a fixture.
Tag|Specifies a tag to filter a fixture.
Benefit|Specifies a benefit about a fixture.
Role|Specifies a role about a fixture.
Feature|Specifies a feature about a fixture.
CanRunParallel|Specifies a value that indicates whether child fixtures can be run in parallel. The default value is false.
IsRootFixture|Specifies a value that indicates whether this fixture is searched as a fixture to be run. The default value is false.

For examlple:
```c#
[Specification("Stack specification")]
class StackSpec
{
    [Context("When a Stack is full")]
    class StackIsFull
    {
        ...
    }
}
```
```c#
[Specification("Stack specification")]
class StackSpec
{
    [Context]
    StackIsFull Context01 { get; }    
}

[Context("When a Stack is full")]
class StackIsFull
{
    ...
}
```