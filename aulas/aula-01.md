# 🐳₊˚⊹ Aula 01 - Introdução ao Docker

## 1. O que é Docker?

O **Docker** é uma plataforma de código aberto utilizada para criar, executar e gerenciar aplicações em **containers**.

Um container reúne a aplicação e os recursos necessários para executá-la, como bibliotecas, dependências e configurações. Isso permite que a aplicação seja executada em diferentes ambientes de maneira mais consistente e previsível.

Na prática, o Docker facilita o desenvolvimento, os testes e a distribuição de aplicações, reduzindo problemas relacionados às diferenças entre ambientes.

### 1.1. Por que utilizar Docker?

O Docker oferece algumas vantagens importantes:

- **Portabilidade:** permite executar aplicações em diferentes ambientes que possuem suporte ao Docker.
- **Padronização:** ajuda a manter as mesmas versões de dependências e configurações.
- **Isolamento:** mantém aplicações e seus processos separados de outros ambientes.
- **Agilidade:** containers geralmente iniciam mais rapidamente que máquinas virtuais.
- **Reprodutibilidade:** facilita recriar ambientes de desenvolvimento e testes.
- **Escalabilidade:** permite criar várias instâncias de uma aplicação conforme a necessidade.

### 1.2. Exemplos de utilização

O Docker pode ser utilizado para:

- Executar bancos de dados sem precisar instalá-los diretamente no sistema operacional.
- Criar ambientes isolados para desenvolvimento e testes.
- Executar aplicações com suas dependências.
- Facilitar a configuração de ambientes semelhantes entre diferentes computadores.
- Distribuir aplicações de maneira padronizada.

É importante lembrar que o Docker não elimina todos os problemas de compatibilidade. Diferenças de arquitetura, sistema operacional, configurações e recursos ainda podem influenciar a execução.

## 2. Máquinas virtuais x Containers

Máquinas virtuais e containers são tecnologias que permitem executar ambientes isolados, mas possuem arquiteturas diferentes.

### 2.1. Máquinas virtuais

Uma máquina virtual (VM) é um ambiente computacional virtualizado que possui seu próprio sistema operacional.

Ela utiliza um software chamado *hypervisor*, responsável por gerenciar os recursos físicos do computador e disponibilizá-los às máquinas virtuais.

Cada máquina virtual possui seus próprios recursos virtuais, como processador, memória, armazenamento e sistema operacional.

### 2.2. Containers

Containers são ambientes isolados que compartilham o kernel do sistema operacional do host.

Em vez de executar um sistema operacional completo para cada aplicação, eles utilizam os recursos do kernel disponível, mantendo isolamento entre processos, arquivos e outros recursos.

Por esse motivo, geralmente consomem menos recursos e iniciam mais rapidamente que máquinas virtuais.

### 2.3. Comparação

| Característica | Máquinas virtuais | Containers |
|---|---|---|
| Sistema operacional | Possuem um sistema operacional convidado próprio. | Compartilham o kernel do sistema operacional do host. |
| Virtualização | Virtualizam recursos de hardware. | Isolam aplicações e seus processos. |
| Consumo de recursos | Geralmente maior. | Geralmente menor. |
| Inicialização | Pode levar mais tempo. | Costuma ser mais rápida. |
| Isolamento | Isolamento no nível da máquina virtual. | Isolamento no nível dos processos e recursos do sistema operacional. |

### 2.4. Representação das arquiteturas

**Máquinas virtuais:**

```text
+----------------------------------+
|          Aplicações              |
+----------------------------------+
|       Sistema Operacional        |
+----------------------------------+
|          Hypervisor              |
+----------------------------------+
|       Hardware físico            |
+----------------------------------+
```

**Containers:**

```text
+----------------------------------+
| Aplicação A | Aplicação B        |
+----------------------------------+
| Container A | Container B        |
+----------------------------------+
|       Docker Engine              |
+----------------------------------+
|       Sistema Operacional        |
|       Kernel compartilhado       |
+----------------------------------+
|       Hardware físico            |
+----------------------------------+
```

Essa representação é simplificada. O funcionamento interno do Docker depende do sistema operacional e da arquitetura utilizada.

No Windows e no macOS, por exemplo, o Docker Desktop utiliza uma camada de virtualização para executar containers Linux, já que eles precisam de um kernel Linux.

## 3. Conceitos fundamentais do Docker

Para trabalhar com Docker, é importante conhecer alguns conceitos que aparecem frequentemente durante o desenvolvimento e a administração de aplicações.

### 3.1. Imagem (Image)

Uma imagem é um modelo utilizado para criar containers.

Ela contém os arquivos, bibliotecas, dependências e configurações necessários para executar uma aplicação.

As imagens são armazenadas localmente ou em repositórios, como o Docker Hub, e podem ser utilizadas para criar vários containers.

Exemplo: uma imagem do Nginx pode ser utilizada para criar containers responsáveis por executar servidores web.

### 3.2. Container

Um container é uma instância criada a partir de uma imagem.

É nele que a aplicação é efetivamente executada.

Um container possui seu próprio ciclo de vida: pode ser criado, iniciado, interrompido, reiniciado e removido.

Uma mesma imagem pode ser utilizada para criar vários containers independentes.

### 3.3. Docker Hub

O Docker Hub é uma plataforma utilizada para armazenar, compartilhar e distribuir imagens Docker.

Ele funciona como um repositório no qual podemos encontrar imagens prontas de diferentes aplicações e ferramentas.

Alguns exemplos são:

- Ubuntu;
- Nginx;
- Python;
- MySQL;
- MongoDB;
- PHP.

Isso permite obter imagens prontas sem precisar construir manualmente toda a estrutura necessária para executar uma aplicação.

### 3.4. Docker Engine

O Docker Engine é a tecnologia responsável por construir e executar containers.

Ele utiliza uma arquitetura cliente-servidor, composta principalmente por:

- **Docker Client:** interface utilizada para enviar comandos ao Docker.
- **Docker Daemon (`dockerd`):** serviço responsável por gerenciar imagens, containers, redes e volumes.
- **Docker API:** interface de comunicação entre o cliente e o daemon.

Quando executamos comandos como `docker run`, o cliente envia uma solicitação ao Docker Daemon, que realiza as operações necessárias.

Esse funcionamento será aprofundado na Aula 02.

## 4. Primeiro teste com Docker

Depois de instalar e configurar o Docker, podemos realizar um primeiro teste para verificar se o ambiente está funcionando corretamente.

### 4.1. Executando o primeiro container

O comando utilizado foi:

```bash
docker run hello-world
```

Esse comando solicita ao Docker a criação e execução de um container a partir da imagem `hello-world`.

### 4.2. O que acontece ao executar o comando?

O Docker realiza algumas etapas:

1. Verifica se a imagem `hello-world` está disponível localmente.
2. Caso não esteja, tenta baixá-la de um registro, normalmente o Docker Hub.
3. Cria um novo container a partir da imagem.
4. Executa o programa dentro do container.
5. Exibe a mensagem de confirmação no terminal.

Ao final, é apresentada uma mensagem semelhante a:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

Essa mensagem indica que o container conseguiu executar o programa e que a comunicação com o Docker Engine funcionou.

### 4.3. O que acontece depois da execução?

A imagem `hello-world` executa um programa simples que exibe uma mensagem e encerra sua execução.

Por isso, o container não permanece em funcionamento.

Podemos consultar o container criado utilizando:

```bash
docker ps -a
```

Esse comando apresenta todos os containers, inclusive aqueles que já foram encerrados.

O container pode aparecer com o status:

```text
Exited (0)
```

Isso significa que o processo principal terminou com código de saída zero, indicando uma finalização sem erro.

Esse comportamento é diferente de um servidor web, por exemplo, que normalmente permanece em execução enquanto atende às solicitações recebidas.

## 5. Outros conceitos importantes

Além dos conceitos fundamentais, existem ferramentas e arquivos que ajudam a organizar o desenvolvimento e a execução de aplicações com Docker.

### 5.1. Dockerfile

O Dockerfile é um arquivo de texto que contém instruções utilizadas para construir uma imagem Docker.

Por meio dele, podemos definir:

- A imagem de origem utilizada como base.
- O diretório de trabalho da aplicação.
- A instalação de dependências.
- Os arquivos que serão adicionados à imagem.
- O comando executado quando o container iniciar.

Exemplo simplificado:

```dockerfile
FROM python:3.12

WORKDIR /app

COPY . .

CMD ["python", "app.py"]
```

Nesse exemplo:

| Instrução | Função |
|---|---|
| `FROM` | Define a imagem utilizada como base. |
| `WORKDIR` | Define o diretório de trabalho. |
| `COPY` | Copia arquivos para dentro da imagem. |
| `CMD` | Define o comando padrão executado ao iniciar o container. |

O Dockerfile permite automatizar a construção de imagens e manter um padrão na configuração dos ambientes.

### 5.2. Docker Compose

O Docker Compose é uma ferramenta utilizada para definir e executar aplicações compostas por múltiplos serviços.

Em vez de iniciar cada container individualmente, podemos descrever os serviços em um arquivo YAML, geralmente chamado `compose.yaml` ou `docker-compose.yml`.

Por exemplo, uma aplicação pode utilizar:

- Um container para executar o sistema.
- Um container para o banco de dados MySQL.
- Um container para um servidor web.

O Docker Compose permite organizar esses serviços em uma configuração única e facilitar sua inicialização e gerenciamento.

### 5.3. Docker Desktop

O Docker Desktop é uma aplicação que facilita a instalação, configuração e utilização do Docker em sistemas como Windows e macOS.

Ele oferece uma interface gráfica para visualizar e gerenciar imagens, containers, volumes e outros recursos.

Também disponibiliza os componentes necessários para executar o Docker nesses sistemas.

É importante não confundir Docker Desktop com Docker Engine: o Desktop é uma aplicação que fornece e integra o ambiente Docker, enquanto o Engine é responsável pela execução e pelo gerenciamento dos containers.

## 6. Como os principais componentes se relacionam?

Os componentes do Docker trabalham em conjunto para permitir a criação e a execução de aplicações em containers.

### 6.1. Fluxo simplificado

1. **Dockerfile:** define as instruções para construir uma imagem.
2. **Imagem:** é construída a partir das instruções do Dockerfile.
3. **Docker Client:** envia os comandos solicitados pelo usuário.
4. **Docker Engine:** gerencia a criação e a execução do container.
5. **Container:** executa a aplicação a partir da imagem.

O Docker Hub pode ser utilizado para obter imagens prontas ou armazenar imagens construídas pelo próprio usuário.

É importante compreender que nem toda imagem precisa ser criada a partir de um Dockerfile próprio. Também é possível utilizar imagens já disponíveis em registros, como o Docker Hub.

## 7. Vantagens e pontos de atenção

### 7.1. Vantagens

- **Portabilidade:** facilita a execução de aplicações em diferentes ambientes compatíveis.
- **Isolamento:** permite separar aplicações e suas dependências.
- **Padronização:** ajuda a manter ambientes de desenvolvimento e produção consistentes.
- **Eficiência:** containers geralmente consomem menos recursos que máquinas virtuais completas.
- **Agilidade:** facilita a criação, remoção e reprodução de ambientes.
- **Escalabilidade:** permite executar múltiplas instâncias de uma aplicação.

### 7.2. Pontos de atenção

- Containers compartilham o kernel do sistema operacional hospedeiro, não oferecendo o mesmo isolamento de uma máquina virtual completa.
- É necessário compreender o gerenciamento de imagens, containers, redes e volumes.
- O armazenamento de dados precisa ser planejado para evitar perda de informações quando containers são removidos.
- Configurações de segurança e permissões precisam ser consideradas.
- O Docker não substitui todas as funcionalidades de virtualização tradicional.

## 8. Resumo da aula

- Docker é uma plataforma utilizada para criar, executar e gerenciar aplicações em containers.
- Máquinas virtuais possuem sistemas operacionais próprios, enquanto containers compartilham o kernel do host.
- Imagens são modelos utilizados para criar containers.
- Containers são instâncias de imagens nas quais as aplicações são executadas.
- Docker Hub permite armazenar, distribuir e compartilhar imagens.
- Docker Engine é responsável por construir e executar containers.
- `docker run hello-world` permite verificar o funcionamento básico da instalação.
- Dockerfile contém instruções para construir imagens.
- Docker Compose facilita o gerenciamento de aplicações com múltiplos serviços.
- Docker Desktop facilita a utilização do Docker em ambientes Windows e macOS.

## 9. Conclusão

O Docker facilita a criação e a execução de aplicações em ambientes isolados, padronizados e reproduzíveis.

Nesta aula, conhecemos os conceitos fundamentais da plataforma, entendemos as diferenças entre máquinas virtuais e containers e realizamos nosso primeiro teste com a imagem `hello-world`.

Também conhecemos ferramentas importantes, como Dockerfile, Docker Compose e Docker Desktop, que serão utilizadas ao longo dos estudos.

Esses conceitos formam a base para compreender como o Docker funciona e como podemos utilizá-lo para desenvolver, testar e executar aplicações.