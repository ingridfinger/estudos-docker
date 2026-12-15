# 🐳₊˚⊹ Aula 02 - Como o Docker funciona?

## 1. O que é Docker Engine?

O **Docker Engine** é a tecnologia responsável por construir e executar containers, além de gerenciar recursos como imagens, redes e volumes.

Ele funciona por meio de uma arquitetura cliente-servidor, na qual diferentes componentes trabalham juntos para receber solicitações, processar comandos e executar operações relacionadas aos containers.

Seus principais componentes são:

- **Docker Client:** interface utilizada pelo usuário para interagir com o Docker.
- **Docker Daemon:** serviço responsável por gerenciar os recursos e executar as operações solicitadas.
- **Docker API:** interface que permite a comunicação entre o Client e o Daemon.

Esses componentes formam a estrutura básica de funcionamento do Docker Engine.

## 2. Componentes principais

### 2.1. Docker Client

O **Docker Client** é a interface utilizada para interagir com o Docker por meio de comandos.

Quando abrimos o PowerShell e digitamos um comando, como:

```bash
docker run hello-world
```

Estamos utilizando o Docker Client.

Ele recebe os comandos digitados pelo usuário e envia as solicitações ao Docker Daemon por meio da Docker API.

O Client não executa diretamente as operações solicitadas. Ele funciona como intermediário entre o usuário e o Daemon.

### 2.2. Docker Daemon

O **Docker Daemon** é o serviço responsável por processar as solicitações recebidas e gerenciar os recursos do Docker.

Ele funciona em segundo plano e é responsável por operações como:

- Construir e gerenciar imagens;
- Criar, executar e remover containers;
- Gerenciar redes;
- Gerenciar volumes.

Por exemplo, quando solicitamos a criação de um container, o Daemon recebe a solicitação e realiza as operações necessárias para disponibilizar o ambiente.

### 2.3. Docker API

A **Docker API** é a interface utilizada para permitir a comunicação entre o Docker Client e o Docker Daemon.

Por meio dela, o Client envia solicitações e recebe respostas relacionadas às operações realizadas pelo Daemon.

Essa comunicação pode ocorrer por diferentes mecanismos, como sockets locais ou conexões de rede, dependendo da configuração do ambiente.

## 3. Como os componentes trabalham juntos?

Os componentes do Docker trabalham de maneira integrada para permitir que o usuário execute operações por meio de comandos.

### Fluxo de execução

Quando executamos um comando no terminal, acontece o seguinte processo:

1. **Solicitação:** o usuário digita um comando no Docker Client.
2. **Comunicação:** o Client envia a solicitação por meio da Docker API.
3. **Processamento:** o Docker Daemon recebe e interpreta a solicitação.
4. **Execução:** o Daemon realiza a operação solicitada.
5. **Resposta:** o resultado da operação é retornado ao Client e apresentado ao usuário.

### Exemplo prático

Ao executar:

```bash
docker run hello-world
```

O Docker Client envia a solicitação para executar um container.

O Docker Daemon verifica se a imagem `hello-world` está disponível localmente. Caso não esteja, realiza o download de um registro de imagens.

Em seguida, cria e executa um container a partir dessa imagem, retornando ao Client a saída produzida pelo programa.

Dessa forma, o Client funciona como interface de interação, enquanto o Daemon é responsável pelo gerenciamento e pela execução das operações.

## 4. Docker Engine x Docker Desktop

Embora estejam relacionados, **Docker Engine e Docker Desktop não são a mesma coisa**.

### 4.1. Docker Engine

É a tecnologia responsável por construir e executar containers, além de gerenciar imagens, redes e volumes.

Ele pode funcionar em diferentes sistemas operacionais e ambientes compatíveis.

### 4.2. Docker Desktop

O **Docker Desktop** é um aplicativo que facilita a utilização do Docker em sistemas como Windows e macOS.

Ele reúne ferramentas e recursos que permitem configurar e gerenciar o ambiente Docker, incluindo:

- Integração com o Docker Engine;
- Interface gráfica para visualizar e gerenciar recursos;
- Configurações de recursos e integração;
- Suporte à integração com WSL 2 no Windows;
- Ferramentas para trabalhar com containers e imagens.

No Windows, o Docker Desktop permite utilizar o Docker sem precisar instalar e configurar manualmente toda a infraestrutura Linux necessária para executar containers Linux.

Também é possível interagir com o Docker pelo terminal, utilizando o Docker Client no PowerShell ou em outros terminais compatíveis.

## 5. Docker no Windows e WSL 2

O **WSL 2 (Windows Subsystem for Linux 2)** é um recurso do Windows que permite executar um ambiente Linux por meio de uma máquina virtual leve, integrada ao sistema operacional.

O Docker Desktop pode utilizar o WSL 2 como backend para executar containers Linux no Windows.

### 5.1. Como funciona essa integração?

No ambiente utilizado para os estudos, a estrutura funciona da seguinte maneira:

| Componente | Responsabilidade |
|---|---|
| Windows | Sistema operacional principal. |
| Docker Desktop | Aplicativo responsável por integrar e gerenciar o ambiente Docker. |
| WSL 2 | Fornece o ambiente Linux utilizado pelo Docker Desktop. |
| Docker Engine | Constrói, executa e gerencia os containers. |
| Containers | Executam aplicações em ambientes isolados. |

### 5.2. Por que utilizar WSL 2?

O WSL 2 permite utilizar ferramentas e aplicações desenvolvidas para Linux sem precisar substituir o Windows como sistema operacional principal.

Entre suas vantagens estão:

- Acesso a ferramentas e comandos Linux;
- Integração com ferramentas de desenvolvimento do Windows;
- Compatibilidade com o Docker Desktop;
- Possibilidade de executar containers Linux;
- Ambiente de desenvolvimento mais próximo de servidores Linux.

Essa integração é especialmente útil para quem desenvolve aplicações no Windows, mas precisa trabalhar com tecnologias frequentemente utilizadas em ambientes Linux.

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
docker rm <container_id>
```

Remove um container que não esteja em execução.

O identificador pode ser obtido por meio do comando `docker ps -a`.

### 6.5. Listando imagens

```bash
docker images
```

Lista as imagens armazenadas localmente, apresentando informações como nome, tag, identificador e tamanho.

### 6.6. Diferença entre imagens e containers

É importante compreender que imagens e containers possuem funções e ciclos de vida diferentes.

| Imagem | Container |
|---|---|
| É um modelo utilizado para criar containers. | É uma instância executável de uma imagem. |
| Não representa uma aplicação em execução. | É onde a aplicação é executada. |
| Pode ser utilizada para criar vários containers. | Pode ser iniciado, parado e removido. |
| É armazenada localmente ou em registros. | Possui seu próprio estado e ciclo de vida. |

Remover um container não significa remover a imagem utilizada para criá-lo.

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

## 8. Conclusão

O funcionamento do Docker depende da integração entre diferentes componentes.

O Docker Client permite que o usuário envie comandos, a Docker API realiza a comunicação e o Docker Daemon processa as solicitações e gerencia os recursos da plataforma.

Também foram estudadas as diferenças entre Docker Engine e Docker Desktop, além da integração entre Docker, Windows e WSL 2.

Na parte prática, foram utilizados comandos para listar, executar e remover containers, além de consultar as imagens armazenadas localmente.

Compreender esses conceitos é fundamental para avançar no gerenciamento de containers e na utilização do Docker em projetos de desenvolvimento.
