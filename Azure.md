# Introdução

Publicar API
- Azure
- Google
- AWS

# IP e DNS

localhost | 127.0.0.1

What Is My IP?

# Hospedagem e Microsoft Azure

Pesquisar por **azure conta gratuita**

Início gratuito

http://portal.azure.com/

# Conhecendo o Portal

Nuvem *versus* Hospedagem (nuvem possui muito mais recursos)

> Atenção aos **Subscriptions** para avaliar as assinaturas e os custos envolvidos (pode-se definir o limite de gastos com **Spending Limit**).

# Resource Groups

Criação de uma *rede* para hospedagem (i.e., API, banco de dados, armazenamento etc) (benefício de uma latência menor etc)

Criar um **Resource Group**:
- Subscription
- Resource group: devops-blog
- Region: (South America) Brazil South

- Buttons: 
  - Next: Tags >
  - Next: Review + Create >
  - Create

# PAAS, IAAS e FAAS

- AppServices (SAAS) ***
- Virtual machines (IAAS) evitar por causa de gerenciamento de infra
- Function App (FAAS)

# Criando um App Service

Project Details
- Subscription
- Resource Group

Instance Details
- Name: barbieri-devops-blog
- Publish: Code
- Runtime stack: .NET 6 (LTS)
- Operation System: Linux
- Region: Brazil South

Pricing plans
- Linux Plan (Brazil South): devops-blog-app-service-plan
- Pricing plan: Free F1

# Service Plan e App Services

Zone redundancy
- Disabled

Buttons:
- Review + create
- Create

# Configurando o App Service

Configuration
- HTTP version 2.0

Save

# Escalonamento Vertical e Horizontal

**App Service**

- Scale up (App Service plan) Vertical (Recursos de Máquina)
  - Change Service Plan to B1
  - Button: Select

- Scale out (App Service plan) Horizontal (Quantidade de Máquinas)

> Começar com máquinas com poucos recursos que possibilitem o escalonamento horizontal

# Escala Manual

- Scale out
  - Instance count (until 3) Horizontal

As máquinas sobem limpas (vazias):
- sem memória 
- sem armazenamento

A aplicação não deve ficar autenticada em sessão

# Escala Automática

Scale up
- Auto Scale: Manual  (Dev/Test)
  - Tiers Free and Basics
- Auto Scale: Rules, Elastic (Production)
  - Tiers Premium and Standard
  - Select Standard S1 to 

Scale out
- Options
  - Manual scale
  - Custom autoscale
- Instance count (until 10) Horizontal
- Custom autoscale
  - Setting name: devops-blog-app-service-plan-autoscale
  - Resource group: devops-blog  
  - Instance count: 1
  - Scale Condition
    - Default
      - Profile: Auto created default scale condition
      - Scale mode: Scale based on a metric
      - Instance limits
        - Minimum: 1
        - Maximum: 1
        - Default: 1
    - (+) Add a scale condition
      - Profile: Black Friday Scale
      - Scale mode: Scale based on a metric
      - Rules
        - (+) Add Rule
         - Scale rule
           - Metric source
           - Resource Type
           - Resource
           - Criteria
             - Metric namespace
             - Metric name
             - Operator
             - Metric threshold to trigger scale action
             - Duration
             - Time grain
             - Time graind statistic
             - Time aggregation
           - Action
             - Operation
             - Cool down
             - Instance count
Time aggregation: Average
           - 

      - Instance limits
        - Minimum: 1
        - Maximum: 1
        - Default: 1
      - Timezone: UTC 0
      - Start date
      - End date

> Return to Free F1 Dev/Test

# Criando um repositório para publicar a API

> GitHub: devops-blog

```
> cd c:\Dev\
> git clone https://github.com/marcelobarbieri/devops-blog.git
> cd .\devops-blog\
> dotnet new web -f net6.0

The template "ASP.NET Core Empty" was created successfully.

Processing post-creation actions...
Restoring C:\Dev\devops-blog\devops-blog.csproj:
Restore complete (0.7s)

Build succeeded in 2.5s
Restore succeeded.

> dotnet watch run

dotnet watch 🔥 Hot reload enabled. For a list of supported edits, see https://aka.ms/dotnet/hot-reload.
  💡 Press "Ctrl + R" to restart.
dotnet watch 🔧 Building...
Restore complete (0.2s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  devops-blog succeeded (8.1s) → bin\Debug\net6.0\devops-blog.dll

Build succeeded in 8.6s
dotnet watch 🚀 Started
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:7026
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5157
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: C:\Dev\devops-blog\
```

https://localhost:7026/

```
Hello World!
```

```
> dotnet new ignore
> git add --all
> git commit -m "Finalizada a API"
> git push -u origin main
```

# Publicando a API

> Começar pelo Azure

- Resource Groups
  - Deployment
    - Deployment Center
      - Source: Continuous Deployment (CI/CD) GitHub
      - GitHub: Signed in as
      - Organization:
      - Repository:
      - Branch: main
      - Preview File

```yml
# Docs for the Azure Web Apps Deploy action: https://github.com/Azure/webapps-deploy
# More GitHub Actions for Azure: https://github.com/Azure/actions

name: Build and deploy ASP.Net Core app to Azure Web App - barbieri-devops-blog

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up .NET Core
        uses: actions/setup-dotnet@v1
        with:
          dotnet-version: '6.0.x'
          include-prerelease: true

      - name: Build with dotnet
        run: dotnet build --configuration Release

      - name: dotnet publish
        run: dotnet publish -c Release -o ${{env.DOTNET_ROOT}}/myapp

      - name: Upload artifact for deployment job
        uses: actions/upload-artifact@v3
        with:
          name: .net-app
          path: ${{env.DOTNET_ROOT}}/myapp

  deploy:
    runs-on: ubuntu-latest
    needs: build
    environment:
      name: 'production'
      url: ${{ steps.deploy-to-webapp.outputs.webapp-url }}
    permissions:
      id-token: write #This is required for requesting the JWT

    steps:
      - name: Download artifact from build job
        uses: actions/download-artifact@v3
        with:
          name: .net-app
      
      - name: Login to Azure
        uses: azure/login@v1
        with:
          client-id: ${{ secrets.__clientidsecretname__ }}
          tenant-id: ${{ secrets.__tenantidsecretname__ }}
          subscription-id: ${{ secrets.__subscriptionidsecretname__ }}

      - name: Deploy to Azure Web App
        id: deploy-to-webapp
        uses: azure/webapps-deploy@v2
        with:
          app-name: 'barbieri-devops-blog'
          slot-name: 'production'
          package: .
```

- Save

> O workflow é criado no GitHub

> A Action é criada e executada

https://barbieri-devops-blog.azurewebsites.net

```
Hello World!
```

# Entendendo o processo de deployment

```
> git pull
> code .
```

Inspecionando **.github\workflows\*.yml** é possível observar a existencia de **secrets** criados no GitHub

Qualquer alteração na aplicação será feito o build e deploy no Azure.

```
> git add --all
> git commit -m "Commit"
> git push -u origin main
```

![](https://github.com/marcelobarbieri/devops-fundamentals/blob/main/Assets/Images/image002.png)

https://barbieri-devops-blog.azurewebsites.net

![](https://github.com/marcelobarbieri/devops-fundamentals/blob/main/Assets/Images/image003.png)

# Adicionando Domínios Personalizados

Registro DNS

- Scale up to B1 to get Custom domains
- Custom domains
  - Add custom domain
    - Domain provider: All other domain services
    - Domain: 
    - Hostname record type: A record
    - DNS propagation
      - Hostname availability
      - Domain ownershipe
        - TXT asuid
        - A @

Update DNS record

http://dnschecker.org

# Certificados Digitais e SSL

At **Custom Domains** on **App Service** view that **SSL State** is **Not Secure**.

Get a Domain Certificate SSL

- https://letsencrypt.org/pt-br (free), or
- Buy App Service domain
    
# Comprando um certificado digital pelo Azure

- Create App Service certificate 
  - Standard (one domain) 69,99 USD/year
  - Wildcard (subdomains) 299,99 USD/year

- Upload
  - Private Key Certificates (*.pfx)
  - Public Key Certificates (*.cer)

# Verificando o Certificado Digital

- App Service Certificate
  - Step 1: Store (Configured required Key Vault store)
    - Key Vault Configuration
      - Key Vault: Select from Key Vault
        - Subscription: 
        - Key vault
          - Create a key vault
            - Subscription:
            - Resource group:
            - Key vault name: devops-blog-keyvault
            - Region: South Brazio
            - Pricing tier: Standard
  - Step 2: Verify (Perform required domain verification)
    - Add/edit a TXT record with name @ and value
    - Create an HTML file named: godaddy.html at **/wwwroot/.well-known/pki-validation** with content
    - Add **app.UseStaticFiles()** to Program.cs

```
dotnet watch run
```

http://localhost:1799.well-known/pki-validation/godaddy.html

```
> git add --all
> git commit -m "Certificate Verification"
> git push -u origin main
```

- Actions
- Key vaults

# Testando o HTTPS SSL

- Step 1: Store
- Step 2: Verify
- Step 3: Assign

AppService
- TLS/SSL settings
  - Add TLS/SSL Binding
    - Custom domain
    - Upload PFX Certificate/ Import App Service Certificate
    - Private Certificate Thumbprint: choose certificate
    - TLS/SSL Type: SNI SSL
- Settings
  - Configuration
    - HTTPS Only: On

https://<dominio>

# Entendendo o AppSettings

> Application Settings

AppSettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection":"VALOR LOCAL"
  },
  "Secrets":{
    "JwtTokenSecret":"JWT TOKEN LOCAL",
    "ApiKey":"API KEY LOCAL",
    "PrivateKey":"PRIVATE KEY LOCAL"
  },
...
```

Program.cs
```csharp
...

var connectionString = app.Configuration.GetConnectionString("DefaultConnection");

var secrets = new Secrets();
app.Configuration.GetSection("Secrets").Bind(secrets);

...

app.MapGet("/", () => new {
    ConnectionString = connectionString,
    Secrets = secrets
});

...

public class Secrets
{
    public string JwtTokenSecret { get; set; } = string.Empty;
    public string ApiKey { get; set; } = string.Empty;
    public string PrivateKey {get; set; } = string.Empty;
}
```

```
> dotnet watch run
```

http://localhost:1799/

```json
{ "connectionStrings": "VALOR LOCAL", "Secrets":{ "jwtTokenSecret":"JWT TOKEN LOCAL", "apiKey":"API KEY LOCAL", "privateKey":"PRIVATE KEY LOCAL" }}
```

```
git add --all
git commit -m "AppSettings"
git push -u origin main
```

# Entendendo as confirmações de produção

- Action

- Postman
  
GET https://<dominio>

Response Body:

```json
{ 
    "connectionStrings": "VALOR LOCAL", 
    "secrets": { 
        "jwtTokenSecret":"JWT TOKEN LOCAL", 
        "apiKey":"API KEY LOCAL", 
        "privateKey":"PRIVATE KEY LOCAL" 
    }
}
```

AppServices by environment (test/qa/production)

# Trabalhando com ConnectionStrings no Azure

AppService
- Settings
  - Configuration
    - Application Settings
    - Connection Strings
      - + New connection string
        - Name: DefaultConnection
        - Value: CONNECTION STRING QUE ESTÁ NO AZURE 
        - Type: SQLServer
        - Deployment slot setting: No

> Any changes to applications settings and connection strings will restart your application

- Postman
  
GET https://<dominio>

Response Body:

```json
{ 
    "connectionStrings": "CONNECTION STRING QUE ESTÁ NO AZURE ", 
    "secrets": { 
        "jwtTokenSecret":"JWT TOKEN LOCAL", 
        "apiKey":"API KEY LOCAL", 
        "privateKey":"PRIVATE KEY LOCAL" 
    }
}
```

# Application Settings no Azure

appsettings.json:

```json
  "ApiUrl":"http://barbieri.dev/localhost",
  "Secrets":{
    "JwtTokenSecret":"JWT TOKEN LOCAL",
    "ApiKey":"API KEY LOCAL",
    "PrivateKey":"PRIVATE KEY LOCAL"
  }
```

Program.cs:

```c#
var secrets = new Secrets();
app.Configuration.GetSection("Secrets").Bind(secrets);

app.MapGet("/", () => new {
    ...
    apiUrl = app.Configuration.GetValue<string>("ApiUrl")
});
```

```ps
> dotnet watch run

dotnet watch 🔥 Hot reload enabled. For a list of supported edits, see https://aka.ms/dotnet/hot-reload.
  💡 Press "Ctrl + R" to restart.
dotnet watch 🔧 Building...
Restauração concluída (0,4s)
Você está usando uma versão de visualização do .NET. Veja: https://aka.ms/dotnet-support-policy
  devops-blog êxito (2,3s) → bin\Debug\net6.0\devops-blog.dll

Construir êxito em 2,8s
dotnet watch 🚀 Started
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:7026
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5157
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Development
info: Microsoft.Hosting.Lifetime[0]
      Content root path: C:\Dev\devops-blog\
```

https://[localhost:7026](https://localhost:7026/)/

```json
{
    "connectionString": "VALOR LOCAL",
    "secrets": {
        "jwtTokenSecret": "JWT TOKEN LOCAL",
        "apiKey": "API KEY LOCAL",
        "privateKey": "PRIVATE KEY LOCAL"
    },
    "apiUrl": "http://barbieri.dev/localhost"
}
```

```
git add --all
git commit -m "Alterando o valor da configuração"
git push -u origin main
```

- GitHub Actions

- Portal Azure
  - App Services
  - Settings
  - Configurations
    - + New application settings 
      - Add/Edit application settings
        - Name: ApiUrl
        - Value: https://barbieri.dev/azure
    - + New application settings
      - Add/Edit application settings
        - Name: Secrets__JwtTokenSecret
        - Value: JWT TOKEN AZURE
    - Save Changes
    - Continue
> Os demais secrets não serão adicionados para mostrar que os valores existentes no **appsettings.json** serão mantidos.

- Postman
  
GET https://<dominio>

Response Body:

```json
{ 
    "connectionStrings": "CONNECTION STRING QUE ESTÁ NO AZURE", 
    "secrets": { 
        "jwtTokenSecret":"JWT TOKEN AZURE", 
        "apiKey":"API KEY LOCAL", 
        "privateKey":"PRIVATE KEY LOCAL" 
    },
    "apiUrl":"https://barbieri.dev/azure"
}
```

# Criando um Storage Account

- Services
  - Storage Accounts
    - Create
      - Subscription
      - Resource Group
      - Storage Account Name
      - Region: (South America) Brazil South
      - Performance: Standard
      - Redundancy: Locally-redundante storage (LRS)
      - Review + create
      - Create

# Azure Storage Explorer

- Security + networking
  - Access keys

> Gerenciamento de Armazenamento em Nuvem ([Azure Storage Explorer](https://azure.microsoft.com/pt-br/products/storage/storage-explorer/))

Azure Storage Explorer:
  - File Shared
  - Queues
  - Tables

# Storage Containers

- Data Storage
  - Containers
    - Container
      - Name: user-images
      - Public Access Level: Container (anonymous read access for containers and blobs)
    - Create

Azure Storage Explorer:

- Storage Accounts
  - Blob Containers
    - user-images



