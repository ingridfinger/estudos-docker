# 🐳₊˚⊹ Aula 01 - Introdução ao Docker

## 1. O que é Docker?

O **Docker** é uma plataforma de código aberto utilizada para criar, executar e gerenciar aplicações em **containers**.

Um container reúne a aplicação e os recursos necessários para executá-la, como bibliotecas, dependências e configurações. Isso permite que a aplicação funcione de maneira consistente em diferentes ambientes, reduzindo problemas relacionados às diferenças de configuração entre computadores.

Na prática, o Docker facilita o desenvolvimento, os testes, a distribuição e a implantação de aplicações.

### Exemplos de utilização

O Docker pode ser utilizado para:

- Executar bancos de dados sem precisar instalá-los diretamente no sistema operacional.
- Criar ambientes isolados para desenvolvimento e testes.
- Executar aplicações com suas dependências.
- Facilitar a configuração de ambientes semelhantes entre diferentes computadores.
- Distribuir aplicações de maneira padronizada.

## 2. Máquinas virtuais x Containers

Máquinas virtuais e containers são tecnologias que permitem executar ambientes isolados, mas possuem diferenças importantes em seu funcionamento.

As máquinas virtuais virtualizam o hardware e executam um sistema operacional convidado completo. Já os containers utilizam recursos de isolamento do sistema operacional e compartilham o kernel do sistema operacional hospedeiro.

| Característica | Máquinas virtuais | Containers |
|---|---|---|
| Sistema operacional | Cada máquina virtual possui seu próprio sistema operacional convidado. | Compartilham o kernel do sistema operacional hospedeiro. |
| Virtualização | Virtualizam o hardware. | Utilizam mecanismos de isolamento do sistema operacional. |
| Consumo de recursos | Geralmente maior. | Geralmente menor. |
| Inicialização | Costuma ser mais demorada. | Geralmente mais rápida. |
| Isolamento | Isolamento no nível da máquina virtual. | Isolamento no nível dos processos e recursos do sistema operacional. |

### Exemplo prático

Imagine que seja necessário executar uma aplicação que depende de uma versão específica do Python e de determinadas bibliotecas.

Sem containers, seria necessário configurar essas dependências diretamente no computador, podendo ocorrer conflitos com outros projetos.

Com Docker, é possível criar um ambiente contendo a versão do Python e as dependências necessárias, mantendo a aplicação isolada das demais configurações do computador.

**Resumindo:** máquinas virtuais virtualizam computadores completos, enquanto containers isolam aplicações e seus processos utilizando recursos do sistema operacional.

## 3. Conceitos fundamentais do Docker

Para compreender o funcionamento do Docker, é importante conhecer alguns conceitos utilizados pela plataforma.

### 3.1. Imagem (Image)

Uma **imagem Docker** é um modelo utilizado para criar containers.

Ela contém os arquivos, as dependências e as instruções necessárias para executar uma aplicação. As imagens são construídas a partir de camadas, permitindo o reaproveitamento de componentes entre diferentes imagens.

Uma imagem não é a aplicação em execução, mas sim a base utilizada para criar um container.

### 3.2. Container

Um **container** é uma instância executável de uma imagem Docker.

É nele que a aplicação é executada, utilizando os arquivos e as dependências definidos na imagem.

Um mesmo modelo de imagem pode ser utilizado para criar vários containers independentes.

### 3.3. Docker Hub

O **Docker Hub** é um serviço de registro de imagens Docker que permite armazenar, encontrar, baixar e compartilhar imagens.

Por meio dele, é possível obter imagens oficiais de tecnologias como:

- MySQL;
- Python;
- PHP;
- Nginx;
- Ubuntu.

Por exemplo, quando executamos um container utilizando uma imagem que ainda não está disponível localmente, o Docker pode baixá-la de um registro, como o Docker Hub.

### 3.4. Docker Engine

O **Docker Engine** é o componente responsável por construir e executar containers.

Ele utiliza uma arquitetura cliente-servidor, composta principalmente por:

- **Docker Client:** interface utilizada para enviar comandos ao Docker.
- **Docker Daemon:** serviço responsável por gerenciar imagens, containers, redes e volumes.
- **REST API:** interface utilizada para a comunicação entre o cliente e o daemon.

Quando executamos um comando como `docker run`, o Docker Client envia uma solicitação ao Docker Daemon, que realiza as operações necessárias.

## 4. Primeiro teste com Docker

Após instalar e configurar o Docker, é possível executar um primeiro teste para verificar se a plataforma está funcionando corretamente.

### 4.1. Verificando a versão instalada

O comando abaixo permite consultar a versão do Docker instalada:

```bash
docker --version
```

O terminal apresenta informações sobre a versão do Docker Client.

### 4.2. Executando o primeiro container

Para testar a instalação, foi utilizado o comando:

```bash
docker run hello-world
```

Esse comando solicita ao Docker a execução de um container utilizando a imagem `hello-world`.

Caso a imagem ainda não esteja disponível localmente, o Docker realiza as seguintes etapas:

1. Procura a imagem `hello-world` no ambiente local.
2. Caso não encontre, busca e baixa a imagem de um registro, normalmente o Docker Hub.
3. Cria um container a partir da imagem.
4. Executa o programa existente dentro do container.
5. Exibe a mensagem produzida pelo programa no terminal.

### 4.3. Resultado esperado

Quando a execução ocorre corretamente, o terminal apresenta uma mensagem semelhante a:

```text
Hello from Docker!

This message shows that your installation
appears to be working correctly.
```

Essa mensagem indica que o Docker conseguiu executar o container e apresentar sua saída no terminal.

**Teste concluído com sucesso!** A instalação foi verificada por meio da execução de um container de teste.

## 5. Outros conceitos importantes

Além dos conceitos apresentados anteriormente, existem outros componentes importantes no ecossistema Docker.

### 5.1. Dockerfile

O **Dockerfile** é um arquivo de texto que contém as instruções utilizadas para construir uma imagem Docker.

Nele são definidas informações como:

- Imagem base utilizada.
- Diretório de trabalho.
- Dependências que precisam ser instaladas.
- Arquivos que serão adicionados à imagem.
- Comando executado quando o container for iniciado.

### 5.2. Docker Compose

O **Docker Compose** é uma ferramenta utilizada para definir e executar aplicações compostas por múltiplos serviços.

Por meio de um arquivo de configuração, geralmente chamado `compose.yaml`, é possível definir serviços, redes, volumes e outras configurações necessárias para executar uma aplicação.

Por exemplo, uma aplicação pode utilizar dois serviços:

- Um container para executar a aplicação.
- Outro container para executar um banco de dados MySQL.

O Docker Compose permite gerenciar esses serviços de maneira organizada.

## 6. Como os principais componentes se relacionam?

Os componentes do Docker trabalham em conjunto para permitir a criação e a execução de aplicações em containers.

### Fluxo simplificado

1. **Dockerfile:** define as instruções para construir uma imagem.
2. **Imagem:** é construída a partir das instruções do Dockerfile.
3. **Docker Client:** envia os comandos solicitados pelo usuário.
4. **Docker Engine:** gerencia a criação e a execução do container.
5. **Container:** executa a aplicação a partir da imagem.

O Docker Hub pode ser utilizado para obter imagens prontas ou armazenar imagens construídas pelo próprio usuário.

É importante compreender que nem toda imagem precisa ser criada a partir de um Dockerfile próprio. Também é possível utilizar imagens já disponíveis em registros, como o Docker Hub.

## 7. Vantagens e pontos de atenção

### Vantagens

- **Portabilidade:** facilita a execução de aplicações em diferentes ambientes compatíveis.
- **Isolamento:** permite separar aplicações e suas dependências.
- **Padronização:** ajuda a manter ambientes de desenvolvimento e produção consistentes.
- **Eficiência:** containers geralmente consomem menos recursos que máquinas virtuais completas.
- **Agilidade:** facilita a criação, remoção e reprodução de ambientes.
- **Escalabilidade:** permite executar múltiplas instâncias de uma aplicação.

### Pontos de atenção

- Containers compartilham o kernel do sistema operacional hospedeiro, não oferecendo o mesmo isolamento de uma máquina virtual completa.
- É necessário compreender o gerenciamento de imagens, containers, redes e volumes.
- O armazenamento de dados precisa ser planejado para evitar perda de informações quando containers são removidos.
- Configurações de segurança e permissões precisam ser consideradas.
- O Docker não substitui todas as funcionalidades de virtualização tradicional.

## 8. Conclusão

O Docker é uma plataforma que facilita a criação, a execução e o gerenciamento de aplicações em containers.

Por meio de conceitos como imagens, containers, Docker Engine e Docker Hub, é possível construir ambientes isolados e reproduzíveis, facilitando o desenvolvimento e a implantação de aplicações.

Também foram apresentados o Dockerfile, utilizado para construir imagens, e o Docker Compose, utilizado para gerenciar aplicações com múltiplos serviços.

Nas próximas aulas, serão exploradas a configuração do ambiente Docker, a utilização de comandos e o gerenciamento de containers na prática.
