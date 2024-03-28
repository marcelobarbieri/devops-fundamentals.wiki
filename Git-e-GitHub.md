# Apresentação

O que você vai aprender?
- Git
- Versionamento de Código
- GitHub
- DevOps
- Cloud Computing
- Microsoft Azure

> Deployment de uma aplicação completa, totalmente automatizado

# O que é DevOps

**DevOps** (Developer and Operations) é uma cultura

# Terminal e Git

Ferramentas:
- https://ohmyposh.dev/
- https://git-scm.com/

> SCM - Source Control Manager

```
git --version
git version 2.44.0.windows.1
```

# Um overview sobre o GitHub

http://github.com/

https://cli.github.com/

```
gh --version

gh version 2.46.0 (2024-03-20)
https://github.com/cli/cli/releases/tag/v2.46.0
```

# Entendendo os repositórios
# Criando seu primeiro repositório
# Entendendo as opções do repositório

- Unwatch - Notificações
- Fork - Cópia do Projeto

# Explorando as opções do repositório

- Code
- Issues
- Pull requests
- Actions
- Projects
- Wiki
- Security
- Insights
- Settings

Separar código de tarefas administrativas:
- GitHub
- Asana

Utilizar ferramenta externa para gerenciamento do projeto

# Criando issues
# Criando projetos no GitHub

Repositório N:N Projetos

Board:
- Backlog
- ToDo
- Doing
- QA
- Done

# Issues e projects
# Milestones
# Wiki
# Configurações

- Discussões

# Fazendo um fork

Cópia do código do projeto

Exemplo: https://github.com/andrebaltieri/Flunt

# Clonando o repositório

Verificar a autenticação com o GitHub:

```
> gh --version

gh version 2.46.0 (2024-03-20)
https://github.com/cli/cli/releases/tag/v2.46.0
```

```
> gh auth login

? What account do you want to log into?  [Use arrows to move, type to filter]
> GitHub.com
  GitHub Enterprise Server

? What is your preferred protocol for Git operations on this host?  [Use arrows to move, type to filter]
> HTTPS
  SSH

? Authenticate Git with your GitHub credentials? (Y/n)

? How would you like to authenticate GitHub CLI?  [Use arrows to move, type to filter]
> Login with a web browser
  Paste an authentication token

! First copy your one-time code: ****-****
Press Enter to open github.com in your browser...

✓ Authentication complete.
- gh config set -h github.com git_protocol https
✓ Configured git protocol
✓ Logged in as marcelobarbieri
```

```
> cd c:\dev\
> git clone <url.git> <diretorio>
```

```
> git clone https://github.com/marcelobarbieri/meu-primeiro-repo
> ls
meu-primeiro-repo
```

```
> git clone https://github.com/marcelobarbieri/meu-primeiro-repo MeuPrimeiroRepo
> ls
MeuPrimeiroRepo
```

https://desktop.github.com/

# Inicializando um repositório localmente

## Criar um novo repositório no GitHub

```
> cd c:\dev\
> git clone <url.git>

Cloning into '<repo name>'...
warning: You appear to have cloned an empty repository.
```

```
> cd .\<repo-name>\
> ls
```

## Repositório local já existente

```
> cd c:\dev\
> git init
Initialized empty Git repository in c:\dev\.git\
```

# Configurações Globais

Branch 'master' switched to 'main'

```
> git config --global init.defaultBranch main
> git config --global user.name "<nome>"
> git config --global user.email "<e-mail>"
```
```
> cd c:\dev\
> git init 
(Branch main)
```

# Adicionando arquivo

```
> cd c:\dev\
> mkdir MeuPrimeiroRepo
> cd MeuPrimeiroRepo
> git init
(main) > echo "# meu repo" >> README.md
(main) +1 > 
```

Edit README.md:
```
# Título do repositório
Descrição do repositório
```

```
(main) +1 > git status

On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

```
(main) +1 > git add README.md
(main) +1 > git status

On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md
```
