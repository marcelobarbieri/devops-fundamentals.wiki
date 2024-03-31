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

> dotnet new classlib -o MoneyExtension

The template "Class Library" was created successfully.

Processing post-creation actions...
Restoring C:\Dev\MoneyExtension\MoneyExtension\MoneyExtension.csproj:
Restore complete (0.2s)

Build succeeded in 0.4s
Restore succeeded.

> dotnet new mstest -o MoneyExtesnion.Tests

The template "MSTest Test Project" was created successfully.

Processing post-creation actions...
Restoring C:\Dev\MoneyExtension\MoneyExtension.Tests\MoneyExtension.Tests.csproj:
Restore complete (39.7s)

Build succeeded in 39.8s
Restore succeeded.

> dotnet new sln

The template "Solution File" was created successfully.

> dotnet sln add .\MoneyExtension\

Project `MoneyExtension\MoneyExtension.csproj` added to the solution.

> dotnet sln add .\MoneyExtension.Tests\

Project `MoneyExtension.Tests\MoneyExtension.Tests.csproj` added to the solution.

> dotnet clean

You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy

Build succeeded in 0.5s

> dotnet build

Restore complete (0.3s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (1.9s) → MoneyExtension\bin\Debug\net6.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (2.1s) → MoneyExtension.Tests\bin\Debug\net6.0\MoneyExtension.Tests.dll

Build succeeded in 2.5s

> cd .\MoneyExtension.Tests\
> dotnet add reference ..\MoneyExtension\

Reference `..\MoneyExtension\MoneyExtension.csproj` added to the project.

> cd ..
> dotnet build

Restore complete (0.5s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (0.2s) → MoneyExtension\bin\Debug\net6.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.4s) → MoneyExtension.Tests\bin\Debug\net6.0\MoneyExtension.Tests.dll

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
  MoneyExtension succeeded (1.6s) → MoneyExtension\bin\Debug\net6.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.4s) → MoneyExtension.Tests\bin\Debug\net6.0\MoneyExtension.Tests.dll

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
  MoneyExtension succeeded (0.3s) → C:\Dev\MoneyExtension\MoneyExtension\bin\Debug\net6.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.4s) → bin\Debug\net6.0\MoneyExtension.Tests.dll
  MoneyExtension.Tests test succeeded (1.3s)

Build succeeded in 2.5s
Test run succeeded. Total: 1 Failed: 0 Passed: 1 Skipped: 0, Duration: 1.3s
```

# Enviando o código do pacote para o GitHub

```
> cd c:\dev\MoneyExtension\

> dotnet new gitignore
The template "dotnet gitignore file" was created successfully.

> git init
Initialized empty Git repository in C:/Dev/MoneyExtension/.git/
```

Criar o repositório no GitHub (i.e., money-extensions)

```
> git add --all

> git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   .gitignore
        new file:   MoneyExtension.Tests/MSTestSettings.cs
        new file:   MoneyExtension.Tests/MoneyExtension.Tests.csproj
        new file:   MoneyExtension.Tests/MoneyExtensionTests.cs
        new file:   MoneyExtension.sln
        new file:   MoneyExtension/Money.cs
        new file:   MoneyExtension/MoneyExtension.csproj

> git commit -m "Finalizada a primeira versão"
[main (root-commit) d633f06] Finalizada a primeira vers├úo
 7 files changed, 583 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 MoneyExtension.Tests/MSTestSettings.cs
 create mode 100644 MoneyExtension.Tests/MoneyExtension.Tests.csproj
 create mode 100644 MoneyExtension.Tests/MoneyExtensionTests.cs
 create mode 100644 MoneyExtension.sln
 create mode 100644 MoneyExtension/Money.cs
 create mode 100644 MoneyExtension/MoneyExtension.csproj

> git remote add origin https://github.com/marcelobarbieri/money-extensions.git

> git push -u origin main

Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 12 threads
Compressing objects: 100% (11/11), done.
Writing objects: 100% (11/11), 5.20 KiB | 5.20 MiB/s, done.
Total 11 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/marcelobarbieri/money-extensions.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

# Melhores práticas no deploy do pacote

> Nunca utilizar o build local (**dotnet build**) pois carrega muitos recursos desnecessários ao ambiente produtivo para escala de máquina ou de capacidade

> Não executar os testes finais somente na máquina local

Passos:
1. Pegar o código
2. Subir uma máquina (kernel puro, o mais básico possível)
3. Copiar o código
4. Build
5. Testar
6. Publicar
7. Excluir a máquina

Ferramenta (externa)
- GitHub Actions 

# Iniciando o Workflow

> Evitar múltiplos projetos dentro de um mesmo repositório

GitHub Actions
- Leitura e interpretação dos arquivos *.yml dentro da pasta .github/workflows para fazer o deployment (.e., .github/workflows/main.yml)

Garantir que esteja com as últimas versões:

```
> git pull
Already up to date.

> code .
```

New file: **.github/workflows/main.yml**:

```yml
name: Build and deploy package

on:
    push:
        branches:
            -main

jobs:
    build-and-deploy:
        runs-on: ubuntu-latest
```

Extensions:
- GitHub Actions
- indent-rainbow

> runs-on: ubuntu-latest

> runs-on: windows-latest

# Entendendo os Actions

https://github.com/actions/

https://github.com/actions/setup-dotnet

```yml
name: Build and deploy package

on:
    push:
        branches:
            -main

jobs:
    build-and-deploy:
        runs-on: ubuntu-latest

        steps:
        - uses: actions/checkout@main

        - name: Set up .NET Core
          uses: actions/setup-dotnet@v4
          with:
            dotnet-version: '6.0.x'
```

# Gerando o pacote via Workflow

```yml
name: Build and deploy package

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@main

    - name: Set up .NET Core
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '6.0.x'    

    - name: Build with dotnet
      run: dotnet build --configuration Release
    
    - name: Test
      run: dotnet test

    - name: Create the Package
      run: dotnet pack --configuration Release
```

# Editar os detalhes do pacote

Executar linhas de comando localmente para garantir o funcionamento antes de enviar para o GitHub

```
> cd c:\dev\MoneyExtension\

> dotnet build --configuration Release
Restore complete (0.6s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (1.7s) → MoneyExtension\bin\Release\net6.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.7s) → MoneyExtension.Tests\bin\Release\net6.0\MoneyExtension.Tests.dll

Build succeeded in 3.1s
```

Notar a criação da pasta **Release** dentro de **c:\dev\MoneyExtension\MoneyExtension\Release\bin\net6\**:
- *.deps.json
- *.dll
- *.pdb

```
> dotnet test
Restore complete (0.3s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  MoneyExtension succeeded (0.3s) → MoneyExtension\bin\Debug\net6.0\MoneyExtension.dll
  MoneyExtension.Tests succeeded (0.4s) → MoneyExtension.Tests\bin\Debug\net6.0\MoneyExtension.Tests.dll
  MoneyExtension.Tests test succeeded (1.3s)

Build succeeded in 2.6s
Test run succeeded. Total: 1 Failed: 0 Passed: 1 Skipped: 0, Duration: 1.3s

> dotnet pack --configuration Release
MSBuild version 17.3.2+561848881 for .NET
  Determining projects to restore...
  All projects are up-to-date for restore.
  MoneyExtension -> C:\dev\MoneyExtension\MoneyExtension\bin\Release\net6.0\MoneyExtension.dll
  Successfully created package 'C:\dev\MoneyExtension\MoneyExtension\bin\Release\MoneyExtension.1.0.0.nupkg'.
```

- Foi disponibilizado arquivo com a extensão *.1.0.0.0.nupkg dentro de bin/Release (i.e., MoneyExtension.1.0.0.nupkg)
- Entender de onde vieram as informações do pacote
- Criar um diretório **Media** na solução
- Identificar o pacote final (i.e., MoneyExtension)
- Incluir informações no *.csproj do projeto final

MoneyExtension/MoneyExtension/MoneyExtension.csproj:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>

    <PackageId>BarbieriMoneyExtensions</PackageId>
    <Version>1.0.0</Version>
                    
    <License>MIT</License>
    <Authors>Marcelo Barbieri</Authors>
    <Company>barbieri.dev</Company>
    <PackageDescripton>Extension to convert decimal to integer</PackageDescripton>
    <Description>Extension to convert decimal to integer</Description>
    <RepositoryUrl>https://github.com/marcelobarbieri/money-extensions</RepositoryUrl>
    <PackageProjectUrl>https://github.com/marcelobarbieri/money-extensions</PackageProjectUrl>
    <PackageLicenseExpression>MIT</PackageLicenseExpression>
    <PackageIcon>icon.png</PackageIcon>
    <PackageTags>money;int;decimal;converter</PackageTags>
    <Title>Money Extensions</Title>
    <Summary>Extension to convert decimal to integer</Summary>

  </PropertyGroup>
</Project>

```

```xml
<icon>https://baltaio.blob.core.windows.net/static/images/icons/flunt-icon.png</icon>
<ReleaseNotes></ReleaseNotes>
```

```
> dotnet pack --configuration Release
```

```xml
...
  <ItemGroup>
    <None Include="..\Media\icon.png" Pack="true" PackagePath="\" />
  </ItemGroup>
```

> Disponibilizar o ícone no diretório

```
> dotnet pack --configuration Release

MSBuild version 17.3.2+561848881 for .NET
  Determining projects to restore...
  All projects are up-to-date for restore.
  MoneyExtension -> C:\dev\MoneyExtension\MoneyExtension\bin\Release\net6.0\MoneyExtension.dll
  Successfully created package 'C:\dev\MoneyExtension\MoneyExtension\bin\Release\BarbieriMoneyExtensions.1.0.0.nupkg'.
```

Será disponibilizar o arquivo *.nupkg dentro de **bin/Release** (i.e., BarbieriMoneyExtensions.1.0.0.nupkg)

MoneyExtension/MoneyExtension/MoneyExtension.csproj (final):

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>

    <PackageId>BarbieriMoneyExtensions</PackageId>
    <Version>1.0.0</Version>
    <License>MIT</License>
    <Authors>Marcelo Barbieri</Authors>
    <Company>barbieri.dev</Company>
    <PackageDescripton>Extension to convert decimal to integer</PackageDescripton>
    <Description>Extension to convert decimal to integer</Description>
    <RepositoryUrl>https://github.com/marcelobarbieri/money-extensions</RepositoryUrl>
    <PackageProjectUrl>https://github.com/marcelobarbieri/money-extensions</PackageProjectUrl>
    <PackageLicenseExpression>MIT</PackageLicenseExpression>
    <PackageIcon>icon.png</PackageIcon>
    <PackageTags>money;int;decimal;converter</PackageTags>
    <Title>Money Extensions</Title>
    <Summary>Extension to convert decimal to integer</Summary>
  </PropertyGroup>

  <ItemGroup>
    <None Include="..\Media\icon.png" Pack="true" PackagePath="\" />
  </ItemGroup>
</Project>

```

# GitHub Secrets e NuGet Push
 
Faz-se necessário obter uma chave do NuGet para conseguir fazer o *deployment* do GitHub para o NuGet
- API Keys

Create
- Key Name
- Expires In
- Package Owner
- Select Scopes (Push new packages and package versions)
- Glob Pattern
Copy Key

GitHub
- Settings
- Secrets and variables
- Actions
- New repository secret (NUGET_TOKEN)
- Add Secret

```
dotnet nuget push
```

Adicionar ao yaml file:

```yml
...

    - name: Publish
      run: dotnet nuget push "MoneyExtension/bin/Release/*.nupkg" -k ${{ secrets.NUGET_TOKEN }} -s https://api.nuget.org/v3/index.json

```

main.yml:

```yml
name: Build and deploy package

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@main

    - name: Set up .NET Core
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '6.0.x'    

    - name: Build with dotnet
      run: dotnet build --configuration Release
    
    - name: Test
      run: dotnet test

    - name: Create the Package
      run: dotnet pack --configuration Release

    - name: Publish
      run: dotnet nuget push "MoneyExtension/bin/Release/*.nupkg" -k ${{ secrets.NUGET_TOKEN }} -s https://api.nuget.org/v3/index.json

```
# Publicando o pacote com GitHub Actions

```
> git add --all
> git status

error: did you mean `--all` (with two dashes)?
PS C:\dev\MoneyExtension> git add --all
PS C:\dev\MoneyExtension> git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   .github/workflows/main.yml
        new file:   Media/icon.png
        modified:   MoneyExtension.Tests/MoneyExtension.Tests.csproj
        modified:   MoneyExtension/MoneyExtension.csproj
        new file:   global.json

> git commit -m "Iniciando a publicação"

[main f746d87] Iniciando a publica├º├úo
 5 files changed, 55 insertions(+), 2 deletions(-)
 create mode 100644 .github/workflows/main.yml
 create mode 100644 Media/icon.png
 create mode 100644 global.json

> git push -u origin main

Enumerating objects: 17, done.
Counting objects: 100% (17/17), done.
Delta compression using up to 12 threads
Compressing objects: 100% (8/8), done.
Writing objects: 100% (12/12), 47.30 KiB | 15.76 MiB/s, done.
Total 12 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/marcelobarbieri/money-extensions.git
   d633f06..f746d87  main -> main
branch 'main' set up to track 'origin/main'.

```

![](./Assets/Images/Image001.png)

![image](https://github.com/marcelobarbieri/devops-fundamentals/assets/86416342/e5a9cc78-4228-4d80-b566-5e9506171a37)

```
> cd c:\dev\
> dotnet new console -o TestMoneyExtension
> cd .\TestMoneyExtension\
> git init
> git remote add origin https://github.com/marcelobarbieri/money-extensions-test.git
> dotnet add package BarbieriMoneyExtensions --version 1.0.0

Build succeeded in 0.3s
info : X.509 certificate chain validation will use the default trust store selected by .NET for code signing.
info : X.509 certificate chain validation will use the default trust store selected by .NET for timestamping.
info : Adding PackageReference for package 'BarbieriMoneyExtensions' into project 'C:\dev\TestMoneyExtension\TestMoneyExtension.csproj'.
info : Restoring packages for C:\dev\TestMoneyExtension\TestMoneyExtension.csproj...
info :   GET https://api.nuget.org/v3-flatcontainer/barbierimoneyextensions/index.json
info :   OK https://api.nuget.org/v3-flatcontainer/barbierimoneyextensions/index.json 646ms
info :   GET https://api.nuget.org/v3-flatcontainer/barbierimoneyextensions/1.0.0/barbierimoneyextensions.1.0.0.nupkg
info :   OK https://api.nuget.org/v3-flatcontainer/barbierimoneyextensions/1.0.0/barbierimoneyextensions.1.0.0.nupkg 631ms
info : Installed BarbieriMoneyExtensions 1.0.0 from https://api.nuget.org/v3/index.json to C:\Users\marce\.nuget\packages\barbierimoneyextensions\1.0.0 with content hash Bsw3XEZtD91WRXa2q/1dwnVeVQhh3sXvlxnKSh9lRko2PfQfJblylpR2eYXJ4tEXvjwCLEIggAfY73JEk/6Afw==.
info :   GET https://api.nuget.org/v3/vulnerabilities/index.json
info :   OK https://api.nuget.org/v3/vulnerabilities/index.json 63ms
info :   GET https://api.nuget.org/v3-vulnerabilities/2024.03.29.05.40.43/vulnerability.base.json
info :   GET https://api.nuget.org/v3-vulnerabilities/2024.03.29.05.40.43/2024.03.29.23.40.49/vulnerability.update.json
info :   OK https://api.nuget.org/v3-vulnerabilities/2024.03.29.05.40.43/vulnerability.base.json 84ms
info :   OK https://api.nuget.org/v3-vulnerabilities/2024.03.29.05.40.43/2024.03.29.23.40.49/vulnerability.update.json 602ms
info : Package 'BarbieriMoneyExtensions' is compatible with all the specified frameworks in project 'C:\dev\TestMoneyExtension\TestMoneyExtension.csproj'.
info : PackageReference for package 'BarbieriMoneyExtensions' version '1.0.0' added to file 'C:\dev\TestMoneyExtension\TestMoneyExtension.csproj'.
info : Writing assets file to disk. Path: C:\dev\TestMoneyExtension\obj\project.assets.json
log  : Restored C:\dev\TestMoneyExtension\TestMoneyExtension.csproj (in 2.94 sec).
```

TestMoneyExtension.csproj:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net9.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="BarbieriMoneyExtensions" Version="1.0.0" />
  </ItemGroup>

</Project>

```

Program.cs:

```c#
using MoneyExtension;

var valor = 279.98M;
var cents = valor.ToCents();
```

# Atualizando o pacote

```
> cd c:\dev\MoneyExtension

> git pull
Already up to date.

> git checkout -b change-var-names
Switched to a new branch 'change-var-names'
```

MoneyExtension/MoneyExtension/Money.cs:

```
namespace MoneyExtension;

public static class Money
{
    public static int ToCents(this decimal amount)
    {
        if (amount <= 0)
            return 0;

        var value = amount
            .ToString("N2")
            .Replace(",","")
            .Replace(".","");
            
        if (string.IsNullOrEmpty(value))
            return 0;
        
        int.TryParse(value, out var result);
        return result;
    }
}
```

MoneyExtension/MoneyExtension/MoneyExtension.csproj

```xml
...
    <Version>1.0.1</Version>
...
```

```
> dotnet clean
> dotnet build
> dotnet test
> dotnet build --configuration Release
> dotnet pack --configuration Release
/bin/Release/BarbieriMoneyExtensions.1.0.1.nupkg

> git add --all
> git commit -m "Finalizado troca de nomes"
> git push -u origin change-var-names
```

# Publicando uma atualização do pacote

Observar que nos *Action* existe somente um workflow criado anteriormente (i.e., Iniciando a publicação) e que no NuGet o pacote continua na versão 1.0.0

O **deployment** automatizado ainda não ocorreu pois as alterações não foram mescladas com a **branch main**.

> O desenvolvimento não deve ocorrer diretamente na branch main, mas em branchs ramificadas

- Compare & pull request
- Merge pull request
- Actions: Build and deploy
- NuGet

# Apresentando o GitHub Packages

# Criando o repositório do pacote

Criar um repositório privado (i.e., my-custom-private-package)

```
> cd c:\dev\
> git clone https://github.com/marcelobarbieri/my-custom-private-package.git MyCustomPrivatePackage
> cd .\MyCustomPrivatePackage\
> dotnet new classlib 
> dotnet new gitignore
> git add -all
> git commit -m "Versao 1"
> git push -u origin main
```

# Entendendo os sources do NuGet

```
> code .
```

Create a new file **.github/workflows/main.yml**

MyCustomPrivatePackage.csproj:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>

    <PackageId>MyCustomPrivatePackage</PackageId>
    <Version>1.0.0</Version>
    <Authors>Marcelo Barbieri</Authors>
    <Company>barbieri.dev</Company>
    <PackageDescription>Meu Pacote de Exemplo</PackageDescription>
    <RepositoryUrl>https://github.com/marcelobarbieri/my-custom-private-package</RepositoryUrl>
  </PropertyGroup>

</Project>
```

```
> dotnet build --configuration Release
> dotnet pack --configuration Release
```

O código anterior para ser publicado no NuGet ficou da seguinte forma:

```
> dotnet nuget push "bin/Release/*.nupkg" -s nuget --skip-duplicate
```

Agora o source será alterado para o GitHub Packages com a url abaixo:

https://nuget.pkg.github.com/<ORGANIZATION\>/index.json

Para verificar as fontes cadastradas:

```
> dotnet nuget list source

Registered Sources:
  1.  nuget.org [Enabled]
      https://api.nuget.org/v3/index.json
  2.  Microsoft Visual Studio Offline Packages [Enabled]
      C:\Program Files (x86)\Microsoft SDKs\NuGetPackages\
```

# Inspecionando os sources do NuGet

Etapas:
1. Enviar o pacote para uma fonte específica;
2. Baixar o pacote.

https://nuget.pkg.github.com/marcelobarbieri/index.json

# Utilizando GitHub Tokens para autenticação

.github/workflows/main.yml:

```yml
name: Build and deploy

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@main

    - name: Set up .NET Core
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '6.0.x'    

    - name: Build with dotnet
      run: dotnet build --configuration Release
    
    - name: Create the Package
      run: dotnet pack --configuration Release

    - name: Publish
      run: dotnet nuget push "bin/Release/*.nupkg" -k ${{ secrets.GITHUB_TOKEN }} -s https://nuget.pkg.github.com/marcelobarbieri/index.json 
```

# Publicando pacotes no GitHub Packages

```
git add --all
git commit -m "Adicionado Workflow"
git push -u origin main
```

Será executado o build/deploy nos Actions com a publicação do pacote.


Importante:
- Utilizar nome de pacote que não existe (i.e., inserir GUID na nomenclatura)
- Utilizar repositório da organização

# Adicionando o GitHub Packages como source no NuGet

Como o pacote é privado não é possível encontra-lo com o comando **dotnet add packages** pois 
1. o source do NuGet não está instalado.
2. não está autorizado

```
> dotnet nuget list source

Registered Sources:
  1.  nuget.org [Enabled]
      https://api.nuget.org/v3/index.json
  2.  Microsoft Visual Studio Offline Packages [Enabled]
      C:\Program Files (x86)\Microsoft SDKs\NuGetPackages\

> dotnet nuget add source https://nuget.pkg.github.com/ultimattebr/index.json --name "GitHub Ultimatte"

Package source with Name: GitHub Ultimatte added successfully.

> dotnet nuget list source

Registered Sources:
  1.  nuget.org [Enabled]
      https://api.nuget.org/v3/index.json
  2.  Microsoft Visual Studio Offline Packages [Enabled]
      C:\Program Files (x86)\Microsoft SDKs\NuGetPackages\
  3.  GitHub Ultimatte [Enabled]
      https://nuget.pkg.github.com/ultimattebr/index.json
```

# Adicionando pacotes do GitHub Package

Nesta ordem:
1. Arquivo **NuGet.config** na raiz da aplicação
2. Arquivo **NuGet.global** para configuração global

NuGet.Global at:

```
%appdata%\NuGet\NuGet.Config
```

Create a token (PAT) at: **Profile | Settings | Developer Settings | Personal Access Tokens | Tokens Classic**

Select scopes:
- repo
- workflow
- write:packages
- delete:packages

> PAT - Personal Access Token

```
> dotnet new console -o MyCustomPackageTest -f net6.0
```

Criação do NuGet.Config na raiz da aplicação:

```xml 
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <packageSources>
        <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
        <add key="github" value="https://nuget.pkg.github.com/ultimattebr/index.json" />        
    </packageSources>
    <packageSourceCredentials>
        <github>
            <add key="Username" value="marcelobarbieri" />
            <add key="ClearTextPassword" value="*** substituir por GITHUB_TOKEN" />
        </github>
    </packageSourceCredentials>
</configuration>
```

```
> dotnet add package MyCustomPackage_1f643da4-0cc2-41aa-85af-d5809da5800c --version 1.0.1
```

*.csproj:
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net9.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="MyCustomPackage_1f643da4-0cc2-41aa-85af-d5809da5800c" Version="1.0.1" />
  </ItemGroup>

</Project>
```

# Dependências entre GitHub Packages

Criação de um segundo pacote

```
> dotnet new classlib -o MySecondCustomPackage
> cd MySecondCustomPackage
> dotnet add package MyCustomPackage_1f643da4-0cc2-41aa-85af-d5809da5800c --version 1.0.0
> dotnet new gitignore
> git init
```

Criar um novo repositório na organização do GitHub

```
> git remote add origin https://github.com/ultimattebr/my-custom-package-2.git
> git push -u origin main
```

# Testando o Workflow

Criar o arquivo **.github/workflows/main.yml**:

```yml
name: Build and deploy

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@main

    - name: Set up .NET Core
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '6.0.x'    

    - name: Build with dotnet
      run: dotnet build --configuration Release
    
    - name: Create the Package
      run: dotnet pack --configuration Release

    - name: Add Source      
      run: dotnet nuget add source --username marcelobarbieri --password ${{ secrets.GITHUB_TOKEN }} --store-password-in-clear-text --name github "https://nuget.pkg.github.com/ultimattebr/index.json"

    - name: Publish
      run: dotnet nuget push "bin/Release/*.nupkg" --api-key ${{ secrets.GITHUB_TOKEN }} --source https://nuget.pkg.github.com/ultimattebr/index.json
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

*.csproj:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>

    <PackageId>MyCustomPackage_b25a9d4e-e238-452c-8f03-b6ab620935ea</PackageId>
    <Version>1.0.0</Version>
    <Authors>Marcelo Barbieri</Authors>
    <Company>Ultimatte</Company>
    <PackageDescription>Meu Pacote de Exemplo</PackageDescription>
    <RepositoryUrl>https://github.com/ultimattebr/my-custom-package-2</RepositoryUrl>     
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="MyCustomPackage_1f643da4-0cc2-41aa-85af-d5809da5800c" Version="1.0.0" />
  </ItemGroup>

</Project>

```

```
> git add --all
> git commit -m "Commit"
> git push -u origin main
```

Actions:

```
Run dotnet build --configuration Release
  dotnet build --configuration Release
  shell: /usr/bin/bash -e {0}
  env:
    DOTNET_ROOT: /usr/share/dotnet
  
MSBuild version 17.9.6+a4ecab3[2](https://github.com/ultimattebr/my-custom-package-2/actions/runs/8501373196/job/23284216459#step:4:2)4 for .NET
  Determining projects to restore...
/home/runner/work/my-custom-package-2/my-custom-package-2/MySecondCustomPackage.csproj : error NU1101: Unable to find package MyCustomPackage_1f64[3](https://github.com/ultimattebr/my-custom-package-2/actions/runs/8501373196/job/23284216459#step:4:3)da4-0cc2-41aa-85af-d5809da5800c. No packages exist with this id in source(s): nuget.org [/home/runner/work/my-custom-package-2/my-custom-package-2/MySecondCustomPackage.sln]
  Failed to restore /home/runner/work/my-custom-package-2/my-custom-package-2/MySecondCustomPackage.csproj (in 2[7](https://github.com/ultimattebr/my-custom-package-2/actions/runs/8501373196/job/23284216459#step:4:8)9 ms).

Build FAILED.
```

Falhou porque a máquina criada não possui autorização no GitHub

# Publicando pacotes com dependências privadas

Add :
```
...
    - name: Add GitHub Packages Source
      run: dotnet nuget add source https://nuget.pkg.github.com/marcelobarbieri/index.json -n github -u marcelobarbieri -p ${{ secrets.GITHUB_TOKEN }} --store-password-in-clear-text
..
```

main.yml (final):

```yml
name: Build and deploy

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@main

    - name: Set up .NET Core
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: '6.0.x'    

    - name: Add Source      
      run: dotnet nuget add source --username marcelobarbieri --password *** --store-password-in-clear-text  --name github  https://nuget.pkg.github.com/ultimattebr/index.json

    - name: Build with dotnet
      run: dotnet build --configuration Release

    - name: Create the Package
      run: dotnet pack --configuration Release

    - name: Publish
      run: dotnet nuget push "bin/Release/*.nupkg" --api-key ${{ secrets.GITHUB_TOKEN }} --source https://nuget.pkg.github.com/ultimattebr/index.json
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

```
> git add --all
> git commit -m "Commit"
> git push -u origin main
```