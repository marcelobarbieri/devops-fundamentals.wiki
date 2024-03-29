# CI e CD

- Continuous Integration
- Continuous Deployment

# NuGet e processo de build e deploy

https://www.nuget.org/

> Biblioteca oficial da Microsoft

SignIn | Manage Packages

# Criando uma solução

```
> cd c:\dev\
> mkdir MoneyExtension
> cd .\MoneyExtension\
```

```
> dotnet new classlib -o MoneyExtension

The template "Class Library" was created successfully.

Processing post-creation actions...
Restoring C:\Dev\MoneyExtension\MoneyExtension\MoneyExtension.csproj:
Restore complete (0.2s)

Build succeeded in 0.4s
Restore succeeded.
```

```
> dotnet new mstest -o MoneyExtesnion.Tests

The template "MSTest Test Project" was created successfully.

Processing post-creation actions...
Restoring C:\Dev\MoneyExtension\MoneyExtension.Tests\MoneyExtension.Tests.csproj:
Restore complete (39.7s)

Build succeeded in 39.8s
Restore succeeded.
```

```
> dotnet new sln

The template "Solution File" was created successfully.
```

```
> dotnet sln add .\MoneyExtension\

Project `MoneyExtension\MoneyExtension.csproj` added to the solution.
```

```
> dotnet sln add .\MoneyExtension.Tests\

Project `MoneyExtension.Tests\MoneyExtension.Tests.csproj` added to the solution.
```

```
> dotnet clean

You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy

Build succeeded in 0.5s
```
```
> dotnet build

Restore complete (0.3s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (1.9s) → MoneyExtension\bin\Debug\net9.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (2.1s) → MoneyExtension.Tests\bin\Debug\net9.0\MoneyExtension.Tests.dll

Build succeeded in 2.5s
```

```
> cd .\MoneyExtension.Tests\
> dotnet add reference ..\MoneyExtension\

Reference `..\MoneyExtension\MoneyExtension.csproj` added to the project.
```

```
> cd ..
> dotnet build

Restore complete (0.5s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (0.2s) → MoneyExtension\bin\Debug\net9.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.4s) → MoneyExtension.Tests\bin\Debug\net9.0\MoneyExtension.Tests.dll

Build succeeded in 1.3s
```

> Compilação na ordem correta

# Escrevendo o código do pacote

```
> cd c:\dev\MoneyExtension\
> code .
```

MoneyExtension\Money.cs:

```csharp
namespace MoneyExtension;

public static class Money
{
    public static int ToCents(decimal amount)
    {
        if (amount <= 0)
            return 0;

        var text = amount
            .ToString("N2")
            .Replace(",","")
            .Replace(".","");
            
        if (string.IsNullOrEmpty(text))
            return 0;
        
        int.TryParse(text, out var result);
        return result;
    }
}
```

```
> dotnet build

Restore complete (0.3s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (1.6s) → MoneyExtension\bin\Debug\net9.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.4s) → MoneyExtension.Tests\bin\Debug\net9.0\MoneyExtension.Tests.dll

Build succeeded in 2.5s
```

MoneyExtension.Tests\MoneyExtensionTests.cs:

```csharp
namespace MoneyExtension.Tests;

[TestClass]
public class MoneyExtensionTests
{
    [TestMethod]
    public void ShouldConvertDecimalToInt()
    {
        decimal valor = 279.98M;
        var cents = valor.ToCents();
        Assert.AreEqual(27998, cents);
    }
}
```

```
> cd .\MoneyExtension.Tests\
> dotnet test

Restore complete (0.2s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (0.3s) → C:\Dev\MoneyExtension\MoneyExtension\bin\Debug\net9.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.4s) → bin\Debug\net9.0\MoneyExtension.Tests.dll
  MoneyExtension.Tests test succeeded (1.3s)

Build succeeded in 2.5s
Test run succeeded. Total: 1 Failed: 0 Passed: 1 Skipped: 0, Duration: 1.3s
```