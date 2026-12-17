# 🐳₊˚⊹ Aula 02 - Como o Docker funciona?

## 1. O que é Docker Engine?

O **Docker Engine** é a tecnologia responsável por construir e executar containers, além de gerenciar recursos como imagens, redes e volumes.

Ele utiliza uma arquitetura cliente-servidor (*client-server*), na qual diferentes componentes trabalham juntos para receber solicitações, processar comandos e executar operações relacionadas aos containers.

Seus principais componentes são:

- **Docker Client:** interface utilizada pelo usuário para interagir com o Docker.
- **Docker Daemon:** serviço responsável por gerenciar os recursos e executar as operações solicitadas.
- **Docker API:** interface que permite a comunicação entre o Client e o Daemon.

Essa arquitetura permite que o usuário interaja com o Docker por meio de comandos, enquanto os componentes internos realizam as operações solicitadas.

## 2. Componentes principais

### 2.1. Docker Client

O **Docker Client** é a interface utilizada para interagir com o Docker por meio de comandos.

Quando abrimos o PowerShell e digitamos um comando, como:

```bash
docker run hello-world
```

Estamos utilizando o Docker Client.

Ele recebe os comandos digitados pelo usuário e envia as solicitações ao Docker Daemon por meio da Docker API.

O Client não executa diretamente as operações solicitadas. Sua função é permitir a comunicação com o serviço responsável pelo gerenciamento do Docker.

Além do terminal, existem outras ferramentas que podem atuar como clientes e se comunicar com o Docker Engine.

### 2.2. Docker Daemon

O **Docker Daemon** é o serviço responsável por processar as solicitações recebidas e executar as operações relacionadas ao Docker.

Seu processo principal é chamado `dockerd` e funciona em segundo plano.

Ele gerencia diferentes recursos, como:

- **Containers:** criação, execução, interrupção e remoção.
- **Imagens:** armazenamento e gerenciamento das imagens.
- **Redes:** comunicação entre containers.
- **Volumes:** armazenamento persistente de dados.

Por exemplo, quando solicitamos a criação de um container, o Daemon recebe a solicitação e realiza as operações necessárias para disponibilizá-lo.

O Daemon também pode se comunicar com outros serviços, como repositórios de imagens, para obter os recursos necessários à execução de uma aplicação.

### 2.3. Docker API

A **Docker API** é a interface utilizada para estabelecer a comunicação entre o Docker Client e o Docker Daemon.

Ela disponibiliza operações que permitem consultar e gerenciar os recursos do Docker.

Quando digitamos um comando no terminal, o Client transforma essa solicitação em uma requisição que pode ser interpretada pelo Daemon.

A comunicação normalmente acontece por meio de uma API HTTP, utilizando um socket local ou outro mecanismo de conexão configurado.

A API também permite que outras ferramentas e aplicações interajam com o Docker sem precisar utilizar diretamente o terminal.

## 3. Como os componentes trabalham juntos?

Os três componentes trabalham de maneira integrada para executar as operações solicitadas pelo usuário.

### 3.1. Fluxo de execução

O fluxo básico de comunicação acontece da seguinte maneira:

1. **Solicitação:** o usuário digita um comando no Docker Client.
2. **Comunicação:** o Client envia a solicitação por meio da Docker API.
3. **Processamento:** o Docker Daemon recebe e interpreta a solicitação.
4. **Execução:** o Daemon realiza a operação solicitada, como criar um container ou consultar uma imagem.
5. **Resposta:** o resultado da operação é retornado ao Client.
6. **Exibição:** o Client apresenta o resultado no terminal.

### 3.2. Exemplo prático: executando um container

Considere o comando:

```bash
docker run hello-world
```

Nesse caso, o processo acontece da seguinte maneira:

**1. Docker Client**

Recebe o comando digitado no terminal e envia a solicitação ao Daemon.

**2. Docker API**

Permite que o Client encaminhe a solicitação ao serviço responsável pelo gerenciamento do Docker.

**3. Docker Daemon**

Verifica se a imagem `hello-world` está disponível localmente.

Caso não esteja, obtém a imagem do repositório configurado. Em seguida, cria e inicia o container.

**4. Resultado**

O programa dentro do container é executado, exibe a mensagem `Hello from Docker!` e encerra sua execução.

O resultado é apresentado ao usuário no terminal.

### 3.3. Representação da arquitetura

```text
+-----------------------------+
|           Usuário           |
+-----------------------------+
              |
              v
+-----------------------------+
|        Docker Client        |
|         (docker CLI)        |
+-----------------------------+
              |
              v
+-----------------------------+
|          Docker API         |
+-----------------------------+
              |
              v
+-----------------------------+
|        Docker Daemon        |
|          (dockerd)          |
+-----------------------------+
              |
       +------+------+ 
       |      |      |
       v      v      v
   Imagens Containers Redes
              |
              v
           Volumes
```

Essa representação simplifica o funcionamento interno. O ponto principal é compreender que o Client recebe os comandos, a API permite a comunicação e o Daemon executa as operações.

## 4. Docker Engine x Docker Desktop

Embora estejam relacionados, **Docker Engine e Docker Desktop não são a mesma coisa**.

### 4.1. Docker Engine

O Docker Engine é a tecnologia responsável por construir e executar containers, além de gerenciar imagens, redes e volumes.

Ele contém os componentes necessários para receber solicitações, gerenciar recursos e executar as operações do Docker.

### 4.2. Docker Desktop

O **Docker Desktop** é uma aplicação que facilita a instalação, configuração e utilização do Docker em sistemas como Windows e macOS.

Ele oferece:

- Interface gráfica para visualizar e gerenciar containers.
- Gerenciamento de imagens, volumes e redes.
- Integração com ambientes Linux no Windows.
- Configurações relacionadas aos recursos disponíveis para o Docker.
- Componentes necessários para executar o ambiente Docker.

Também é possível utilizar o Docker diretamente pelo terminal, executando comandos pelo PowerShell ou por outros terminais compatíveis.

### 4.3. Comparação

| Característica | Docker Engine | Docker Desktop |
|---|---|---|
| Função | Tecnologia responsável pela execução e pelo gerenciamento dos containers. | Aplicação que facilita a instalação e a utilização do Docker. |
| Componentes | Possui componentes como Client, Daemon e API. | Integra e disponibiliza o ambiente Docker em sistemas compatíveis. |
| Gerenciamento | Gerencia imagens, containers, redes e volumes. | Oferece interface gráfica e ferramentas de gerenciamento. |
| Interface gráfica | Não depende de uma interface gráfica. | Disponibiliza uma interface gráfica. |

Portanto, o Docker Desktop não substitui o conceito de Docker Engine. Ele facilita a instalação, a configuração e a utilização do ambiente Docker.

## 5. Docker no Windows e WSL 2

O **WSL 2 (Windows Subsystem for Linux 2)** é um recurso do Windows que permite executar um ambiente Linux por meio de uma máquina virtual leve, integrada ao sistema operacional.

Ele possibilita utilizar ferramentas e aplicações desenvolvidas para Linux sem precisar substituir o Windows como sistema operacional principal.

### 5.1. Por que o Docker utiliza o WSL 2?

Containers Linux precisam de um kernel Linux para funcionar.

Como o Windows possui um kernel diferente, o Docker Desktop pode utilizar o WSL 2 como backend para disponibilizar o ambiente necessário à execução desses containers.

Dessa forma, é possível executar containers Linux no Windows sem precisar instalar e gerenciar manualmente uma máquina virtual Linux tradicional.

### 5.2. Como funciona essa integração?

No ambiente Windows, a estrutura pode ser representada assim:

```text
+----------------------------------+
|             Windows              |
|                                  |
|  +----------------------------+  |
|  |       Docker Desktop       |  |
|  +----------------------------+  |
|               |                  |
|               v                  |
|  +----------------------------+  |
|  |           WSL 2            |  |
|  |                            |  |
|  |     Ambiente Linux         |  |
|  |                            |  |
|  |     Docker Engine          |  |
|  |        (dockerd)           |  |
|  +----------------------------+  |
|               |                  |
|               v                  |
|  +----------------------------+  |
|  |          Containers        |  |
|  |                            |  |
|  |   Nginx, MySQL, Python...  |  |
|  +----------------------------+  |
+----------------------------------+
```

Essa representação é simplificada, mas demonstra a relação entre os componentes.

- **Windows:** sistema operacional principal.
- **Docker Desktop:** gerencia e integra o ambiente Docker.
- **WSL 2:** fornece o kernel Linux necessário para executar containers Linux.
- **Docker Engine:** gerencia e executa os containers.
- **Containers:** ambientes isolados onde as aplicações são executadas.

O Docker Desktop também permite integrar distribuições Linux instaladas no WSL 2, possibilitando utilizar ferramentas de desenvolvimento diretamente nesses ambientes.

### 5.3. Containers Linux x Windows

O Docker também permite trabalhar com containers Windows, mas eles possuem requisitos e funcionamento diferentes dos containers Linux.

A escolha depende do sistema operacional e da aplicação que será executada.

No ambiente de estudos com Docker Desktop e WSL 2, o foco está principalmente na execução de containers Linux.

## 6. Prática: comandos utilizados

Durante a aula, foram utilizados comandos para visualizar e gerenciar containers e imagens.

### 6.1. Listando containers em execução

```bash
docker ps
```

Lista apenas os containers que estão em execução no momento.

### 6.2. Listando todos os containers

```bash
docker ps -a
```

Lista todos os containers existentes, independentemente de seu estado.

Isso inclui containers em execução, encerrados ou parados.

### 6.3. Executando um container

```bash
docker run hello-world
```

Cria e executa um novo container a partir da imagem `hello-world`.

Cada execução desse comando cria um novo container, mesmo quando a imagem já está disponível localmente.

### 6.4. Removendo um container

```bash
docker rm NOME_OU_ID
```

Remove um container que não esteja em execução.

O nome ou ID pode ser obtido por meio do comando `docker ps -a`.

### 6.5. Listando imagens

```bash
docker images
```

Lista as imagens armazenadas localmente, apresentando informações como nome, tag, identificador e tamanho.

## 7. Observações da prática

Durante os testes realizados, foi possível observar alguns comportamentos importantes:

- O comando `docker ps` não exibiu containers porque não havia nenhum em execução naquele momento.
- O comando `docker ps -a` mostrou os containers criados anteriormente, mesmo após o encerramento.
- Executar `docker run hello-world` novamente criou um novo container utilizando a mesma imagem.
- O status `Exited (0)` indicou que o container encerrou sua execução com sucesso.
- Ao remover um container com `docker rm`, a imagem utilizada continuou armazenada no computador.

### 7.1. O que significa Exited (0)?

O estado `Exited` indica que o container encerrou sua execução.

O número entre parênteses representa o código de saída do processo principal do container.

O código `0` indica que o processo terminou sem erros.

Isso é esperado em aplicações que executam uma tarefa, apresentam um resultado e encerram sua execução, como acontece com a imagem `hello-world`.

### 7.2. Diferença entre imagens e containers

É importante compreender que imagens e containers possuem funções e ciclos de vida diferentes.

| Imagem | Container |
|---|---|
| É um modelo utilizado para criar containers. | É uma instância executável de uma imagem. |
| Não representa uma aplicação em execução. | É onde a aplicação é executada. |
| Pode ser utilizada para criar vários containers. | Pode ser iniciado, parado e removido. |
| É armazenada localmente ou em registros. | Possui seu próprio estado e ciclo de vida. |

Remover um container não significa remover a imagem utilizada para criá-lo.

## 8. Boas práticas e pontos de atenção

Ao trabalhar com Docker, é importante compreender algumas características do seu funcionamento:

- **Diferenciar imagens e containers:** são recursos distintos e possuem ciclos de vida independentes.
- **Entender o papel de cada componente:** Client, Daemon e API possuem responsabilidades diferentes.
- **Verificar o estado dos containers:** utilizar `docker ps` e `docker ps -a` para acompanhar sua execução.
- **Remover recursos desnecessários:** containers encerrados podem ser removidos quando não forem mais necessários.
- **Compreender o ambiente de execução:** no Windows, é importante entender a integração entre Docker Desktop e WSL 2.
- **Não confundir Docker Desktop com Docker Engine:** o Desktop facilita a utilização, enquanto o Engine é responsável pelo gerenciamento e execução dos containers.

## 9. Conclusão

O funcionamento do Docker depende da integração entre diferentes componentes que trabalham juntos para receber comandos, processar solicitações e executar aplicações em containers.

Nesta aula, conhecemos o Docker Engine, o Docker Client, o Docker Daemon e a Docker API, compreendendo como acontece a comunicação entre eles.

Também estudamos as diferenças entre Docker Engine e Docker Desktop e entendemos como o WSL 2 permite executar containers Linux no Windows.

Por fim, utilizamos comandos para listar, executar e remover containers, além de consultar as imagens armazenadas localmente.

Compreender esses conceitos é fundamental para avançar no gerenciamento de containers e na utilização do Docker em projetos de desenvolvimento.