# 🐳₊˚⊹ Aula 07 - Docker Compose

> 🌷 Aprendendo a definir, configurar e executar aplicações compostas por múltiplos containers.

---

## 1. O que é Docker Compose?

O **Docker Compose** é uma ferramenta que permite definir, configurar e executar aplicações compostas por múltiplos containers por meio de um único arquivo de configuração, geralmente chamado `compose.yaml`.

Em vez de configurar e executar cada container individualmente utilizando comandos `docker run`, podemos descrever os serviços da aplicação em um arquivo YAML.

Isso facilita o gerenciamento, a organização e a execução de aplicações que possuem diferentes componentes, como:

- Sistemas e aplicações.
- APIs.
- Bancos de dados.
- Servidores web.
- Serviços de processamento.

Por exemplo, uma aplicação pode precisar de um container para executar o sistema PHP, outro para armazenar informações no MySQL e outro para disponibilizar o servidor web.

Com o Docker Compose, podemos definir todos esses serviços em um único arquivo e gerenciá-los de maneira integrada.

### 1.1. Por que utilizar Docker Compose?

Sem o Docker Compose, precisaríamos executar comandos individuais para criar, configurar e iniciar cada container.

Isso pode tornar o gerenciamento mais trabalhoso, especialmente quando uma aplicação possui vários serviços que dependem uns dos outros.

Com o Compose, conseguimos:

- Definir todos os serviços em um único arquivo.
- Configurar imagens e containers.
- Configurar portas e variáveis de ambiente.
- Compartilhar volumes e redes.
- Iniciar vários serviços com um único comando.
- Reproduzir a mesma configuração em diferentes ambientes.

### 1.2. Docker x Docker Compose

Embora estejam relacionados, Docker e Docker Compose possuem funções diferentes.

| Ferramenta | Função |
|---|---|
| Docker Engine | Responsável por criar e executar containers, imagens, redes e volumes. |
| Docker Compose | Permite definir e gerenciar aplicações compostas por múltiplos serviços. |
| Docker CLI | Interface de linha de comando utilizada para interagir com o Docker. |

O Docker Compose utiliza os recursos do Docker para gerenciar os serviços definidos no arquivo de configuração.

## 2. Verificando a instalação

Para verificar se o Docker Compose estava disponível no ambiente, utilizamos:

```powershell
docker compose version
```

**Resultado:**

```text
Docker Compose version v5.7.0
```

O resultado confirmou que o Docker Compose estava instalado e disponível.

### 2.1. Docker Compose moderno x versão antiga

Existem duas formas de utilizar o Docker Compose:

- **Versão moderna:** utiliza o comando `docker compose`, integrado à CLI do Docker por meio do plugin Compose.
- **Versão antiga:** utilizava o comando independente `docker-compose`, com hífen.

Atualmente, a forma recomendada é:

```powershell
docker compose
```

Por isso, utilizamos um espaço entre `docker` e `compose`, em vez do hífen.

## 3. Arquivo de configuração YAML

O Docker Compose utiliza arquivos YAML para descrever os serviços e suas configurações.

O arquivo utilizado nesta aula foi:

```text
compose.yaml
```

O YAML é um formato de serialização de dados utilizado para organizar informações de maneira estruturada e legível.

Ele utiliza indentação para representar a hierarquia dos elementos.

### 3.1. Entendendo a estrutura YAML

Observe um exemplo:

```yaml
services:
  web:
    image: nginx:latest
    ports:
      - "8080:80"
```

Nesse exemplo:

- `services` representa a seção que contém os serviços da aplicação.
- `web` é o nome de um serviço.
- `image` define a imagem utilizada.
- `ports` configura o mapeamento de portas.

A indentação é importante porque determina a relação entre os elementos.

**Ponto de atenção:** YAML utiliza espaços para representar a hierarquia. O uso incorreto da indentação pode causar erros na interpretação do arquivo.

### 3.2. Principais elementos do Docker Compose

| Elemento | Função |
|---|---|
| `services` | Define os serviços da aplicação. |
| `image` | Especifica a imagem utilizada pelo serviço. |
| `build` | Define como construir uma imagem a partir de um Dockerfile. |
| `container_name` | Define um nome personalizado para o container. |
| `ports` | Configura o mapeamento de portas. |
| `volumes` | Define armazenamento persistente ou compartilhado. |
| `networks` | Configura as redes utilizadas pelos serviços. |
| `environment` | Define variáveis de ambiente. |
| `depends_on` | Define dependências e relações de inicialização entre serviços. |

Nem todos esses elementos precisam aparecer em todos os projetos. A configuração depende das necessidades da aplicação.

## 4. Criando o primeiro projeto

Para começar nossa prática, criamos uma pasta chamada `projeto-compose` dentro do repositório `estudos-docker`.

Dentro dela, criamos o arquivo:

```text
compose.yaml
```

A primeira estrutura utilizada foi:

```yaml
services:
```

O elemento `services` indica que serão declarados os serviços que compõem a aplicação.

### 4.1. O que são serviços?

No Docker Compose, um serviço representa uma definição de como determinado componente da aplicação deve ser executado.

Essa definição pode incluir:

- Imagem ou processo de construção.
- Nome do container.
- Portas.
- Variáveis de ambiente.
- Volumes.
- Redes.

Um serviço não é exatamente a mesma coisa que um container.

O serviço representa a configuração declarada no arquivo Compose, enquanto o container é uma instância criada a partir dessa configuração.

Essa distinção é importante porque um mesmo serviço pode ter mais de um container em determinadas configurações.

## 5. Configurando os serviços

Nosso projeto foi composto por dois serviços, ambos utilizando a imagem `nginx:latest`.

**Conteúdo completo do arquivo `compose.yaml`:**

```yaml
services:
  web:
    image: nginx:latest
    container_name: compose-web
    ports:
      - "8080:80"

  app:
    image: nginx:latest
    container_name: compose-app
```

### 5.1. Entendendo a configuração

**Serviço web:**

- `web`: nome do serviço.
- `image`: utiliza a imagem Nginx.
- `container_name`: define o nome `compose-web`.
- `ports`: publica a porta 80 do container na porta 8080 do computador.

**Serviço app:**

- `app`: nome do segundo serviço.
- `image`: também utiliza a imagem Nginx.
- `container_name`: define o nome `compose-app`.

O segundo serviço não precisou de uma configuração `ports`, pois seria acessado pela rede interna do Docker.

### 5.2. Entendendo o mapeamento de portas

No serviço `web`, utilizamos:

```yaml
ports:
  - "8080:80"
```

Essa configuração possui dois valores:

- `8080`: porta disponibilizada no computador host.
- `80`: porta utilizada pelo serviço dentro do container.

Podemos representar essa conexão da seguinte maneira:

```text
Computador
Porta 8080
    |
    | Mapeamento
    v
Container web
Porta 80
    |
    v
Servidor Nginx
```

Assim, quando acessamos `http://localhost:8080`, a requisição é direcionada para o servidor Nginx executado no container.

### 5.3. Por que o serviço app não possui ports?

O serviço `app` não precisa publicar sua porta no computador porque será acessado internamente pelo serviço `web`.

Os containers conectados à mesma rede Docker conseguem se comunicar utilizando as portas internas dos serviços.

Isso evita a necessidade de publicar todas as portas no host e permite manter serviços internos menos expostos.

## 6. Redes automáticas no Docker Compose

Uma das vantagens do Docker Compose é a criação automática de uma rede padrão para o projeto.

Quando os serviços são iniciados, eles são conectados a essa rede, permitindo a comunicação entre eles.

### 6.1. Como funciona?

Imagine os dois serviços da nossa prática:

```text
+--------------------------+
|      Rede do projeto     |
|                          |
|  +--------------------+  |
|  |        web         |  |
|  |      Nginx         |  |
|  +--------------------+  |
|             |            |
|             |            |
|  +--------------------+  |
|  |        app         |  |
|  |      Nginx         |  |
|  +--------------------+  |
|                          |
+--------------------------+
```

O Docker Compose cria uma rede padrão para o projeto e conecta os serviços a ela.

Por padrão, essa rede recebe um nome baseado no nome do projeto, seguido de `_default`.

Na nossa prática, a rede criada foi:

```text
projeto-compose_default
```

### 6.2. Resolução automática de nomes

Assim como vimos na aula anterior, o Docker disponibiliza resolução automática de nomes por meio do DNS interno.

Isso significa que um serviço consegue localizar outro utilizando o nome do serviço, sem precisar descobrir manualmente seu endereço IP.

No nosso exemplo:

```text
web → app
```

O serviço `web` consegue acessar o serviço `app` utilizando seu nome.

Essa funcionalidade facilita a comunicação entre componentes da aplicação, mesmo quando os endereços IP dos containers mudam.

### 6.3. Nome do serviço x nome do container

No Docker Compose, é importante diferenciar:

- **Nome do serviço:** identificador utilizado na configuração e na comunicação interna entre serviços.
- **Nome do container:** nome atribuído à instância do container, que pode ser definido por `container_name`.

Na nossa prática:

| Serviço | Nome do container |
|---|---|
| `web` | `compose-web` |
| `app` | `compose-app` |

Para a comunicação entre serviços na rede padrão do Compose, utilizamos preferencialmente os nomes dos serviços.

## 7. Validando o arquivo de configuração

Antes de executar a aplicação, utilizamos:

```powershell
docker compose config
```

Esse comando interpreta e apresenta a configuração final do arquivo Compose.

Ele ajuda a identificar problemas de sintaxe, indentação e configuração antes de iniciar os serviços.

O resultado confirmou os dois serviços:

- `web`
- `app`

Também foi possível observar a criação da rede padrão:

```text
projeto-compose_default
```

### 7.1. Por que validar antes de executar?

A validação é uma etapa importante porque permite identificar problemas na configuração antes de iniciar os containers.

Por exemplo:

- Erros de indentação no YAML.
- Propriedades escritas incorretamente.
- Valores inválidos.
- Problemas na estrutura do arquivo.

Assim, conseguimos corrigir possíveis erros antes de executar a aplicação.

## 8. Executando a aplicação

Depois de configurar e validar o arquivo, podemos iniciar os serviços.

Para criar e iniciar os dois serviços, utilizamos:

```powershell
docker compose up -d
```

### 8.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker compose` | Chama a ferramenta Docker Compose. |
| `up` | Cria e inicia os serviços definidos no arquivo. |
| `-d` | Executa os containers em segundo plano. |

Durante a execução, o Docker Compose verifica os recursos necessários, obtém as imagens caso não estejam disponíveis localmente, cria os containers e conecta os serviços à rede do projeto.

### 8.2. Verificando os serviços

Depois, verificamos os serviços com:

```powershell
docker compose ps
```

**Resultado observado:**

| Serviço | Container | Status | Porta |
|---|---|---|---|
| `web` | `compose-web` | Up | `8080 → 80` |
| `app` | `compose-app` | Up | `80` interna |

Os dois serviços foram iniciados corretamente.

O comando `docker compose ps` permite acompanhar os containers associados ao projeto e verificar seus estados.

## 9. Testando a aplicação

Para verificar o funcionamento do serviço `web`, acessamos no navegador:

```text
http://localhost:8080
```

A página padrão do Nginx foi exibida, confirmando que o serviço estava funcionando.

Isso aconteceu porque a porta 8080 do computador estava mapeada para a porta 80 do container `web`.

### 9.1. O que esse teste comprovou?

O teste demonstrou que:

- O container do serviço `web` foi iniciado.
- O servidor Nginx estava funcionando.
- A porta foi publicada corretamente.
- O computador conseguiu acessar o serviço por meio do navegador.

## 10. Testando a comunicação entre serviços

Além de verificar o acesso externo, também testamos a comunicação interna entre os dois serviços.

Para verificar se o serviço `web` conseguia acessar o serviço `app`, executamos:

```powershell
docker compose exec web curl http://app
```

O comando realizou uma requisição HTTP para o serviço `app`.

**Resultado:**

Foi retornado o HTML da página padrão do Nginx, incluindo a mensagem:

```html
<h1>Welcome to nginx!</h1>
```

Isso comprovou que:

1. Os serviços estavam conectados à mesma rede.
2. O DNS interno conseguiu resolver o nome `app`.
3. O serviço `web` conseguiu alcançar o serviço `app`.
4. O Nginx do serviço `app` recebeu e respondeu à requisição HTTP.

### 10.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker compose exec` | Executa um comando dentro de um serviço em funcionamento. |
| `web` | Identifica o serviço no qual o comando será executado. |
| `curl` | Ferramenta utilizada para realizar requisições HTTP. |
| `http://app` | Endereço do serviço que queremos acessar. |

O comando `docker compose exec` é semelhante ao `docker exec`, mas utiliza o nome do serviço definido no arquivo Compose.

### 10.2. Por que não precisamos publicar a porta 80 do serviço app?

Não foi necessário configurar `ports` no serviço `app`.

Isso aconteceu porque a comunicação foi realizada internamente pela rede do Docker Compose.

O serviço `web` conseguiu acessar o Nginx do serviço `app` diretamente pela porta 80 do container.

É importante lembrar:

- `ports` publica portas para acesso externo pelo host.
- A comunicação interna entre serviços utiliza a rede Docker e as portas internas dos containers.

Essa separação é útil para manter serviços internos menos expostos.

## 11. Principais comandos do Docker Compose

O Docker Compose oferece diversos comandos para administrar os serviços de uma aplicação.

| Comando | Função |
|---|---|
| `docker compose up` | Cria e inicia os serviços. |
| `docker compose up -d` | Inicia os serviços em segundo plano. |
| `docker compose ps` | Lista os containers associados ao projeto. |
| `docker compose config` | Valida e apresenta a configuração interpretada. |
| `docker compose logs` | Exibe os logs dos serviços. |
| `docker compose logs -f` | Acompanha os logs em tempo real. |
| `docker compose exec` | Executa um comando em um serviço em funcionamento. |
| `docker compose stop` | Para os serviços sem removê-los. |
| `docker compose start` | Inicia novamente os serviços parados. |
| `docker compose restart` | Reinicia os serviços. |
| `docker compose down` | Para e remove os containers e a rede padrão do projeto. |

### 11.1. Diferença entre stop, start e down

Esses comandos possuem funções diferentes e é importante saber quando utilizar cada um.

**`docker compose stop`**

Interrompe os containers, mas mantém os recursos criados.

Podemos utilizar esse comando quando queremos apenas parar temporariamente a aplicação.

**`docker compose start`**

Inicia novamente os containers que foram parados anteriormente.

É útil quando queremos retomar a execução sem precisar recriar os containers.

**`docker compose down`**

Interrompe e remove os containers e a rede padrão do projeto.

É utilizado quando queremos encerrar a aplicação e remover os recursos associados à execução.

Por padrão, `docker compose down` não remove as imagens nem os volumes nomeados.

## 12. Volumes e persistência no Docker Compose

Além de configurar serviços e redes, o Docker Compose também permite definir volumes para armazenar dados de maneira persistente.

Por exemplo, uma aplicação que utiliza MySQL pode precisar preservar os dados do banco mesmo quando o container for removido e recriado.

Podemos declarar um volume no arquivo Compose e conectá-lo ao serviço correspondente.

Exemplo conceitual:

```yaml
services:
  banco:
    image: mysql:8.4
    volumes:
      - dados_mysql:/var/lib/mysql

volumes:
  dados_mysql:
```

Nesse exemplo:

- `banco` define o serviço do MySQL.
- `dados_mysql:/var/lib/mysql` conecta o volume ao diretório de armazenamento do banco.
- A seção `volumes` declara o volume utilizado pelo projeto.

O volume é gerenciado pelo Docker e permite preservar os dados independentemente do ciclo de vida do container.

**Ponto de atenção:** volumes nomeados não são removidos por padrão com `docker compose down`. A opção `-v` pode removê-los, portanto deve ser utilizada com cuidado.

## 13. Boas práticas com Docker Compose

Ao trabalhar com Docker Compose, algumas práticas ajudam a manter os projetos organizados e seguros.

- **Organizar os serviços:** utilizar nomes claros e descritivos para cada componente.
- **Manter o arquivo YAML organizado:** respeitar a indentação e separar corretamente os serviços.
- **Validar a configuração:** utilizar `docker compose config` antes de iniciar aplicações.
- **Evitar expor portas desnecessárias:** publicar somente os serviços que precisam de acesso externo.
- **Utilizar volumes para dados persistentes:** especialmente em bancos de dados.
- **Evitar credenciais diretamente no arquivo:** utilizar mecanismos apropriados para gerenciar informações sensíveis.
- **Evitar depender de `latest` em ambientes controlados:** preferir versões específicas de imagens para obter maior previsibilidade.
- **Acompanhar os logs:** utilizar `docker compose logs` para investigar problemas.
- **Organizar projetos separadamente:** manter cada aplicação em seu próprio diretório e arquivo Compose.

## 14. Limpando o ambiente

Após concluir os testes, encerramos a aplicação utilizando:

```powershell
docker compose down
```

Depois, verificamos os containers:

```powershell
docker compose ps
```

E também:

```powershell
docker ps -a
```

As duas consultas retornaram vazias, confirmando que os containers do projeto foram removidos.

A rede padrão criada para o projeto também foi removida.

**Importante:** o comando `docker compose down` não significa que todos os recursos relacionados à aplicação foram excluídos. Imagens e volumes nomeados permanecem por padrão.

## 15. Resumo da aula

- Docker Compose permite gerenciar aplicações com múltiplos containers.
- O arquivo `compose.yaml` descreve os serviços e suas configurações.
- Conhecemos elementos como `services`, `image`, `container_name`, `ports`, `volumes` e `networks`.
- Um serviço representa uma definição de execução, enquanto um container é uma instância criada a partir dela.
- O Compose cria automaticamente uma rede padrão para o projeto.
- Os serviços conseguem se comunicar utilizando seus nomes por meio do DNS interno.
- `docker compose config` valida e apresenta a configuração interpretada.
- `docker compose up -d` cria e inicia os serviços em segundo plano.
- `docker compose ps` permite verificar os containers do projeto.
- `docker compose exec` executa comandos dentro de um serviço em funcionamento.
- A comunicação interna entre serviços não exige publicação de portas com `ports`.
- `docker compose stop` interrompe os serviços sem removê-los.
- `docker compose start` inicia novamente os serviços parados.
- `docker compose down` remove os containers e a rede padrão do projeto.
- Volumes podem ser utilizados para preservar dados mesmo após a remoção dos containers.

## 16. Conclusão

O Docker Compose facilita o gerenciamento de aplicações que dependem de múltiplos containers, permitindo definir seus serviços, configurações, redes e volumes em um único arquivo.

Nesta aula, aprendemos a verificar a instalação do Compose, criar um projeto com dois serviços Nginx, validar a configuração YAML e iniciar os containers utilizando um único comando.

Também testamos o acesso externo pelo navegador e a comunicação interna entre serviços por meio do DNS disponibilizado pelo Docker.

Com esses conhecimentos, temos uma base importante para criar ambientes mais completos, como aplicações PHP conectadas a bancos de dados MySQL, utilizando Docker Compose para organizar e gerenciar todos os componentes.