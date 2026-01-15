# projeto-colaborativo

Este repositório foi criado para simular um fluxo básico de colaboração utilizando Git e GitHub.

## Etapas realizadas

### 1. Criação do repositório no GitHub
O repositório foi criado diretamente na plataforma GitHub, com o nome `projeto-colaborativo`, já contendo um arquivo README.md inicial, que será utilizado para documentar todo o processo da atividade.
![print](prints/repositorio.png)

### 2. Clone do repositório
Após a criação do repositório remoto, foi realizado o clone do projeto para a máquina local utilizando o comando `git clone`.
![print](prints/git-clone.png)

### 3. Criação da branch
Com o repositório clonado, foi criada uma nova branch chamada `feature-nova-tarefa` utilizando o comando `git checkout -b`.
![print](prints/branch.png)

### 4. Commit das alterações
As alterações realizadas no arquivo `tarefas.txt` foram versionadas utilizando o comando `git commit`.
![print](prints/commit.png)

### 5. Push da branch
Após a criação dos commits, a branch `feature-nova-tarefa` foi enviada para o repositório remoto no GitHub por meio do comando `git push`.
![print](prints/push.png)

### 6. Pull Request
Com a branch enviada ao repositório remoto, foi aberto um Pull Request solicitando a integração da branch `feature-nova-tarefa` à branch principal (`main`).
![print](prints/pull-request.png)
