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


