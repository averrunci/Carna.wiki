If you want to define the initialization of the fixture, you can define it in a constructor.

If you want to define the cleanup of the fixture, you can implement IDisposable interface and define it in IDisposable.Dispose method.

For example:
```c#
[Specification]
class CustomerSpec : IDisposable
{
    public CustomerSpec() {}

    public void Dispose() {}

    [Example]
    void Ex01() {}

    [Example]
    void Ex02() {}
}
```
The execution order is
1. CustomerSpec constructor
1. CustomerSpec.Ex01 method
1. CustomerSpec.Dispose method
1. CustomerSpec constructor
1. CustomerSpec.Ex02 method
1. CustomerSpec.Dispose method

If the fixture has a parent fixture, a constructor of the parent fixture is performed before all fixture methods of the fixture are performed and IDisposable.Dispose method of the parent fixture is performed after all fixture methods of the fixture are performed.

For example:
```c#
[Specification]
class CustomerSpec : IDisposable
{
    public CustomerSpec() {}

    public void Dispose() {}

    [Context]
    class Context01 : IDisposable
    {
        public Context01() {}

        public void Dispose() {}

        [Example]
        void Ex01() {}

        [Example]
        void Ex02() {}
    }
}
```
The execution order is
1. CustomerSpec constructor
1. CustomerSpec.Context01 constructor
1. CustomerSpec.Context01.Ex01 method
1. CustomerSpec.Context01.Dispose method
1. CustomerSpec.Context01 constructor
1. CustomerSpec.Context01.Ex02 method
1. CustomerSpec.Context01.Dispose method
1. CustomerSpec.Dispose method

If you want to use the value that is initialized in a constructor of the parent fixture for the initialization of the fixture, you can specify ParameterAttribute to the value of the parent fixture and specify it in a parameter of a constructor of the fixture. The value is set to a parameter the name of which is equal to the name of ParameterAttribute.

For example:
```c#
[Specification]
class CustomerSpec
{
    [Parameter]
    private readonly string workingDirectoryPath;

    public CustomerSpec() => workingDirectoryPath = Path.GetTempPath();

    [Context]
    class Context01
    {
        private string WorkingDirectoryPath { get; }

        public Context01(string workingDirectoryPath) => WorkingDirectoryPath = workingDirectoryPath;

        [Example]
        void Ex01() {}

        [Example]
        void Ex02() {}
    }
}
```

If you want to define the cleanup of the fixture asynchronously, you can implement IAsyncDisposable interface and define it in IAsyncDisposable.DisposeAsync method.

For example:
```c#
[Specification]
class CustomerSpec : IAsyncDisposable
{
    public CustomerSpec() {}

    public async ValueTask DisposeAsync() {}

    [Example]
    void Ex01() {}

    [Example]
    void Ex02() {}
}
```