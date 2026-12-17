# 🐳₊˚⊹ Aula 10 - Comunicação entre containers

> 🌷 Aprendendo a conectar containers por meio das redes Docker, integrar uma aplicação Python a um banco de dados MySQL e utilizar o Docker Compose para gerenciar múltiplos serviços.

---

## 1. Introdução à comunicação entre containers

Em projetos que utilizam Docker, é comum que uma aplicação seja dividida em diferentes serviços, cada um executando em seu próprio container.

Por exemplo, uma aplicação pode possuir:

- Um container responsável pelo backend;
- Um container responsável pelo banco de dados;
- Um container responsável pelo servidor web.

Para que esses serviços trabalhem juntos, é necessário permitir a comunicação entre seus containers.

O Docker oferece redes virtuais que possibilitam essa comunicação de maneira organizada e isolada.

Nesta aula, aprofundamos o uso das redes Docker e desenvolvemos uma aplicação Python que se conecta a um banco de dados MySQL.

### 1.1. Por que separar uma aplicação em containers?

Separar uma aplicação em diferentes containers permite que cada componente tenha sua própria responsabilidade.

Por exemplo:

| Serviço | Responsabilidade |
|---|---|
| Aplicação Python | Executar a lógica do sistema. |
| MySQL | Armazenar e gerenciar os dados. |
| Servidor web | Receber e encaminhar requisições HTTP. |

Essa organização facilita a manutenção, a atualização e o gerenciamento dos componentes.

Entretanto, para que a aplicação funcione corretamente, os serviços precisam conseguir se comunicar.

## 2. Revisando as redes do Docker

Na Aula 06, aprendemos que os containers podem se comunicar por meio de uma rede Docker.

Quando utilizamos o Docker Compose, uma rede padrão é criada automaticamente para os serviços definidos no arquivo `compose.yaml`.

Essa rede permite que os containers se comuniquem utilizando os nomes dos serviços como endereços.

### 2.1. Comunicação pelo nome do serviço

No projeto da Aula 09, tínhamos um serviço chamado `db`, responsável pelo MySQL.

Por isso, outros containers conectados à mesma rede poderiam acessar o banco utilizando o endereço:

```text
db:3306
```

Nesse endereço:

- `db`: nome do serviço no Docker Compose;
- `3306`: porta utilizada pelo MySQL.

**Observação:** dentro de uma rede Docker, utilizamos o nome do serviço para localizar outro container, em vez de depender diretamente de seu endereço IP.

### 2.2. Como funciona a comunicação?

Podemos representar a comunicação entre os serviços da seguinte maneira:

```text
+----------------------------------+
|           Rede Docker            |
|                                  |
|  +----------------------------+  |
|  |      Aplicação Python      |  |
|  |                            |  |
|  |       DB_HOST=db           |  |
|  +-------------+--------------+  |
|                |                 |
|                | db:3306         |
|                |                 |
|  +-------------v--------------+  |
|  |          MySQL             |  |
|  |                            |  |
|  |        Porta 3306          |  |
|  +----------------------------+  |
|                                  |
+----------------------------------+
```

A aplicação Python não precisa conhecer o endereço IP do container MySQL. O DNS interno do Docker resolve o nome `db` para o endereço correspondente.

Isso torna a comunicação mais simples e evita depender de endereços IP que podem mudar quando os containers são recriados.

## 3. Testando a comunicação com o MySQL

Antes de desenvolver nossa aplicação Python, realizamos alguns testes para verificar a comunicação com o banco de dados da Aula 09.

### 3.1. Conferindo o container MySQL

Primeiro, verificamos se o banco estava em execução:

```powershell
docker compose ps
```

O container `mysql-estudos` estava em execução, disponibilizando a porta `3306`.

Esse comando permite verificar o estado dos serviços associados ao projeto Compose.

### 3.2. Consultando o hostname do container

Para verificar a identificação do container MySQL, utilizamos:

```powershell
docker compose exec db mysql -u aluna -p -e "SELECT @@hostname;"
```

O comando retornou um hostname gerado pelo Docker para o container.

O comando `@@hostname` consulta uma variável de sistema do MySQL que informa o hostname utilizado pelo servidor.

### 3.3. Testando a resolução DNS

Em seguida, utilizamos o BusyBox para consultar o endereço do serviço `db`:

```powershell
docker run --rm --network aula-09_default busybox nslookup db
```

O resultado mostrou que o nome `db` foi resolvido para o endereço IP `172.18.0.2`.

Também identificamos o servidor DNS interno do Docker:

```text
127.0.0.11
```

Isso demonstrou que o Docker possui um serviço DNS interno para resolver os nomes dos serviços na rede.

### 3.4. Testando a porta do MySQL

Para verificar se a porta `3306` estava acessível, executamos:

```powershell
docker run --rm --network aula-09_default busybox nc -zvw 3 db 3306
```

O resultado confirmou que a porta estava aberta:

```text
db (172.18.0.2:3306) open
```

O comando utiliza o `nc` (Netcat) para verificar se é possível estabelecer uma conexão TCP com o endereço e a porta informados.

Isso confirma a disponibilidade da porta, mas ainda não comprova que as credenciais estão corretas ou que a autenticação no MySQL funciona.

### 3.5. Testando uma conexão real com o banco

Por fim, utilizamos outro container com a imagem do MySQL para estabelecer uma conexão:

```powershell
docker run --rm -it --network aula-09_default mysql:8.4 mysql -h db -P 3306 -u aluna -p
```

Após informar a senha, conseguimos acessar o MySQL e executar consultas SQL.

Nesse comando:

| Parâmetro | Função |
|---|---|
| `--rm` | Remove o container temporário depois que ele termina. |
| `-it` | Permite interação com o terminal. |
| `--network` | Conecta o container à rede especificada. |
| `mysql:8.4` | Imagem utilizada para criar o container. |
| `-h db` | Define o endereço do servidor MySQL. |
| `-P 3306` | Define a porta do servidor. |
| `-u aluna` | Informa o usuário utilizado na conexão. |
| `-p` | Solicita a senha do usuário. |

Os testes confirmaram que:

1. O serviço `db` podia ser localizado pelo DNS do Docker;
2. A porta `3306` estava acessível;
3. Era possível estabelecer uma conexão com o servidor MySQL a partir de outro container.

**Observação:** utilizamos `--network aula-09_default` para conectar os containers temporários à rede criada pelo projeto da Aula 09.

## 4. Criando o projeto da Aula 10

Depois de confirmar a comunicação entre containers, começamos a desenvolver uma aplicação Python integrada ao MySQL.

Criamos uma pasta chamada `aula-10` para organizar o projeto.

A estrutura ficou assim:

```text
aula-10/
├── .env
├── .env.example
├── compose.yaml
├── Dockerfile
└── app/
    ├── app.py
    └── requirements.txt
```

### 4.1. Entendendo os arquivos

| Arquivo | Função |
|---|---|
| `.env` | Armazena as variáveis utilizadas na configuração do projeto. |
| `.env.example` | Apresenta um modelo das variáveis necessárias, sem utilizar as senhas reais. |
| `compose.yaml` | Define os serviços e as configurações dos containers. |
| `Dockerfile` | Contém as instruções para construir a imagem da aplicação Python. |
| `app.py` | Contém o código da aplicação. |
| `requirements.txt` | Lista as dependências Python necessárias. |

Cada arquivo possui uma responsabilidade específica, permitindo separar as configurações, o código da aplicação e a infraestrutura.

## 5. Configurando as variáveis de ambiente

Criamos o arquivo `.env` para armazenar as configurações de conexão com o banco de dados.

**Conteúdo do arquivo `.env`:**

```env
DB_HOST=db
MYSQL_DATABASE=estudos_docker
MYSQL_USER=aluna
MYSQL_PASSWORD=senha_aluna_estudo
MYSQL_ROOT_PASSWORD=senha_root_estudo
```

### 5.1. Entendendo as variáveis

| Variável | Função |
|---|---|
| `DB_HOST` | Define o endereço do serviço MySQL utilizado pela aplicação. |
| `MYSQL_DATABASE` | Informa o banco de dados utilizado pela aplicação e pela inicialização do MySQL. |
| `MYSQL_USER` | Define o usuário utilizado na conexão. |
| `MYSQL_PASSWORD` | Armazena a senha do usuário. |
| `MYSQL_ROOT_PASSWORD` | Define a senha do usuário administrador do MySQL durante a inicialização de um banco novo. |

O valor `db` em `DB_HOST` corresponde ao nome do serviço MySQL definido no Docker Compose.

### 5.2. Como o Docker Compose utiliza o arquivo .env?

O Docker Compose pode utilizar um arquivo `.env` localizado no diretório do projeto para substituir variáveis presentes no arquivo `compose.yaml`.

Por exemplo:

```yaml
environment:
  MYSQL_DATABASE: ${MYSQL_DATABASE}
```

Nesse caso, `${MYSQL_DATABASE}` é substituído pelo valor correspondente encontrado no arquivo `.env`.

É importante diferenciar esse comportamento de `env_file`.

- `.env`: fornece valores para a interpolação das configurações do Compose.
- `env_file`: disponibiliza as variáveis do arquivo no ambiente do container.
- `environment`: define diretamente as variáveis que serão disponibilizadas ao container.

O arquivo `.env` não é automaticamente disponibilizado dentro de todos os containers apenas por existir no projeto.

### 5.3. Arquivo .env.example

Também criamos um arquivo `.env.example` para documentar as variáveis necessárias ao funcionamento do projeto.

```env
DB_HOST=db
MYSQL_DATABASE=estudos_docker
MYSQL_USER=aluna
MYSQL_PASSWORD=sua_senha_aqui
MYSQL_ROOT_PASSWORD=sua_senha_root_aqui
```

Esse arquivo funciona como um modelo para outras pessoas configurarem o projeto.

**Observação:** o arquivo `.env` contém credenciais e não deve ser publicado no GitHub. Como já configuramos o `.gitignore` na raiz do repositório, ele é ignorado pelo Git.

O `.env.example`, por outro lado, pode ser versionado porque contém apenas valores ilustrativos.

## 6. Desenvolvendo a aplicação Python

Para permitir que a aplicação se conectasse ao MySQL, utilizamos a biblioteca **PyMySQL**.

### 6.1. Arquivo requirements.txt

Criamos o arquivo `app/requirements.txt` com a dependência:

```text
PyMySQL
```

Essa biblioteca permite que programas Python estabeleçam conexões com bancos de dados MySQL e executem consultas SQL.

O arquivo `requirements.txt` é utilizado pelo gerenciador de pacotes `pip` para instalar as dependências necessárias ao projeto.

### 6.2. Arquivo app.py

Em seguida, desenvolvemos a aplicação Python:

```python
import os  # Acessa variáveis de ambiente
import pymysql  # Realiza a conexão
import time  # Permite aguardar alguns segundos

# Configurações de conexão com o banco de dados
# Recupera os dados de conexão sem deixar as credenciais escritas diretamente no código
DB_HOST = os.getenv("DB_HOST")
DB_USER = os.getenv("MYSQL_USER")
DB_PASSWORD = os.getenv("MYSQL_PASSWORD")
DB_NAME = os.getenv("MYSQL_DATABASE")

# Estabelece a conexão com o MySQL
def conectar():
    conexao = pymysql.connect(
        host=DB_HOST,
        user=DB_USER,
        password=DB_PASSWORD,
        database=DB_NAME,
        port=3306
    )
    return conexao

# Aguarda o banco de dados estar disponível
# Tenta conectar novamente a cada três segundos caso o banco ainda não esteja disponível
while True:
    try:
        conexao = conectar()
        print("Conexão com o MySQL estabelecida!")

        cursor = conexao.cursor()

        # Recupera os registros da tabela
        cursor.execute("SELECT * FROM beneficiarios;")

        # Retorna os registros encontrados
        resultados = cursor.fetchall()

        print("\nBeneficiários cadastrados:")

        for beneficiario in resultados:
            print(beneficiario)

        # Fecha o cursor e a conexão depois da consulta
        cursor.close()
        conexao.close()
        break

    except pymysql.MySQLError as erro:
        print(f"Aguardando MySQL... {erro}")
        time.sleep(3)
```

### 6.3. Entendendo o código

| Elemento | Função |
|---|---|
| `os` | Permite acessar variáveis de ambiente. |
| `pymysql` | Permite estabelecer a conexão com o MySQL. |
| `time` | Permite controlar o intervalo entre as tentativas de conexão. |
| `os.getenv()` | Recupera o valor de uma variável de ambiente. |
| `pymysql.connect()` | Estabelece a conexão com o banco de dados. |
| `cursor()` | Cria um cursor para executar comandos SQL. |
| `execute()` | Executa uma consulta SQL. |
| `fetchall()` | Recupera todos os registros retornados pela consulta. |
| `close()` | Encerra o cursor ou a conexão. |
| `time.sleep(3)` | Aguarda três segundos antes de tentar novamente. |

### 6.4. Entendendo a lógica de conexão

A aplicação utiliza um laço `while` para tentar estabelecer a conexão com o MySQL.

Caso o banco ainda não esteja disponível, ocorre uma exceção que é tratada pelo `except`.

Nesse caso, a aplicação apresenta uma mensagem informando que está aguardando o MySQL e realiza uma nova tentativa após três segundos.

Quando a conexão é estabelecida, a aplicação:

1. Cria um cursor;
2. Executa uma consulta na tabela `beneficiarios`;
3. Recupera os registros encontrados;
4. Exibe os resultados no terminal;
5. Fecha o cursor e a conexão;
6. Encerra o laço com `break`.

### 6.5. O que são cursor e conexão?

Esses dois elementos possuem funções diferentes:

- **Conexão:** representa a comunicação estabelecida entre a aplicação Python e o servidor MySQL.
- **Cursor:** permite enviar comandos SQL ao banco e recuperar os resultados.

Podemos imaginar a conexão como o canal de comunicação e o cursor como o recurso utilizado para enviar as consultas por esse canal.

### 6.6. Tratamento de erros

O bloco `try/except` permite tratar erros que podem ocorrer durante a conexão ou execução das operações no MySQL.

Na nossa aplicação, utilizamos:

```python
except pymysql.MySQLError as erro:
    print(f"Aguardando MySQL... {erro}")
    time.sleep(3)
```

Isso evita que a aplicação simplesmente encerre sua execução diante de um erro de conexão.

Entretanto, o tratamento apresentado foi pensado para uma prática de aprendizado. Em aplicações maiores, é importante diferenciar erros temporários de problemas permanentes, como credenciais incorretas, banco inexistente ou tabela ausente.

## 7. Criando o Dockerfile da aplicação

Para construir a imagem da aplicação Python, criamos um arquivo chamado `Dockerfile` na pasta `aula-10`.

**Conteúdo do Dockerfile:**

```dockerfile
# Utiliza uma imagem oficial do Python como base
FROM python:3.12-slim

# Define o diretório de trabalho dentro do container
WORKDIR /app

# Copia o arquivo de dependências para dentro do container
COPY app/requirements.txt .

# Instala as dependências necessárias
RUN pip install --no-cache-dir -r requirements.txt

# Copia o código da aplicação para dentro do container
COPY app/ .

# Define o comando executado quando o container iniciar
CMD ["python", "app.py"]
```

### 7.1. Entendendo as instruções

| Instrução | Função |
|---|---|
| `FROM` | Define a imagem base do Python. |
| `WORKDIR` | Define o diretório de trabalho dentro do container. |
| `COPY` | Copia arquivos do computador para dentro da imagem. |
| `RUN` | Executa comandos durante a construção da imagem. |
| `CMD` | Define o comando padrão executado quando o container inicia. |

Utilizamos a imagem `python:3.12-slim` como base, instalamos a biblioteca PyMySQL e copiamos o código da aplicação para dentro da imagem.

### 7.2. Como funciona a construção?

O Docker utiliza as instruções do Dockerfile para construir uma imagem que contém o ambiente necessário para executar a aplicação.

Podemos representar o processo assim:

```text
Dockerfile
    |
    v
docker compose build
    |
    v
Imagem da aplicação Python
    |
    v
Container da aplicação
    |
    v
Execução do app.py
```

A imagem construída contém o interpretador Python, as dependências instaladas e os arquivos necessários para executar o programa.

## 8. Configurando os serviços no Docker Compose

Com a aplicação preparada, criamos o arquivo `compose.yaml` para gerenciar os dois serviços: MySQL e Python.

**Conteúdo do arquivo `compose.yaml`:**

```yaml
services:
  # Serviço responsável pelo banco de dados
  db:
    # Imagem oficial do MySQL, versão 8.4
    image: mysql:8.4

    # Nome personalizado do container
    container_name: mysql-aula10

    # Reinicia automaticamente, exceto quando parado manualmente
    restart: unless-stopped

    # Carrega as configurações do arquivo .env
    env_file:
      - .env

    # Mapeia a porta 3306 do computador para o container
    ports:
      - "3306:3306"

    # Utiliza o volume da Aula 09 para preservar os dados
    volumes:
      - mysql_data:/var/lib/mysql

    # Verifica se o MySQL está pronto para receber conexões
    healthcheck:
      # Comando utilizado para verificar a saúde do MySQL
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 30s

  # Serviço responsável pela aplicação Python
  app:
    # Constrói a imagem utilizando o Dockerfile do projeto
    build:
      context: .
      dockerfile: Dockerfile

    # Nome personalizado do container
    container_name: app-aula10

    # Reinicia a aplicação caso ela falhe
    restart: on-failure

    # Disponibiliza somente as variáveis necessárias à aplicação
    environment:
      DB_HOST: db
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}

    # Aguarda o MySQL ficar saudável antes de iniciar
    depends_on:
      db:
        condition: service_healthy

# Declaração dos volumes utilizados pelo projeto
volumes:
  mysql_data:
    # Informa que o volume já existe e não deve ser criado novamente
    external: true

    # Nome exato do volume criado na Aula 09
    name: aula-09_mysql_data
```

### 8.1. Entendendo a configuração

| Configuração | Função |
|---|---|
| `services` | Define os serviços do projeto. |
| `db` | Identifica o serviço responsável pelo MySQL. |
| `app` | Identifica o serviço responsável pela aplicação Python. |
| `image` | Define a imagem utilizada pelo serviço. |
| `build` | Informa como a imagem da aplicação será construída. |
| `container_name` | Define um nome personalizado para o container. |
| `restart` | Define a política de reinicialização do container. |
| `env_file` | Carrega as variáveis do arquivo `.env` no serviço MySQL. |
| `environment` | Define as variáveis de ambiente disponibilizadas à aplicação. |
| `ports` | Publica a porta do MySQL no computador. |
| `volumes` | Associa um volume ao diretório de dados do banco. |
| `healthcheck` | Verifica se o serviço MySQL está saudável. |
| `depends_on` | Define a dependência entre os serviços. |

### 8.2. Entendendo o healthcheck

O `healthcheck` permite verificar se o MySQL está pronto para receber conexões.

Utilizamos o comando `mysqladmin ping` para verificar a disponibilidade do servidor.

Também definimos:

- `interval`: intervalo entre as verificações;
- `timeout`: tempo máximo permitido para cada verificação;
- `retries`: quantidade de tentativas antes de considerar a verificação malsucedida;
- `start_period`: período inicial concedido ao serviço para iniciar.

O resultado da verificação permite que o Docker classifique o estado do container como:

- `starting`: período inicial ou verificações ainda não concluídas;
- `healthy`: verificação bem-sucedida;
- `unhealthy`: verificações malsucedidas conforme os critérios configurados.

**Ponto de atenção:** o `mysqladmin ping` verifica a disponibilidade do servidor MySQL, mas não substitui um teste completo da aplicação com as credenciais e permissões que ela utiliza.

### 8.3. Entendendo o depends_on

A configuração:

```yaml
depends_on:
  db:
    condition: service_healthy
```

indica que a aplicação deve aguardar até que o serviço `db` seja considerado saudável pelo healthcheck.

Isso é importante porque iniciar um container não significa necessariamente que a aplicação dentro dele já esteja pronta para receber conexões.

**Observação:** o `depends_on` com `service_healthy` ajuda a controlar a ordem de inicialização, enquanto o código Python também possui tentativas de reconexão como proteção adicional.

### 8.4. Entendendo as políticas de reinicialização

Utilizamos duas políticas diferentes:

```yaml
restart: unless-stopped
```

No MySQL, essa política permite que o container seja reiniciado automaticamente, exceto quando tiver sido parado manualmente.

Na aplicação Python, utilizamos:

```yaml
restart: on-failure
```

Essa política permite que o container seja reiniciado quando o processo terminar com erro, ou seja, com código de saída diferente de zero.

Como nosso programa termina normalmente após executar a consulta, ele apresenta código de saída `0` e não precisa ser reiniciado.

### 8.5. Reutilizando o volume da Aula 09

Nesta prática, decidimos utilizar o mesmo volume criado anteriormente:

```yaml
volumes:
  mysql_data:
    external: true
    name: aula-09_mysql_data
```

A opção `external: true` informa ao Docker Compose que o volume já existe e deve ser utilizado, em vez de criar um novo.

Assim, conseguimos acessar os dados cadastrados durante a Aula 09.

#### Cuidados ao reutilizar volumes de banco de dados

Um volume utilizado pelo MySQL contém os arquivos físicos que armazenam os dados do banco.

Por isso, é importante ter alguns cuidados:

- O volume externo precisa existir antes de iniciar o projeto.
- O nome informado precisa corresponder exatamente ao volume existente.
- O volume precisa conter dados compatíveis com a versão e a configuração do MySQL.
- Não devemos executar dois servidores MySQL simultaneamente utilizando o mesmo diretório de dados.

**Atenção:** antes de iniciar o MySQL da Aula 10 com o volume da Aula 09, o container anterior deve estar parado e não pode continuar utilizando esse volume. Dois servidores MySQL acessando simultaneamente os mesmos arquivos de dados podem provocar corrupção e outros problemas.

Também é importante lembrar que o MySQL utiliza as variáveis de inicialização, como `MYSQL_DATABASE`, `MYSQL_USER` e `MYSQL_PASSWORD`, principalmente quando inicializa um diretório de dados vazio. Ao reutilizar um volume já inicializado, alterar essas variáveis no `.env` não recria automaticamente o banco ou modifica usuários e senhas existentes.

## 9. Construindo e iniciando os serviços

Com os arquivos preparados, validamos a configuração:

```powershell
docker compose config
```

O comando apresentou a configuração final interpretada pelo Docker Compose, permitindo conferir os serviços, as variáveis de ambiente, as dependências e o volume utilizado.

Em seguida, construímos a imagem da aplicação e iniciamos os serviços:

```powershell
docker compose up -d --build
```

### 9.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker compose up` | Cria e inicia os serviços definidos no Compose. |
| `-d` | Executa os containers em segundo plano. |
| `--build` | Constrói ou atualiza as imagens antes de iniciar os serviços. |

Durante a inicialização, o Docker Compose:

1. Criou a rede padrão do projeto;
2. Utilizou o volume externo `aula-09_mysql_data`;
3. Iniciou o serviço MySQL;
4. Verificou a saúde do banco de dados;
5. Iniciou a aplicação Python após o MySQL ficar saudável.

### 9.2. Conferindo os containers

Utilizamos:

```powershell
docker compose ps
```

Como a aplicação Python executa uma consulta e termina, também utilizamos:

```powershell
docker compose ps -a
```

O resultado mostrou:

- `mysql-aula10`: em execução e com status `healthy`;
- `app-aula10`: finalizado com código de saída `0`.

**Observação:** o status `Exited (0)` da aplicação Python não representa um erro. Como o programa foi desenvolvido para executar uma consulta, apresentar os resultados e encerrar, ele termina normalmente após concluir sua tarefa.

## 10. Verificando os resultados da aplicação

Para conferir o que aconteceu durante a execução do programa, consultamos os logs da aplicação:

```powershell
docker compose logs app
```

O resultado foi:

```text
app-aula10  | Conexão com o MySQL estabelecida!
app-aula10  |
app-aula10  | Beneficiários cadastrados:
app-aula10  | (2, 'Maria Souza', 'Tres Lagoas')
```

Isso confirmou que a aplicação Python conseguiu:

1. Localizar o serviço MySQL pelo nome `db`;
2. Estabelecer uma conexão com o banco;
3. Executar a consulta SQL;
4. Recuperar os registros da tabela `beneficiarios`;
5. Exibir os resultados no terminal.

### 10.1. Conferindo os logs do MySQL

Também verificamos os logs do banco:

```powershell
docker compose logs db
```

Entre as mensagens apresentadas, encontramos:

```text
ready for connections. Version: '8.4.13'
```

Essa mensagem confirmou que o servidor MySQL estava pronto para receber conexões.

### 10.2. O que são logs?

Logs são registros de eventos e mensagens gerados por uma aplicação ou serviço durante sua execução.

Eles são importantes para:

- Acompanhar o funcionamento de um serviço.
- Identificar erros e falhas.
- Verificar se uma operação foi executada.
- Investigar problemas de comunicação.
- Entender o comportamento de uma aplicação.

No Docker Compose, podemos consultar os logs de um serviço específico ou de todos os serviços do projeto.

## 11. Confirmando a persistência dos dados

Como reutilizamos o volume da Aula 09, também verificamos se os registros continuavam disponíveis.

Executamos:

```powershell
docker compose exec db mysql -u aluna -p -D estudos_docker -e "SELECT * FROM beneficiarios;"
```

### 11.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker compose exec` | Executa um comando dentro de um container em execução. |
| `db` | Identifica o serviço MySQL. |
| `mysql` | Inicia o cliente de linha de comando do MySQL. |
| `-u aluna` | Informa o usuário utilizado na conexão. |
| `-p` | Solicita a senha do usuário. |
| `-D estudos_docker` | Seleciona o banco de dados utilizado na consulta. |
| `-e` | Permite executar uma instrução SQL diretamente pelo terminal. |

O resultado foi:

```text
+----+-------------+-------------+
| id | nome        | municipio   |
+----+-------------+-------------+
|  2 | Maria Souza | Tres Lagoas |
+----+-------------+-------------+
```

O registro de Maria Souza continuava armazenado, confirmando que o volume da Aula 09 foi reutilizado corretamente.

**Observação:** ao executar uma consulta diretamente pelo terminal, precisamos selecionar o banco de dados com `-D` ou utilizar `USE estudos_docker;` antes da consulta. Caso contrário, o MySQL pode apresentar o erro `No database selected`.

### 11.2. Por que os dados continuaram disponíveis?

Os containers possuem um ciclo de vida independente dos volumes.

Isso significa que podemos remover e recriar um container sem necessariamente perder os dados armazenados em um volume persistente.

No nosso projeto:

- O container MySQL executa o servidor de banco de dados.
- O volume externo armazena os arquivos de dados.
- A aplicação Python consulta as informações armazenadas no banco.

Essa separação é fundamental para evitar que a remoção de um container provoque a perda dos dados da aplicação.

## 12. Entendendo a arquitetura do projeto

Ao finalizar a prática, conseguimos visualizar como os diferentes componentes trabalham juntos.

```text
                  DOCKER COMPOSE
                        |
              Rede: aula-10_default
                        |
              +---------+---------+
              |                   |
              v                   v
       +-------------+     +-------------+
       |  Container  |     |  Container  |
       |   Python    |---->|    MySQL    |
       |             |     |             |
       |   app.py    |     | Porta 3306  |
       +-------------+     +------+------+
                                  |
                                  v
                         +----------------+
                         | Volume externo |
                         | aula-09_mysql  |
                         | _data          |
                         +----------------+
```

A aplicação Python utiliza o endereço `db` para localizar o MySQL dentro da rede Docker.

O banco de dados, por sua vez, utiliza o volume externo para manter os registros armazenados.

Dessa forma, cada serviço possui sua própria responsabilidade, mas ambos conseguem trabalhar juntos por meio da rede Docker.

### 12.1. Fluxo completo da aplicação

Podemos resumir o funcionamento do projeto da seguinte maneira:

1. O Docker Compose lê o arquivo `compose.yaml`.
2. O serviço MySQL é iniciado utilizando o volume externo.
3. O healthcheck verifica se o MySQL está disponível.
4. Após o serviço ficar saudável, a aplicação Python é iniciada.
5. A aplicação recupera as configurações por meio das variáveis de ambiente.
6. O DNS interno resolve o nome `db`.
7. A aplicação estabelece uma conexão com o MySQL pela porta `3306`.
8. A consulta SQL é executada.
9. Os registros são exibidos nos logs.
10. A aplicação encerra sua execução normalmente.

## 13. Boas práticas e pontos de atenção

Durante o desenvolvimento de aplicações com múltiplos containers, algumas práticas ajudam a manter o ambiente organizado e seguro.

- **Separar responsabilidades:** manter cada serviço responsável por uma função específica.
- **Utilizar nomes de serviços:** preferir o DNS interno do Docker em vez de endereços IP fixos.
- **Proteger credenciais:** manter arquivos `.env` fora do versionamento.
- **Versionar modelos:** utilizar `.env.example` para documentar as variáveis necessárias.
- **Utilizar healthchecks:** verificar se os serviços estão realmente disponíveis.
- **Controlar dependências:** utilizar `depends_on` com `service_healthy` quando a aplicação depender da disponibilidade de outro serviço.
- **Preservar os dados:** utilizar volumes para armazenar informações importantes.
- **Evitar acesso simultâneo ao mesmo diretório de dados:** não executar dois servidores MySQL utilizando o mesmo volume.
- **Consultar logs:** utilizar `docker compose logs` para acompanhar a execução e investigar problemas.
- **Evitar credenciais diretamente no código:** utilizar variáveis de ambiente ou mecanismos apropriados para gerenciar informações sensíveis.

## 14. Resumo da aula

- Redes Docker permitem a comunicação entre containers.
- O Docker possui DNS interno para resolver nomes de serviços.
- Containers conectados à mesma rede podem se comunicar utilizando o nome do serviço.
- O MySQL utiliza a porta `3306`.
- É possível desenvolver aplicações Python que se conectam a bancos de dados MySQL.
- A biblioteca PyMySQL permite estabelecer conexões e executar consultas SQL.
- O Dockerfile permite construir uma imagem personalizada para a aplicação.
- Docker Compose permite gerenciar múltiplos serviços em um mesmo projeto.
- O arquivo `.env` pode fornecer valores para a configuração do Compose e para os containers, conforme a configuração utilizada.
- `healthcheck` verifica se um serviço está saudável.
- `depends_on` com `service_healthy` permite aguardar a disponibilidade do banco antes de iniciar a aplicação.
- Volumes externos permitem reutilizar dados entre diferentes projetos Compose.
- Dois servidores MySQL não devem utilizar simultaneamente o mesmo diretório de dados.
- `docker compose logs` permite acompanhar a execução dos serviços.
- O status `Exited (0)` indica que a aplicação terminou normalmente.

## 15. Conclusão

Nesta aula, aprofundamos nossos conhecimentos sobre a comunicação entre containers e desenvolvemos uma aplicação Python integrada a um banco de dados MySQL.

Aprendemos a utilizar redes Docker para localizar serviços por seus nomes, testar a resolução DNS e verificar a disponibilidade de portas.

Também trabalhamos com PyMySQL, Dockerfile e Docker Compose para construir e executar uma aplicação composta por dois serviços independentes.

Por fim, utilizamos healthchecks para verificar a disponibilidade do banco, depends_on para controlar a inicialização dos serviços e volumes externos para preservar os dados cadastrados anteriormente.

Com esses conhecimentos, temos uma base importante para desenvolver aplicações mais completas, organizadas e integradas utilizando Docker.