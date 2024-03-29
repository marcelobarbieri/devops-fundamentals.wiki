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

# Utilizando o GitIgnore

```
> dotnet build

Restore complete (0.2s)
You are using a preview version of .NET. See: https://aka.ms/dotnet-support-policy
  OutroRepo succeeded (4.3s) → bin\Debug\net9.0\OutroRepo.dll

Build succeeded in 4.7s
```

```
> git add --all
> git status 

On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   bin/Debug/net9.0/OutroRepo.deps.json
        new file:   bin/Debug/net9.0/OutroRepo.dll
        new file:   bin/Debug/net9.0/OutroRepo.exe
        new file:   bin/Debug/net9.0/OutroRepo.pdb
        new file:   bin/Debug/net9.0/OutroRepo.runtimeconfig.json
        new file:   obj/Debug/net9.0/.NETCoreApp,Version=v9.0.AssemblyAttributes.cs
        new file:   obj/Debug/net9.0/OutroRepo.AssemblyInfo.cs
        new file:   obj/Debug/net9.0/OutroRepo.AssemblyInfoInputs.cache
        new file:   obj/Debug/net9.0/OutroRepo.GeneratedMSBuildEditorConfig.editorconfig
        new file:   obj/Debug/net9.0/OutroRepo.GlobalUsings.g.cs
        new file:   obj/Debug/net9.0/OutroRepo.assets.cache
        new file:   obj/Debug/net9.0/OutroRepo.csproj.CoreCompileInputs.cache
        new file:   obj/Debug/net9.0/OutroRepo.csproj.FileListAbsolute.txt
        new file:   obj/Debug/net9.0/OutroRepo.dll
        new file:   obj/Debug/net9.0/OutroRepo.genruntimeconfig.cache
        new file:   obj/Debug/net9.0/OutroRepo.pdb
        new file:   obj/Debug/net9.0/OutroRepo.sourcelink.json
        new file:   obj/Debug/net9.0/apphost.exe
        new file:   obj/Debug/net9.0/ref/OutroRepo.dll
        new file:   obj/Debug/net9.0/refint/OutroRepo.dll
```

```
> git commit -m "Jeito errado de comitar"

[main 6b35721] Jeito errado de comitar
 20 files changed, 101 insertions(+)
 create mode 100644 bin/Debug/net9.0/OutroRepo.deps.json
 create mode 100644 bin/Debug/net9.0/OutroRepo.dll
 create mode 100644 bin/Debug/net9.0/OutroRepo.exe
 create mode 100644 bin/Debug/net9.0/OutroRepo.pdb
 create mode 100644 bin/Debug/net9.0/OutroRepo.runtimeconfig.json
 create mode 100644 obj/Debug/net9.0/.NETCoreApp,Version=v9.0.AssemblyAttributes.cs
 create mode 100644 obj/Debug/net9.0/OutroRepo.AssemblyInfo.cs
 create mode 100644 obj/Debug/net9.0/OutroRepo.AssemblyInfoInputs.cache
 create mode 100644 obj/Debug/net9.0/OutroRepo.GeneratedMSBuildEditorConfig.editorconfig
 create mode 100644 obj/Debug/net9.0/OutroRepo.GlobalUsings.g.cs
 create mode 100644 obj/Debug/net9.0/OutroRepo.assets.cache
 create mode 100644 obj/Debug/net9.0/OutroRepo.csproj.CoreCompileInputs.cache
 create mode 100644 obj/Debug/net9.0/OutroRepo.csproj.FileListAbsolute.txt
 create mode 100644 obj/Debug/net9.0/OutroRepo.dll
 create mode 100644 obj/Debug/net9.0/OutroRepo.genruntimeconfig.cache
 create mode 100644 obj/Debug/net9.0/OutroRepo.pdb
 create mode 100644 obj/Debug/net9.0/OutroRepo.sourcelink.json
 create mode 100644 obj/Debug/net9.0/apphost.exe
 create mode 100644 obj/Debug/net9.0/ref/OutroRepo.dll
 create mode 100644 obj/Debug/net9.0/refint/OutroRepo.dll
```

```
> git push -u origin main

Enumerating objects: 27, done.
Counting objects: 100% (27/27), done.
Delta compression using up to 12 threads
Compressing objects: 100% (21/21), done.
Writing objects: 100% (25/25), 74.18 KiB | 6.74 MiB/s, done.
Total 25 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 2 local objects.
To https://github.com/marcelobarbieri/OutroRepo.git
   46ccdae..6b35721  main -> main
branch 'main' set up to track 'origin/main'.
```

```
> git new gitignore

The template "dotnet gitignore file" was created successfully.
```

```
> git add --all
> git commit -m "Adicionado gitignore"

[main 546e75a] Adicionado gitignore
 1 file changed, 484 insertions(+)
 create mode 100644 .gitignore
```

```
> git push -u origin main

Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 3.65 KiB | 3.65 MiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/marcelobarbieri/OutroRepo.git
   6b35721..546e75a  main -> main
branch 'main' set up to track 'origin/main'.
```

> Não retroativo

# Removendo arquivos do GitHub

```
> git pull

Already up to date.
```

Excluir os arquivos locais manualmente:

```
> ii .
```

```
> git status

On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    bin/Debug/net9.0/OutroRepo.deps.json
        deleted:    bin/Debug/net9.0/OutroRepo.dll
        deleted:    bin/Debug/net9.0/OutroRepo.exe
        deleted:    bin/Debug/net9.0/OutroRepo.pdb
        deleted:    bin/Debug/net9.0/OutroRepo.runtimeconfig.json
        deleted:    obj/Debug/net9.0/.NETCoreApp,Version=v9.0.AssemblyAttributes.cs
        deleted:    obj/Debug/net9.0/OutroRepo.AssemblyInfo.cs
        deleted:    obj/Debug/net9.0/OutroRepo.AssemblyInfoInputs.cache
        deleted:    obj/Debug/net9.0/OutroRepo.GeneratedMSBuildEditorConfig.editorconfig
        deleted:    obj/Debug/net9.0/OutroRepo.GlobalUsings.g.cs
        deleted:    obj/Debug/net9.0/OutroRepo.assets.cache
        deleted:    obj/Debug/net9.0/OutroRepo.csproj.CoreCompileInputs.cache
        deleted:    obj/Debug/net9.0/OutroRepo.csproj.FileListAbsolute.txt
        deleted:    obj/Debug/net9.0/OutroRepo.dll
        deleted:    obj/Debug/net9.0/OutroRepo.genruntimeconfig.cache
        deleted:    obj/Debug/net9.0/OutroRepo.pdb
        deleted:    obj/Debug/net9.0/OutroRepo.sourcelink.json
        deleted:    obj/Debug/net9.0/apphost.exe
        deleted:    obj/Debug/net9.0/ref/OutroRepo.dll
        deleted:    obj/Debug/net9.0/refint/OutroRepo.dll
        deleted:    obj/OutroRepo.csproj.nuget.dgspec.json
        deleted:    obj/OutroRepo.csproj.nuget.g.props
        deleted:    obj/OutroRepo.csproj.nuget.g.targets
        deleted:    obj/project.assets.json
        deleted:    obj/project.nuget.cache
```

```
> git add --all
> git commit -m "Removido bin e obj"

[main 9d9bf2e] Removido bin e obj
 25 files changed, 267 deletions(-)
 delete mode 100644 bin/Debug/net9.0/OutroRepo.deps.json
 delete mode 100644 bin/Debug/net9.0/OutroRepo.dll
 delete mode 100644 bin/Debug/net9.0/OutroRepo.exe
 delete mode 100644 bin/Debug/net9.0/OutroRepo.pdb
 delete mode 100644 bin/Debug/net9.0/OutroRepo.runtimeconfig.json
 delete mode 100644 obj/Debug/net9.0/.NETCoreApp,Version=v9.0.AssemblyAttributes.cs
 delete mode 100644 obj/Debug/net9.0/OutroRepo.AssemblyInfo.cs
 delete mode 100644 obj/Debug/net9.0/OutroRepo.AssemblyInfoInputs.cache
 delete mode 100644 obj/Debug/net9.0/OutroRepo.GeneratedMSBuildEditorConfig.editorconfig
 delete mode 100644 obj/Debug/net9.0/OutroRepo.GlobalUsings.g.cs
 delete mode 100644 obj/Debug/net9.0/OutroRepo.assets.cache
 delete mode 100644 obj/Debug/net9.0/OutroRepo.csproj.CoreCompileInputs.cache
 delete mode 100644 obj/Debug/net9.0/OutroRepo.csproj.FileListAbsolute.txt
 delete mode 100644 obj/Debug/net9.0/OutroRepo.dll
 delete mode 100644 obj/Debug/net9.0/OutroRepo.genruntimeconfig.cache
 delete mode 100644 obj/Debug/net9.0/OutroRepo.pdb
 delete mode 100644 obj/Debug/net9.0/OutroRepo.sourcelink.json
 delete mode 100644 obj/Debug/net9.0/apphost.exe
 delete mode 100644 obj/Debug/net9.0/ref/OutroRepo.dll
 delete mode 100644 obj/Debug/net9.0/refint/OutroRepo.dll
 delete mode 100644 obj/OutroRepo.csproj.nuget.dgspec.json
 delete mode 100644 obj/OutroRepo.csproj.nuget.g.props
 delete mode 100644 obj/OutroRepo.csproj.nuget.g.targets
 delete mode 100644 obj/project.assets.json
 delete mode 100644 obj/project.nuget.cache
```

```
> git push -u origin main

Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 236 bytes | 236.00 KiB/s, done.
Total 2 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/marcelobarbieri/OutroRepo.git
   546e75a..9d9bf2e  main -> main
branch 'main' set up to track 'origin/main'.
PS C:\dev\OutroRepo>
```

# Entendendo as Branchs

> Ramificação

> Estratégias de Branch

```
> git branch

* main
```

Trocar de branch:

```
> git checkout -b create-new-user
> git branch

* create-new-user
  main
```

Make a change in the file **Program.cs**

```
git status

On branch create-new-user
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   Program.cs

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        OutroRepo.sln

no changes added to commit (use "git add" and/or "git commit -a")
```

```
> git add --all
> git commit -m "Adicionado criação de usuário"

[create-new-user 8e6d7ae] Adicionado cria├º├úo de usu├írio
 2 files changed, 26 insertions(+)
 create mode 100644 OutroRepo.sln
```

```
> git push -u origin create-new-user

Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 12 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (4/4), 979 bytes | 489.00 KiB/s, done.
Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
remote:
remote: Create a pull request for 'create-new-user' on GitHub by visiting:
remote:      https://github.com/marcelobarbieri/OutroRepo/pull/new/create-new-user
remote:
To https://github.com/marcelobarbieri/OutroRepo.git
 * [new branch]      create-new-user -> create-new-user
branch 'create-new-user' set up to track 'origin/create-new-user'.
```

# Entendendo os Pull Requests

> GitHub

# Revisando os Pull Requests

Adicionar o revisor
Adicionar comentários
Conflito no merge request

Branchs:
- Dev
- QA
- Main

Pode-se criar branchs a partir de outras branchs com **git checkout -b <name>**

