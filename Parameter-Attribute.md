This attribute specifies a field, a property, or a method as a parameter to child fixtures.

The value specified by this attribute is set to a parameter of a child fixture's constructor the name of which is equal to the name that is specified by this attribute. If the name property of this attribute is not specified, a name of a field, a property, or a method is used.

For example:
```c#
[Specification]
class CustomerSpec
{
    [Parameter("path")]
    string WorkingDirectoryPath { get; }

    public CustomerSpec() => WorkingDirectoryPath = Path.GetTempPath();

    [Context]
    class Context01
    {
        private string DirectoryPath { get; }

        public Context01(string path) => DirectoryPath = path;
    }

    [Context]
    class Context02
    {
        private string DirectoryPath { get; }

        public Context02(string path) => DirectoryPath = path;
    }
}
```