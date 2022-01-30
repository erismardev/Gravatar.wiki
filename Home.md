## How to use

#### Add package
```
dotnet add package Gravatar.Extensions
```

#### Code
```csharp
using Gravatar.Extensions;

public class MyClass
{
    public void MyMethod(string email)
    {
        var gravatar = email.ToGravatar();
    }
}
```

