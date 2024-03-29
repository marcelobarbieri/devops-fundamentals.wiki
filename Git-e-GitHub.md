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

# Utilizando o comando Git Push

```
(main) +1 > git commit -m "Adicionado README do repositório"

[main (root-commit) eff6b60] Adicionado README do reposit├│rio
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md
```

```
(main) > git status

On branch main
nothing to commit, working tree clean
```

```
(main) > git push

fatal: No configured push destination.
Either specify the URL from the command-line or configure a remote repository using

    git remote add <name> <url>

and then push using the remote name

    git push <name>
```

```
(main) > git remote add origin https://github.com/marcelobarbieri/MeuPrimeiroRepo.git
```

```
(main) > git push

fatal: The current branch main has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin main

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```

```
(main) > git push -u origin main

Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 302 bytes | 151.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/marcelobarbieri/MeuPrimeiroRepo.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

# Adicionando múltiplos arquivos

```
> cd c:\dev\
> git clone https://github.com/marcelobarbieri/OutroRepo.git

Cloning into 'OutroRepo'...
warning: You appear to have cloned an empty repository.
```

```
> cd .\Outro Repo\
(main) > echo "# Meu Primeiro README" >> README.md
(main) + 1 > git status

On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
```

```
(main) +1 > dotnet new console

The template "Console App" was created successfully.

Processing post-creation actions...
Restoring C:\dev\OutroRepo\OutroRepo.csproj:
Restore complete (0.4s)

Build succeeded in 1.3s
Restore succeeded.
```

```
> git add --all
> git status 

On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   OutroRepo.csproj
        new file:   Program.cs
        new file:   README.md
        new file:   obj/OutroRepo.csproj.nuget.dgspec.json
        new file:   obj/OutroRepo.csproj.nuget.g.props
        new file:   obj/OutroRepo.csproj.nuget.g.targets
        new file:   obj/project.assets.json
        new file:   obj/project.nuget.cache
```

```
> git commit -m "Iniciado o projeto"

[main (root-commit) 46ccdae] Iniciado o Projeto
 8 files changed, 178 insertions(+)
 create mode 100644 OutroRepo.csproj
 create mode 100644 Program.cs
 create mode 100644 README.md
 create mode 100644 obj/OutroRepo.csproj.nuget.dgspec.json
 create mode 100644 obj/OutroRepo.csproj.nuget.g.props
 create mode 100644 obj/OutroRepo.csproj.nuget.g.targets
 create mode 100644 obj/project.assets.json
 create mode 100644 obj/project.nuget.cache
```

```
> git push -u origin main

Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 12 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (11/11), 2.59 KiB | 1.30 MiB/s, done.
Total 11 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/marcelobarbieri/OutroRepo.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```