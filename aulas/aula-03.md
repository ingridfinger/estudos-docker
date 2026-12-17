# 🐳₊˚⊹ Aula 03 - Imagens Docker

> 🌷 Conhecendo as imagens Docker, como baixá-las, inspecioná-las e utilizá-las para criar containers.

---

## 1. O que são imagens Docker?

Uma imagem Docker é um modelo utilizado para criar containers. Ela reúne os arquivos, bibliotecas, dependências e configurações necessários para executar uma aplicação.

Podemos entender a imagem como uma estrutura que contém tudo o que uma aplicação precisa para funcionar dentro de um container.

Por exemplo, podemos utilizar uma imagem do Nginx para criar um ou mais containers responsáveis por executar um servidor web.

### 1.1. Imagem x Container

Embora estejam diretamente relacionados, imagens e containers são conceitos diferentes:

| Imagem | Container |
|---|---|
| É o modelo utilizado para criar containers. | É uma instância criada a partir de uma imagem. |
| Contém os arquivos e as configurações da aplicação. | Executa a aplicação com base nesses arquivos e configurações. |
| Não representa, por si só, uma aplicação em execução. | Possui um ciclo de vida próprio: pode ser iniciado, parado e removido. |
| Pode ser utilizada para criar vários containers. | É criado a partir de uma imagem. |

Por exemplo, uma única imagem do Nginx pode ser utilizada para criar vários containers independentes, cada um com suas próprias configurações e estado de execução.

Essa separação permite reutilizar imagens sem precisar construir novamente toda a estrutura da aplicação.

## 2. Docker Hub

O Docker Hub é uma plataforma utilizada para armazenar, compartilhar e distribuir imagens Docker.

Ele funciona como um repositório no qual desenvolvedores podem publicar imagens e disponibilizar versões prontas de aplicações e ferramentas.

Alguns exemplos de imagens disponíveis são:

- **Ubuntu:** distribuição Linux.
- **Nginx:** servidor web.
- **Python:** ambiente para executar aplicações Python.
- **MySQL:** sistema de gerenciamento de banco de dados.
- **MongoDB:** banco de dados NoSQL.

Uma das vantagens do Docker Hub é permitir que os desenvolvedores obtenham imagens prontas, sem precisar configurar manualmente todos os componentes necessários para executar uma aplicação.

### 2.1. Repositórios e imagens oficiais

No Docker Hub, encontramos diferentes repositórios de imagens.

Um exemplo é o repositório oficial do Nginx, identificado como `library/nginx`.

Quando utilizamos o comando:

```bash
docker pull nginx
```

O Docker procura a imagem no repositório padrão, que normalmente é o Docker Hub, e utiliza o repositório oficial `library/nginx`.

Também é possível especificar o nome completo do repositório:

```bash
docker pull docker.io/library/nginx
```

## 3. Consultando imagens armazenadas localmente

Para visualizar as imagens disponíveis no ambiente Docker, utilizamos:

```bash
docker images
```

Esse comando apresenta uma lista das imagens armazenadas localmente.

Também podemos utilizar a forma mais explícita:

```bash
docker image ls
```

Os dois comandos possuem a mesma finalidade.

### 3.1. Informações apresentadas

A saída pode apresentar informações como:

| Informação | Função |
|---|---|
| REPOSITORY | Nome do repositório da imagem. |
| TAG | Identificação da versão ou variante da imagem. |
| IMAGE ID | Identificador da imagem. |
| CREATED | Data em que a imagem foi criada. |
| SIZE | Tamanho apresentado para a imagem. |

Em versões recentes do Docker, também podem aparecer informações adicionais, como `DISK USAGE` e `CONTENT SIZE`.

**Entendendo as tags**

Uma tag é utilizada para identificar uma versão ou variante de uma imagem.

Por exemplo:

```text
nginx:latest
nginx:alpine
nginx:1.31
```

No primeiro exemplo, `latest` é a tag utilizada. No segundo, `alpine` identifica uma variante baseada no Alpine Linux. No terceiro, temos uma identificação de versão.

Quando nenhuma tag é informada, o Docker utiliza `latest` como padrão.

É importante lembrar que `latest` não significa necessariamente a versão mais recente estável. Essa tag pode ser atualizada pelo responsável pelo repositório, fazendo com que passe a apontar para outra imagem.

Por isso, em ambientes controlados, é recomendável utilizar tags específicas ou digests para ter maior previsibilidade sobre a imagem utilizada.

## 4. Baixando imagens com Docker Pull

Para baixar uma imagem do Docker Hub, utilizamos o comando:

```bash
docker pull nginx
```

Esse comando realiza o download da imagem do Nginx para o ambiente Docker.

Como nenhuma tag foi especificada, o Docker utilizou automaticamente `latest`.

Também podemos baixar uma tag específica:

```bash
docker pull nginx:alpine
```

Nesse caso, o Docker procura a variante do Nginx identificada pela tag `alpine`.

### 4.1. Entendendo as mensagens de download

Durante a prática, foram exibidas mensagens semelhantes a:

```text
Using default tag: latest
latest: Pulling from library/nginx
6d2e43921e9e: Pull complete
37fb86c2a767: Pull complete
512ac5e7ce8e: Pull complete
...
Status: Downloaded newer image for nginx:latest
docker.io/library/nginx:latest
```

Essas mensagens indicam que o Docker encontrou e baixou os componentes necessários para obter a imagem.

Cada linha identificada por um código representa uma camada ou conteúdo associado à imagem.

### 4.2. O que são Layers?

As imagens Docker são formadas por camadas (*layers*).

Cada camada representa uma parte do sistema de arquivos da imagem, contendo arquivos ou alterações necessárias para sua composição.

Durante o download, o Docker obtém as camadas necessárias e as organiza para formar a imagem completa.

Esse mecanismo oferece algumas vantagens:

- **Reaproveitamento:** imagens diferentes podem compartilhar camadas em comum.
- **Economia de armazenamento:** camadas compartilhadas não precisam ser armazenadas repetidamente como conteúdos independentes.
- **Eficiência no download:** quando uma camada já está disponível localmente e é compatível, ela pode ser reutilizada.
- **Organização:** alterações e componentes da imagem são estruturados em camadas.

As camadas de uma imagem são somente leitura. Quando um container é criado, o Docker adiciona uma camada gravável própria para armazenar as alterações feitas durante sua execução.

Isso permite que vários containers utilizem a mesma imagem sem modificar diretamente sua estrutura original.

## 5. Inspecionando imagens

O Docker permite consultar informações detalhadas sobre uma imagem utilizando:

```bash
docker image inspect nginx
```

Esse comando retorna informações em formato JSON, permitindo conhecer características internas da imagem.

Também é possível consultar uma imagem pelo seu ID.

### 5.1. Principais informações

| Campo | Descrição |
|---|---|
| Id | Identificador completo da imagem. |
| RepoTags | Nomes e tags associados à imagem. |
| RepoDigests | Identificadores por digest associados ao repositório. |
| Created | Data de criação da imagem. |
| Architecture | Arquitetura para a qual a imagem foi construída. |
| Os | Sistema operacional da imagem. |
| Config | Configurações utilizadas na imagem. |
| RootFS | Informações sobre o sistema de arquivos e suas camadas. |
| Size | Tamanho da imagem em bytes. |

### 5.2. Entendendo os digests

Além das tags, o Docker utiliza digests para identificar imagens por meio de um resumo criptográfico do conteúdo.

Uma tag pode ser atualizada para apontar para outra imagem. Já um digest identifica um conteúdo específico.

Por exemplo:

```bash
docker pull nginx@sha256:HASH_DA_IMAGEM
```

O valor `HASH_DA_IMAGEM` é apenas um exemplo ilustrativo. Para utilizar esse formato, é necessário informar um digest válido.

O uso de digests é útil quando precisamos garantir que diferentes ambientes utilizem exatamente a mesma imagem, mesmo que uma tag seja atualizada posteriormente.

### 5.3. Observações da imagem Nginx

Durante a inspeção da imagem `nginx`, foram identificadas as seguintes informações:

- **Imagem:** `nginx:latest`.
- **Sistema operacional:** Linux.
- **Arquitetura:** AMD64.
- **Porta declarada:** 80/tcp.
- **Versão do Nginx:** 1.31.8.
- **Quantidade de camadas:** 7.

Essas informações correspondem à imagem examinada durante a prática. Elas podem variar conforme a versão da imagem baixada.

A imagem também apresentou a seguinte configuração:

```json
"ExposedPorts": {
    "80/tcp": {}
}
```

Isso indica que a imagem declara a porta 80 como uma porta utilizada pelo serviço.

Entretanto, declarar uma porta como exposta não significa que ela esteja automaticamente publicada para acesso externo. Para disponibilizar o serviço por meio de uma porta do computador, precisamos configurar o mapeamento de portas ao criar o container.

## 6. Criando um container com Nginx

Depois de baixar e inspecionar a imagem, podemos utilizá-la para criar um container com o Nginx.

O comando utilizado durante a prática foi:

```bash
docker run -d -p 8080:80 --name meu-nginx nginx
```

Esse comando cria um novo container a partir da imagem Nginx e inicia sua execução em segundo plano.

### 6.1. Entendendo os parâmetros

| Parâmetro | Função |
|---|---|
| `docker run` | Cria e inicia um novo container. |
| `-d` | Executa o container em segundo plano (*detached mode*). |
| `-p 8080:80` | Mapeia a porta 8080 do computador para a porta 80 do container. |
| `--name meu-nginx` | Define um nome personalizado para o container. |
| `nginx` | Indica a imagem utilizada para criar o container. |

Quando executamos `docker run`, o Docker verifica se a imagem necessária está disponível localmente. Caso não esteja, tenta obtê-la do repositório configurado.

### 6.2. Entendendo o mapeamento de portas

O parâmetro `-p` permite publicar uma porta do container por meio de uma porta do computador.

No exemplo:

```bash
-p 8080:80
```

Temos:

- **8080:** porta do computador (host).
- **80:** porta do container.

O fluxo de comunicação pode ser representado assim:

```text
Navegador
    |
    | http://localhost:8080
    |
Computador (porta 8080)
    |
    | Mapeamento de portas
    |
Container Nginx (porta 80)
    |
Servidor Web
```

Dessa forma, quando acessamos `localhost:8080`, o Docker encaminha a comunicação para a porta 80 do container.

### 6.3. Acessando o servidor

Com o container em execução, foi possível acessar o Nginx pelo navegador utilizando:

```text
http://localhost:8080
```

A página padrão do Nginx foi exibida corretamente, confirmando que o servidor web estava funcionando.

Esse teste demonstrou como podemos executar uma aplicação em um container e acessá-la por meio de uma porta publicada no computador.

## 7. Gerenciando containers

Depois de criar um container, podemos consultar seu estado, interromper sua execução e removê-lo quando não for mais necessário.

### 7.1. Listando containers em execução

```bash
docker ps
```

Lista somente os containers que estão em execução.

### 7.2. Listando todos os containers

```bash
docker ps -a
```

Lista todos os containers existentes, incluindo aqueles que já foram encerrados.

### 7.3. Parando um container

```bash
docker stop meu-nginx
```

Interrompe a execução do container, mas não o remove.

Após executar esse comando, o Docker retornou:

```text
meu-nginx
```

Em seguida, ao executar `docker ps`, o container não apareceu mais, pois já estava parado.

Entretanto, ele continuou armazenado e poderia ser iniciado novamente.

### 7.4. Removendo um container

```bash
docker rm meu-nginx
```

Remove um container que esteja parado.

Depois da remoção, o comando `docker ps -a` não apresentou mais o container `meu-nginx`.

**Importante:** remover um container não significa remover a imagem utilizada para criá-lo. A imagem Nginx continuou armazenada localmente.

### 7.5. Ciclo de vida da imagem e do container

É importante compreender que imagens e containers possuem ciclos de vida independentes.

Por exemplo:

1. Baixamos a imagem Nginx com `docker pull nginx`.
2. Criamos um container com `docker run`.
3. Interrompemos o container com `docker stop`.
4. Removemos o container com `docker rm`.
5. A imagem Nginx continua disponível localmente.

Se quisermos remover a imagem também, existe o comando:

```bash
docker rmi nginx
```

Esse comando remove a imagem local, desde que ela não esteja sendo utilizada por containers existentes.

Portanto, remover um container não remove automaticamente a imagem, e remover uma imagem não é necessário para encerrar a execução de um container.

## 8. Prática: comandos utilizados

Durante a aula, foram utilizados os seguintes comandos:

| Comando | Função |
|---|---|
| `docker images` | Lista as imagens armazenadas localmente. |
| `docker pull nginx` | Baixa a imagem Nginx do Docker Hub. |
| `docker image inspect nginx` | Exibe informações detalhadas da imagem. |
| `docker run -d -p 8080:80 --name meu-nginx nginx` | Cria e executa um container Nginx em segundo plano. |
| `docker ps` | Lista os containers em execução. |
| `docker ps -a` | Lista todos os containers, inclusive os encerrados. |
| `docker stop meu-nginx` | Interrompe a execução do container. |
| `docker rm meu-nginx` | Remove o container parado. |
| `docker rmi nginx` | Remove a imagem local, quando não estiver em uso. |

### 8.1. Observações da prática

Durante os testes, foi possível observar que:

- Inicialmente, havia apenas a imagem `hello-world` armazenada localmente.
- Após executar `docker pull nginx`, a imagem Nginx foi baixada do Docker Hub.
- A imagem `nginx` apresentou tamanho maior que a imagem `hello-world`, pois contém os componentes necessários para executar um servidor web.
- O comando `docker image inspect nginx` permitiu consultar informações internas da imagem, incluindo arquitetura, sistema operacional, porta declarada e camadas.
- Uma mesma imagem pode ser utilizada para criar vários containers diferentes.
- O container `meu-nginx` foi criado e executado com sucesso.
- O mapeamento `8080:80` permitiu acessar o servidor pelo endereço `localhost:8080`.
- O comando `docker stop` interrompeu a execução, mas manteve o container armazenado.
- O status `Exited (0)` indicou que o processo principal do container terminou com código de saída zero, ou seja, sem indicar erro.
- Após utilizar `docker rm`, o container foi removido, mas a imagem Nginx continuou armazenada no computador.

## 9. Boas práticas ao trabalhar com imagens

Ao utilizar imagens Docker, algumas práticas ajudam a manter os ambientes mais organizados, previsíveis e seguros.

- **Utilizar imagens confiáveis:** dar preferência a imagens oficiais ou de fontes conhecidas.
- **Escolher tags específicas:** evitar depender de `latest` quando for importante manter a mesma versão entre ambientes.
- **Verificar a origem:** conferir o repositório e a imagem antes de utilizá-los.
- **Manter imagens atualizadas:** utilizar versões que recebam correções de segurança e manutenção.
- **Evitar imagens desnecessariamente grandes:** escolher imagens adequadas à aplicação.
- **Conhecer o conteúdo da imagem:** utilizar ferramentas de inspeção e verificar suas configurações.
- **Controlar versões:** utilizar tags específicas ou digests quando for necessário garantir maior previsibilidade.

## 10. Conclusão

As imagens Docker são a base para a criação de containers e permitem distribuir aplicações com seus arquivos, dependências e configurações.

Nesta aula, aprendemos a consultar imagens armazenadas localmente, baixar novas imagens pelo Docker Hub, compreender o funcionamento das camadas e inspecionar as características de uma imagem.

Também utilizamos a imagem do Nginx para criar um servidor web em um container, configurar o mapeamento de portas e acessar a aplicação pelo navegador.

Por fim, praticamos comandos para consultar, interromper e remover containers, compreendendo que imagens e containers são recursos diferentes e possuem ciclos de vida independentes.