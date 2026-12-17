# 🐳₊˚⊹ Aula 09 - Docker Compose com MySQL

> 🌷 Aprendendo a executar um banco de dados MySQL em um container Docker, configurar variáveis de ambiente, manipular dados com SQL e garantir sua persistência utilizando volumes.

---

## 1. Introdução ao MySQL

O **MySQL** é um sistema gerenciador de banco de dados relacional (SGBD) que utiliza SQL (*Structured Query Language*) para criar, consultar e manipular dados.

Em bancos relacionais, as informações são organizadas em tabelas, compostas por linhas e colunas.

Por exemplo, um sistema de cadastro de beneficiários pode possuir uma tabela com informações como identificador, nome e município.

| id | nome | municipio |
|---:|---|---|
| 1 | Ana Silva | Campo Grande |
| 2 | Maria Souza | Dourados |

Cada linha representa um registro, enquanto cada coluna representa uma informação armazenada.

Nesta aula, utilizamos o MySQL dentro de um container Docker, gerenciado pelo Docker Compose.

### 1.1. Por que utilizar MySQL com Docker?

Executar o MySQL em um container permite criar um ambiente de banco de dados sem precisar instalar e configurar o servidor diretamente no computador.

Com Docker, podemos:

- Utilizar versões específicas do MySQL;
- Criar e remover ambientes de banco de dados com facilidade;
- Configurar usuários e bancos por variáveis de ambiente;
- Integrar o banco a outros serviços;
- Preservar os dados utilizando volumes;
- Recriar o container sem necessariamente perder as informações armazenadas.

O Docker Compose facilita esse processo, permitindo definir toda a configuração em um arquivo `compose.yaml`.

## 2. Preparando o projeto

Criamos uma pasta chamada `aula-09` para organizar os arquivos da prática.

A estrutura inicial ficou assim:

```text
aula-09/
├── .env
└── compose.yaml
```

Também baixamos a imagem do MySQL:

```powershell
docker pull mysql:8.4
```

Utilizamos a versão `8.4` para definir uma versão específica da imagem, evitando depender da tag genérica `latest`.

A imagem foi baixada com sucesso e ficou disponível localmente.

### 2.1. O que é uma imagem do MySQL?

Uma imagem Docker contém os arquivos e componentes necessários para executar determinado software.

No nosso caso, a imagem `mysql:8.4` contém o ambiente necessário para executar o servidor MySQL nessa versão.

A partir dela, o Docker consegue criar um container que executa o banco de dados.

É importante diferenciar:

- **Imagem:** modelo utilizado para criar containers.
- **Container:** instância em execução a partir de uma imagem.

Podemos utilizar a mesma imagem para criar diferentes containers, cada um com suas próprias configurações e dados.

## 3. Configurando as variáveis de ambiente

Criamos um arquivo chamado `.env` para armazenar as configurações utilizadas pelo MySQL.

**Conteúdo do arquivo `.env`:**

```env
MYSQL_ROOT_PASSWORD=sua_senha_root
MYSQL_DATABASE=estudos_docker
MYSQL_USER=aluna
MYSQL_PASSWORD=sua_senha_usuario
```

### 3.1. Entendendo as variáveis

| Variável | Função |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Define a senha do usuário administrador `root`. |
| `MYSQL_DATABASE` | Define o banco de dados que será criado durante a inicialização. |
| `MYSQL_USER` | Define um usuário adicional. |
| `MYSQL_PASSWORD` | Define a senha do usuário adicional. |

Essas variáveis são reconhecidas pela imagem oficial do MySQL e utilizadas principalmente durante a inicialização de um diretório de dados vazio.

No nosso projeto:

- O usuário `root` possui permissões administrativas.
- O banco `estudos_docker` será criado na inicialização.
- O usuário `aluna` será criado para utilizar o banco.
- A senha de `aluna` será definida pela variável `MYSQL_PASSWORD`.

### 3.2. Por que utilizar um usuário diferente de root?

O usuário `root` possui privilégios administrativos no MySQL.

Para aplicações e atividades comuns, é preferível utilizar um usuário específico, com permissões adequadas às operações necessárias.

Essa separação segue o princípio do menor privilégio: cada usuário deve possuir somente as permissões necessárias para realizar suas atividades.

### 3.3. Cuidados com o arquivo .env

**Observação:** os valores de senha acima são exemplos. As senhas utilizadas na prática foram apenas credenciais fictícias para o ambiente local.

O arquivo `.env` não deve ser publicado no GitHub, pois pode conter informações sensíveis.

Como já configuramos o `.gitignore` na raiz do repositório, arquivos chamados `.env` são ignorados pelo Git.

Também podemos manter um `.env.example` com os nomes das variáveis necessárias, mas sem credenciais reais.

**Importante:** adicionar `.env` ao `.gitignore` não remove automaticamente arquivos que já tenham sido rastreados ou commitados anteriormente.

## 4. Configurando o Docker Compose

Criamos o arquivo `compose.yaml` com a configuração do serviço MySQL:

```yaml
services:
  db:
    image: mysql:8.4
    container_name: mysql-estudos
    restart: unless-stopped
    env_file:
      - .env
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

### 4.1. Entendendo a configuração

| Configuração | Função |
|---|---|
| `services` | Define os serviços da aplicação. |
| `db` | Nome do serviço MySQL no Compose. |
| `image` | Define a imagem utilizada pelo container. |
| `container_name` | Define o nome do container. |
| `restart: unless-stopped` | Reinicia o container automaticamente, exceto quando ele é parado manualmente. |
| `env_file` | Informa o arquivo que contém as variáveis de ambiente. |
| `ports` | Publica a porta do container no computador. |
| `volumes` | Associa um volume persistente ao diretório de dados do MySQL. |

### 4.2. Entendendo o nome do serviço

No arquivo, definimos:

```yaml
services:
  db:
```

O nome `db` identifica o serviço dentro do Docker Compose.

Esse nome também pode ser utilizado por outros containers conectados à mesma rede Docker para localizar o MySQL.

Por exemplo, uma aplicação que esteja na mesma rede poderá utilizar:

```text
db:3306
```

Isso acontece porque o Docker Compose disponibiliza resolução de nomes por meio do DNS interno da rede do projeto.

### 4.3. Entendendo o mapeamento de portas

```yaml
ports:
  - "3306:3306"
```

O mapeamento segue a estrutura:

**PORTA DO COMPUTADOR : PORTA DO CONTAINER**

Nesse caso:

- `3306` à esquerda: porta disponibilizada no computador.
- `3306` à direita: porta utilizada pelo MySQL dentro do container.

A porta `3306` é a porta padrão utilizada pelo MySQL.

Esse mapeamento permite que programas executados diretamente no computador, como clientes MySQL, possam acessar o banco utilizando a porta publicada.

**Importante:** containers conectados à mesma rede Docker podem se comunicar utilizando a porta interna do serviço, sem precisar passar pela porta publicada no computador.

### 4.4. Entendendo o volume

```yaml
volumes:
  - mysql_data:/var/lib/mysql
```

O volume `mysql_data` armazena os dados do MySQL.

O diretório `/var/lib/mysql` é o local utilizado pela imagem para armazenar os arquivos do banco de dados.

Isso permite preservar os dados mesmo quando o container é removido e recriado.

Na parte inferior do arquivo, temos:

```yaml
volumes:
  mysql_data:
```

Essa declaração informa ao Docker Compose que o projeto utiliza um volume nomeado chamado `mysql_data`.

Por padrão, o Compose cria e gerencia esse volume.

### 4.5. Entendendo a política de reinicialização

Utilizamos:

```yaml
restart: unless-stopped
```

Essa configuração define como o Docker deve agir quando o container termina ou quando o serviço do Docker é reiniciado.

Com `unless-stopped`, o container pode ser reiniciado automaticamente, exceto quando tiver sido parado manualmente.

Isso é útil para serviços como bancos de dados, que normalmente precisam permanecer disponíveis enquanto o projeto estiver em funcionamento.

## 5. Validando a configuração

Antes de iniciar o serviço, utilizamos:

```powershell
docker compose config
```

Esse comando valida e exibe a configuração final interpretada pelo Docker Compose.

Na saída, conseguimos verificar:

- O serviço `db`;
- A imagem `mysql:8.4`;
- As variáveis de ambiente carregadas;
- O mapeamento da porta `3306`;
- O volume `mysql_data`;
- A rede padrão criada pelo Compose.

**Observação:** a saída desse comando pode exibir valores de variáveis de ambiente, inclusive senhas. Por isso, devemos ter cuidado ao compartilhar seu resultado.

### 5.1. Por que validar antes de executar?

A validação permite identificar problemas de sintaxe e configuração antes de iniciar os containers.

Isso é especialmente importante em arquivos YAML, nos quais a indentação e a organização dos elementos influenciam diretamente na interpretação do arquivo.

O comando também permite visualizar como as variáveis de interpolação foram resolvidas.

## 6. Iniciando o container MySQL

Com a configuração validada, iniciamos o projeto:

```powershell
docker compose up -d
```

O Docker Compose criou:

- A rede padrão `aula-09_default`;
- O volume `aula-09_mysql_data`;
- O container `mysql-estudos`.

Em seguida, verificamos o funcionamento:

```powershell
docker compose ps
```

O container apareceu com o status `Up`, indicando que estava em execução.

### 6.1. Entendendo a rede padrão

Quando iniciamos um projeto com Docker Compose, uma rede padrão é criada automaticamente para os serviços.

No nosso caso, a rede recebeu o nome:

```text
aula-09_default
```

O nome é formado pelo nome do projeto, seguido de `_default`.

Essa rede permite que os serviços do projeto se comuniquem utilizando seus nomes.

Mesmo que nossa aula possua apenas um serviço, o Compose cria a rede para permitir a integração com outros serviços que possam ser adicionados posteriormente.

### 6.2. Entendendo o nome do volume

O volume foi criado com o nome:

```text
aula-09_mysql_data
```

Isso acontece porque o Docker Compose normalmente utiliza o nome do projeto como prefixo dos recursos que cria.

Nesse caso:

- `aula-09`: nome do projeto;
- `mysql_data`: nome definido no arquivo `compose.yaml`.

Essa identificação permite organizar os recursos de diferentes projetos.

### 6.3. Verificando os logs

Para acompanhar a inicialização do MySQL, utilizamos:

```powershell
docker compose logs db
```

Durante a inicialização, os logs mostraram:

- Inicialização dos arquivos do banco de dados;
- Inicialização do InnoDB;
- Criação do banco `estudos_docker`;
- Criação do usuário `aluna`;
- Concessão de acesso do usuário ao banco;
- Inicialização final do servidor.

A mensagem mais importante foi:

```text
MySQL init process done. Ready for start up.
```

E também:

```text
ready for connections.
```

Essas mensagens confirmaram que o servidor MySQL estava pronto para receber conexões.

**Ponto de atenção:** o status `Up` indica que o container está em execução, mas não garante sozinho que o MySQL terminou sua inicialização. Os logs ajudam a verificar quando o servidor está pronto.

## 7. Acessando o MySQL pelo terminal

Para acessar o MySQL dentro do container, utilizamos:

```powershell
docker compose exec db mysql -u aluna -p
```

### 7.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker compose exec` | Executa um comando dentro de um container em execução. |
| `db` | Identifica o serviço no Docker Compose. |
| `mysql` | Inicia o cliente de linha de comando do MySQL. |
| `-u aluna` | Informa o usuário utilizado na conexão. |
| `-p` | Solicita a senha do usuário. |

Ao digitar a senha, percebemos que nenhum caractere aparecia no terminal.

Isso é normal: o cliente MySQL não exibe a senha enquanto ela está sendo digitada.

Após a autenticação, recebemos a mensagem:

```text
Welcome to the MySQL monitor.
Server version: 8.4.13
```

Isso confirmou que a conexão foi estabelecida com sucesso.

### 7.2. O que é o cliente MySQL?

O comando `mysql` inicia um cliente de linha de comando que permite interagir com um servidor MySQL.

Por meio dele, podemos:

- Criar bancos e tabelas;
- Inserir registros;
- Consultar informações;
- Atualizar dados;
- Excluir registros;
- Executar outras instruções SQL.

Nesse caso, o cliente foi executado dentro do próprio container MySQL.

## 8. Conhecendo o banco de dados

Primeiro, listamos os bancos disponíveis:

```sql
SHOW DATABASES;
```

Entre os resultados, encontramos:

```text
estudos_docker
information_schema
performance_schema
```

O banco `estudos_docker` havia sido criado automaticamente a partir da variável `MYSQL_DATABASE`.

Os outros bancos fazem parte do funcionamento interno do MySQL:

- `information_schema`: disponibiliza informações sobre a estrutura dos bancos, tabelas e outros objetos.
- `performance_schema`: reúne informações utilizadas para monitoramento e análise do desempenho do servidor.

### 8.1. Selecionando o banco

Para começar a trabalhar nele, executamos:

```sql
USE estudos_docker;
```

Depois, verificamos o banco selecionado:

```sql
SELECT DATABASE();
```

Resultado:

```text
+----------------+
| DATABASE()     |
+----------------+
| estudos_docker |
+----------------+
```

O comando `USE` define qual banco será utilizado nas operações seguintes.

Já `SELECT DATABASE()` retorna o nome do banco atualmente selecionado na sessão.

## 9. Criando nossa primeira tabela

Para praticar os comandos SQL, criamos uma tabela chamada `beneficiarios`, com dados fictícios.

```sql
CREATE TABLE beneficiarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    municipio VARCHAR(100) NOT NULL
);
```

### 9.1. Entendendo a estrutura

| Campo | Tipo | Função |
|---|---|---|
| `id` | `INT` | Armazena um número inteiro. |
| `nome` | `VARCHAR(100)` | Armazena textos de até 100 caracteres. |
| `municipio` | `VARCHAR(100)` | Armazena textos de até 100 caracteres. |

Outras propriedades importantes:

- `AUTO_INCREMENT`: gera automaticamente um identificador numérico para cada registro.
- `PRIMARY KEY`: define a chave primária da tabela, identificando cada registro de forma única.
- `NOT NULL`: determina que o campo não pode receber um valor nulo.

### 9.2. O que é uma chave primária?

Uma chave primária (*Primary Key*) é uma coluna, ou combinação de colunas, utilizada para identificar cada registro de uma tabela de maneira única.

No nosso exemplo, utilizamos `id` como chave primária.

Isso significa que dois beneficiários diferentes não podem possuir o mesmo identificador.

### 9.3. Conferindo a estrutura

Utilizamos:

```sql
DESCRIBE beneficiarios;
```

O comando apresentou as três colunas criadas, seus tipos e suas propriedades.

O `DESCRIBE` é útil para verificar a estrutura de uma tabela sem precisar consultar seus registros.

## 10. Inserindo registros

Para cadastrar dois beneficiários fictícios, utilizamos:

```sql
INSERT INTO beneficiarios (nome, municipio)
VALUES
    ('Ana Silva', 'Campo Grande'),
    ('Maria Souza', 'Dourados');
```

O resultado foi:

```text
Query OK, 2 rows affected
Records: 2
Duplicates: 0
Warnings: 0
```

Isso confirmou que dois registros foram inseridos com sucesso.

Perceba que não informamos o campo `id`, pois ele é preenchido automaticamente pelo `AUTO_INCREMENT`.

### 10.1. Entendendo o INSERT

- `INSERT INTO`: indica a tabela na qual os registros serão inseridos.
- `(nome, municipio)`: informa as colunas que receberão os valores.
- `VALUES`: apresenta os valores que serão armazenados.

Também podemos inserir vários registros em uma única instrução, como fizemos na prática.

## 11. Consultando os registros

Para visualizar os dados cadastrados, executamos:

```sql
SELECT * FROM beneficiarios;
```

Resultado:

```text
+----+-------------+--------------+
| id | nome        | municipio    |
+----+-------------+--------------+
|  1 | Ana Silva   | Campo Grande |
|  2 | Maria Souza | Dourados     |
+----+-------------+--------------+
```

### 11.1. Entendendo o SELECT

- `SELECT`: solicita uma consulta de dados.
- `*`: indica que queremos todas as colunas.
- `FROM`: informa a tabela de onde os dados serão consultados.

O comando `SELECT` é utilizado para recuperar informações armazenadas no banco de dados.

Também podemos consultar apenas algumas colunas:

```sql
SELECT nome, municipio
FROM beneficiarios;
```

Nesse caso, o resultado não apresentará a coluna `id`.

## 12. Atualizando registros

Depois, aprendemos a modificar informações existentes.

Utilizamos:

```sql
UPDATE beneficiarios
SET municipio = 'Tres Lagoas'
WHERE id = 2;
```

O comando atualizou o município de Maria Souza.

### 12.1. Entendendo o UPDATE

- `UPDATE`: indica a tabela que será atualizada.
- `SET`: define o novo valor.
- `WHERE`: especifica qual registro será alterado.

Após executar novamente o `SELECT`, verificamos que Maria Souza estava cadastrada em Três Lagoas.

**Atenção:** o `WHERE` é muito importante. Sem ele, o comando poderia atualizar o município de todos os registros da tabela.

### 12.2. Conferindo a alteração

Podemos consultar novamente os registros:

```sql
SELECT * FROM beneficiarios;
```

Resultado esperado após a atualização:

```text
+----+-------------+-------------+
| id | nome        | municipio   |
+----+-------------+-------------+
|  1 | Ana Silva   | Campo Grande |
|  2 | Maria Souza | Tres Lagoas |
+----+-------------+-------------+
```

Essa consulta permite confirmar que somente o registro identificado por `id = 2` foi alterado.

## 13. Excluindo registros

Para finalizar as operações básicas, removemos o cadastro de Ana Silva:

```sql
DELETE FROM beneficiarios
WHERE id = 1;
```

Depois, consultamos novamente:

```sql
SELECT * FROM beneficiarios;
```

Resultado:

```text
+----+-------------+-------------+
| id | nome        | municipio   |
+----+-------------+-------------+
|  2 | Maria Souza | Tres Lagoas |
+----+-------------+-------------+
```

Apenas o registro com `id = 1` foi removido.

**Atenção:** assim como no `UPDATE`, utilizar `WHERE` é fundamental para evitar excluir todos os registros da tabela acidentalmente.

### 13.1. DELETE x DROP TABLE

É importante diferenciar esses dois comandos:

| Comando | Função |
|---|---|
| `DELETE` | Remove registros de uma tabela. |
| `DROP TABLE` | Remove a própria tabela, incluindo sua estrutura e seus dados. |

O `DELETE` permite remover informações específicas sem eliminar a tabela.

## 14. Conhecendo o CRUD

Durante a prática, utilizamos quatro operações fundamentais de manipulação de dados, conhecidas como CRUD:

| Operação | Comando SQL | Função |
|---|---|---|
| Create | `INSERT` | Insere registros. |
| Read | `SELECT` | Consulta registros. |
| Update | `UPDATE` | Atualiza registros. |
| Delete | `DELETE` | Exclui registros. |

Essas operações são utilizadas em aplicações que precisam cadastrar, consultar, editar e excluir informações.

Por exemplo, em um sistema de cadastro de beneficiários:

- Create: cadastrar um novo beneficiário.
- Read: consultar os beneficiários cadastrados.
- Update: atualizar o município de um beneficiário.
- Delete: remover um cadastro.

O CRUD representa um conjunto de operações fundamentais para a manipulação de dados em sistemas que utilizam bancos de dados.

## 15. Testando a persistência dos dados

Uma das partes mais importantes da aula foi verificar se os dados continuariam armazenados mesmo após a remoção do container.

Primeiro, saímos do MySQL:

```sql
exit;
```

Depois, no PowerShell, executamos:

```powershell
docker compose down
```

Esse comando removeu o container e a rede padrão do projeto.

Entretanto, o volume nomeado `mysql_data` foi preservado.

### 15.1. O que acontece quando removemos um container?

Um container possui uma camada gravável própria, utilizada para armazenar alterações realizadas durante sua execução.

Se os dados de um banco fossem armazenados somente nessa camada, a remoção do container poderia provocar sua perda.

Por isso, utilizamos volumes.

Os volumes são armazenamentos gerenciados pelo Docker e possuem um ciclo de vida independente dos containers.

No nosso projeto, o volume armazenou os arquivos do banco de dados no diretório `/var/lib/mysql`.

### 15.2. Recriando o container

Em seguida, iniciamos novamente o projeto:

```powershell
docker compose up -d
```

Verificamos o container:

```powershell
docker compose ps
```

O container `mysql-estudos` apareceu novamente com o status `Up`.

### 15.3. Conferindo os dados

Acessamos novamente o MySQL:

```powershell
docker compose exec db mysql -u aluna -p
```

Depois, executamos:

```sql
USE estudos_docker;

SELECT * FROM beneficiarios;
```

Para nossa surpresa — e confirmação do que estudamos — o registro de Maria Souza continuava armazenado!

Isso demonstrou que os dados permaneceram no volume Docker, independentemente da remoção e recriação do container.

### 15.4. Cuidado com o comando down -v

Existe uma diferença importante entre:

```powershell
docker compose down
```

e:

```powershell
docker compose down -v
```

- `docker compose down`: remove os containers e as redes do projeto, preservando os volumes nomeados.
- `docker compose down -v`: também remove os volumes nomeados associados ao projeto, podendo apagar os dados armazenados no banco.

Por isso, devemos ter cuidado ao utilizar a opção `-v`.

**Importante:** no nosso projeto, o volume foi criado e gerenciado pelo Compose. Caso utilizássemos um volume externo, a opção `-v` não removeria esse volume externo.

## 16. Conferindo o ambiente final

Para finalizar a prática, saímos novamente do MySQL e executamos:

```powershell
docker compose ps
```

O resultado confirmou que o container estava em execução:

```text
NAME            IMAGE       SERVICE   STATUS
mysql-estudos   mysql:8.4   db        Up
```

Depois, verificamos os volumes:

```powershell
docker volume ls
```

Encontramos:

```text
DRIVER    VOLUME NAME
local     aula-09_mysql_data
```

Isso confirmou que o container e o volume continuavam existindo.

### 16.1. Entendendo os comandos de verificação

| Comando | Função |
|---|---|
| `docker compose ps` | Lista os containers do projeto Compose. |
| `docker volume ls` | Lista os volumes existentes no Docker. |
| `docker volume inspect` | Apresenta detalhes de um volume específico. |
| `docker compose logs db` | Exibe os logs do serviço MySQL. |

Esses comandos ajudam a acompanhar o estado dos recursos e verificar se o ambiente está funcionando como esperado.

## 17. Boas práticas ao utilizar MySQL com Docker

Durante a configuração de bancos de dados em containers, algumas práticas ajudam a manter o ambiente mais organizado e seguro.

- **Utilizar versões específicas:** preferir tags como `mysql:8.4` em vez de depender de `latest`.
- **Proteger credenciais:** manter arquivos `.env` fora do versionamento.
- **Utilizar usuários específicos:** evitar utilizar o usuário `root` nas aplicações.
- **Persistir os dados:** utilizar volumes para armazenar os arquivos do banco.
- **Validar configurações:** executar `docker compose config` antes de iniciar o projeto.
- **Acompanhar os logs:** utilizar `docker compose logs` para identificar problemas durante a inicialização.
- **Cuidar com a remoção de volumes:** verificar os recursos antes de utilizar `docker compose down -v`.
- **Realizar backups:** não considerar o volume como substituto de uma estratégia de backup.

### 17.1. Persistência não é backup

Um volume protege os dados contra a remoção ou recriação de um container, mas não protege contra todos os tipos de perda.

Por exemplo, se o volume for removido acidentalmente ou se os arquivos forem corrompidos, os dados poderão ser perdidos.

Por isso, em ambientes reais, é necessário manter backups apropriados do banco de dados.

## 18. Resumo da aula

- MySQL é um sistema gerenciador de banco de dados relacional.
- É possível executar um banco de dados dentro de um container Docker.
- Docker Compose facilita a configuração e o gerenciamento dos serviços.
- Arquivos `.env` permitem organizar variáveis de ambiente.
- `CREATE DATABASE` e `CREATE TABLE` permitem criar bancos e tabelas.
- `INSERT` insere registros.
- `SELECT` consulta informações.
- `UPDATE` modifica registros.
- `DELETE` exclui registros.
- CRUD representa as operações fundamentais de manipulação de dados.
- Volumes permitem preservar dados mesmo quando containers são removidos.
- O volume criado pelo Compose recebe normalmente o prefixo do projeto.
- `docker compose down` remove containers e redes, mas preserva volumes nomeados.
- `docker compose down -v` também remove os volumes nomeados associados ao projeto.
- Persistência de dados não substitui backups.

## 19. Conclusão

Nesta aula, aprendemos a executar um banco de dados MySQL utilizando Docker Compose e a configurar suas principais variáveis de ambiente.

Depois de iniciar o serviço, acessamos o MySQL pelo terminal e praticamos operações fundamentais de SQL, criando uma tabela, inserindo registros, consultando informações, atualizando dados e removendo registros.

Por fim, realizamos um dos testes mais importantes: removemos e recriamos o container para verificar se os dados continuavam disponíveis.

O resultado demonstrou a importância dos volumes Docker para a persistência de dados e mostrou que o ciclo de vida de um container não precisa estar diretamente ligado ao ciclo de vida das informações armazenadas.

Com isso, construímos a base necessária para integrar o MySQL a outros serviços e desenvolver aplicações que utilizam bancos de dados dentro de ambientes Docker.