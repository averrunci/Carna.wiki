This attribute specifies a class as a specification fixture.

A fixture specified by this attribute is a container fixture. When a container fixture has another one, a container fixture does not run any fixture methods. Therefore, if a fixture is defined as follows,
```c#
[Specification]
class Customerspec
{
    [Specification]
    class CustomerEqualitySpec {}

    [Example]
    void Ex01() {}

    [Example]
    void Ex02() {}
}
```
the Ex01 and Ex02 methods are not run.

Carna searches a class specified by this attribute and fixtures that it contains as a fixture to be run. But a nested class specified by this attribute is excluded.

The available properties are as follows.

Property|Description
--------|-----------
Description|Specifies a description of a fixture.
Tag|Specifies a tag to filter a fixture.
Benefit|Specifies a benefit about a fixture.
Role|Specifies a role about a fixture.
Feature|Specifies a feature about a fixture.
CanRunParallel|Specifies a value that indicates whether child fixtures can be run in parallel. The default value is false.
IsRootFixture|Specifies a value that indicates whether this fixture is searched as a fixture to be run. The default value is true.

For examlple:
```c#
[Specification("Customer Specification")]
class CustomerSpec
{
    ...
}
```