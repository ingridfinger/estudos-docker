# 🐳₊˚⊹ Aula 12 - Boas práticas e revisão geral do Docker

> 🌷 Conhecendo boas práticas para organizar projetos, construir imagens, proteger configurações e manter o ambiente Docker organizado.

---

## 1. Organização de projetos Docker

Ao trabalhar com Docker, é importante manter os arquivos organizados para facilitar a manutenção, a compreensão e a evolução dos projetos.

Uma estrutura pode separar arquivos de configuração, código da aplicação, dependências e documentação.

**Exemplo de organização:**

```text
projeto/
├── Dockerfile
├── compose.yaml
├── .dockerignore
├── .env
├── .env.example
├── app/
│   ├── app.py
│   └── requirements.txt
└── README.md
```

### 1.1. Entendendo os arquivos

| Arquivo | Finalidade |
|---|---|
| `Dockerfile` | Contém as instruções utilizadas para construir uma imagem Docker. |
| `compose.yaml` | Define os serviços e as configurações da aplicação. |
| `.dockerignore` | Determina quais arquivos serão excluídos do contexto de construção. |
| `.env` | Armazena variáveis de ambiente utilizadas na configuração. |
| `.env.example` | Apresenta um modelo das variáveis necessárias, sem expor credenciais reais. |
| `requirements.txt` | Lista as dependências Python do projeto. |
| `README.md` | Documenta o projeto, sua finalidade e as instruções de utilização. |

Manter essa organização facilita o desenvolvimento e evita misturar configurações com o código da aplicação.

### 1.2. Por que organizar os projetos?

Uma estrutura organizada oferece algumas vantagens:

- Facilita a localização dos arquivos;
- Torna a configuração mais compreensível;
- Ajuda outras pessoas a entenderem o projeto;
- Simplifica a manutenção;
- Reduz a possibilidade de incluir arquivos desnecessários na construção da imagem.

A estrutura pode variar conforme o tamanho e a finalidade do projeto. O importante é manter uma organização consistente.

---

## 2. Boas práticas na construção de imagens

Ao construir imagens Docker, algumas práticas ajudam a melhorar a organização, a segurança, o desempenho e a previsibilidade do ambiente.

### 2.1. Utilizar imagens adequadas

É interessante utilizar imagens oficiais e escolher versões compatíveis com o projeto.

Por exemplo:

```dockerfile
FROM python:3.12-slim
```

Nesse caso:

- `python`: identifica a imagem do Python;
- `3.12`: especifica a versão principal utilizada;
- `slim`: indica uma variante mais enxuta da imagem.

A variante `slim` geralmente contém menos componentes que uma imagem completa, reduzindo o tamanho da imagem e a quantidade de pacotes desnecessários.

Entretanto, imagens menores também podem exigir a instalação de bibliotecas adicionais, dependendo das necessidades da aplicação.

### 2.2. Utilizar tags específicas

Ao trabalhar com imagens, podemos especificar sua versão.

Exemplo:

```powershell
docker pull mysql:8.4
```

Utilizar uma versão específica, como `mysql:8.4`, torna a configuração mais previsível do que utilizar `mysql:latest`.

Isso acontece porque a tag `latest` pode apontar para uma versão diferente futuramente.

Mesmo as tags de versão podem ser atualizadas. Para identificar exatamente um conteúdo de imagem, também existem os *digests*, que identificam imagens por meio de um resumo criptográfico.

**Boa prática:** utilizar versões adequadas ao projeto e, quando for necessário garantir maior reprodutibilidade, considerar a fixação da imagem por digest.

### 2.3. Aproveitar o cache de construção

Durante a construção de uma imagem, o Docker pode reutilizar etapas anteriores que não sofreram alterações.

Esse mecanismo é chamado de **cache de build**.

No projeto da Aula 10, utilizamos:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .
```

A ordem das instruções foi organizada da seguinte maneira:

1. Define a imagem base;
2. Define o diretório de trabalho;
3. Copia o arquivo `requirements.txt`;
4. Instala as dependências;
5. Copia os demais arquivos da aplicação.

### 2.4. Por que essa ordem é importante?

Imagine que modificamos apenas o arquivo `app.py`.

Como o arquivo `requirements.txt` não foi alterado, o Docker pode reutilizar as etapas anteriores e evitar reinstalar as dependências.

Isso reduz o tempo de construção da imagem.

Por outro lado, se modificarmos o `requirements.txt`, a etapa de instalação das dependências precisará ser executada novamente.

**Importante:** o cache depende das instruções e dos arquivos utilizados em cada etapa. Alterações nos arquivos de entrada ou na própria instrução podem invalidar o cache daquela etapa e das etapas seguintes.

---

## 3. Arquivo .dockerignore

O arquivo `.dockerignore` permite excluir arquivos e diretórios do contexto de construção de uma imagem.

O contexto de construção é o conjunto de arquivos disponibilizados ao Docker durante o processo de `docker build`.

Excluir arquivos desnecessários ajuda a:

- Reduzir o volume de arquivos enviados ao processo de construção;
- Evitar incluir informações sensíveis acidentalmente;
- Diminuir o tamanho do contexto;
- Melhorar a organização do projeto.

Criamos o arquivo `.dockerignore` dentro da pasta `aula-10` com o seguinte conteúdo:

```text
.git
.env
__pycache__
*.pyc
```

### 3.1. Entendendo as regras

| Regra | O que exclui |
|---|---|
| `.git` | Diretório de controle de versão do Git. |
| `.env` | Arquivo com variáveis de ambiente. |
| `__pycache__` | Diretório de cache do Python. |
| `*.pyc` | Arquivos compilados do Python. |

Essas regras impedem que os arquivos correspondentes sejam enviados ao contexto de construção.

### 3.2. Diferença entre .gitignore e .dockerignore

Embora tenham finalidades parecidas, os arquivos atuam em processos diferentes:

- **`.gitignore`:** define quais arquivos e diretórios devem ser ignorados pelo Git.
- **`.dockerignore`:** define quais arquivos e diretórios devem ser excluídos do contexto de construção do Docker.

No nosso projeto, utilizamos os dois para evitar que o arquivo `.env` seja versionado ou enviado durante a construção da imagem.

| Arquivo | Ferramenta | Finalidade |
|---|---|---|
| `.gitignore` | Git | Evitar que arquivos sejam adicionados ao controle de versão. |
| `.dockerignore` | Docker | Evitar que arquivos sejam enviados ao contexto de construção. |

**Atenção:** o `.gitignore` não remove arquivos que já estão sendo rastreados pelo Git. Da mesma forma, o `.dockerignore` não substitui os cuidados com credenciais: arquivos sensíveis também precisam ser protegidos em outros locais e processos.

### 3.3. Testando o .dockerignore

Executamos novamente a construção da imagem:

```powershell
docker build -t aula-10-app:test .
```

Durante o processo, o Docker identificou o arquivo `.dockerignore` e utilizou as regras configuradas.

A construção foi concluída com sucesso e algumas etapas foram reaproveitadas do cache.

O comando também utilizou a tag `test` para identificar essa construção da imagem `aula-10-app`.

---

## 4. Segurança e variáveis de ambiente

Durante as aulas, aprendemos a utilizar arquivos `.env` para organizar configurações e credenciais.

Entretanto, é importante lembrar que o `.env` não criptografa os dados.

Ele é apenas um arquivo de texto que armazena valores de configuração.

Por isso, devemos adotar alguns cuidados:

- Não enviar arquivos `.env` para o GitHub;
- Adicionar `.env` ao `.gitignore`;
- Utilizar `.dockerignore` para excluí-lo do contexto de construção;
- Evitar inserir senhas diretamente no Dockerfile;
- Utilizar `.env.example` para documentar as variáveis necessárias sem expor valores reais;
- Evitar compartilhar saídas de comandos que possam apresentar credenciais;
- Utilizar mecanismos apropriados para gerenciar informações sensíveis.

### 4.1. Utilizando .env.example

O arquivo `.env.example` apresenta as variáveis necessárias para executar o projeto, mas sem armazenar credenciais reais.

Exemplo:

```env
AMBIENTE=desenvolvimento
DB_HOST=localhost
DB_USER=usuario
DB_PASSWORD=
```

Dessa maneira, outras pessoas conseguem identificar quais configurações precisam preencher.

### 4.2. Gerenciamento de segredos

Em ambientes de produção, existem recursos específicos para gerenciamento de informações sensíveis, como o **Docker Secrets**.

No Docker Swarm, esse recurso permite gerenciar e disponibilizar segredos aos serviços autorizados.

Também é importante lembrar que:

- Variáveis de ambiente não são automaticamente protegidas contra acesso por processos com permissões suficientes;
- Arquivos `.env` não são cofres de senhas;
- Credenciais reais não devem ser publicadas em arquivos de configuração;
- Se uma credencial for exposta, devemos revogá-la ou alterá-la.

A segurança depende de um conjunto de medidas, não apenas da utilização de um arquivo específico.

---

## 5. Limpeza e gerenciamento de recursos

Durante o desenvolvimento, o Docker pode acumular containers parados, imagens não utilizadas e cache de construção.

Esses recursos podem ocupar espaço em disco mesmo quando não estão sendo utilizados.

Por isso, é importante conhecer os comandos de consulta e limpeza.

### 5.1. Consultando o espaço utilizado

Para acompanhar o consumo de espaço do Docker, utilizamos:

```powershell
docker system df
```

Esse comando apresenta informações sobre o espaço utilizado por:

- Imagens;
- Containers;
- Volumes;
- Cache de build.

A saída também apresenta informações sobre o espaço que pode ser recuperado, conforme os critérios de utilização do Docker.

### 5.2. Listando e removendo containers

Para listar somente os containers em execução:

```powershell
docker ps
```

Para listar todos os containers, inclusive os que foram encerrados:

```powershell
docker ps -a
```

Para remover um container que não está mais em uso:

```powershell
docker rm nome-do-container
```

O comando `docker rm` remove um container que esteja parado.

Se ele ainda estiver em execução, será necessário interrompê-lo antes, por exemplo, utilizando `docker stop`.

Também existe a opção `-f`, que força a remoção de um container em execução, interrompendo-o durante o processo. Essa opção deve ser utilizada com cuidado.

### 5.3. Listando e removendo imagens

Para listar as imagens armazenadas localmente:

```powershell
docker image ls
```

Para remover imagens não utilizadas e sem tags:

```powershell
docker image prune
```

Já o comando abaixo remove todas as imagens que não estão associadas a containers existentes:

```powershell
docker image prune -a
```

É importante ter cuidado com essa opção, pois imagens que ainda não estão em uso podem ser removidas.

Se precisarmos delas novamente, será necessário baixá-las ou construí-las outra vez.

### 5.4. Gerenciando o cache de build

Para visualizar informações sobre o cache de construção:

```powershell
docker builder du
```

Para remover o cache de construção que não está em uso:

```powershell
docker builder prune
```

Durante a prática, executamos esse comando e observamos a remoção de algumas entradas do cache.

O cache pode ser reconstruído quando necessário, mas sua remoção pode fazer com que futuras construções demorem mais.

### 5.5. Atenção aos volumes

Os volumes podem armazenar dados importantes, como bancos de dados.

Para listar os volumes:

```powershell
docker volume ls
```

Para inspecionar um volume:

```powershell
docker volume inspect nome-do-volume
```

**Não devemos remover volumes sem verificar sua finalidade e utilização.**

Na nossa prática, identificamos o volume:

```text
aula-09_mysql_data
```

Ele armazenava os dados do MySQL e estava sendo utilizado pelo container `mysql-aula10`.

Por isso, preservamos esse volume.

Remover um container não significa necessariamente remover seu volume. Essa separação é justamente o que permite manter dados persistentes.

### 5.6. Cuidado com docker system prune

O comando:

```powershell
docker system prune
```

permite remover determinados recursos que não estão em uso, como containers parados, redes não utilizadas, imagens sem utilização e cache de construção.

Entretanto, ele não deve ser executado sem compreender o que será afetado.

A opção:

```powershell
docker system prune --volumes
```

exige atenção adicional, pois também pode remover volumes elegíveis para limpeza.

Antes de executar comandos de limpeza, devemos verificar se os recursos armazenam informações importantes.

**Boa prática:** nunca remover volumes de bancos de dados sem confirmar se existe backup e se os dados realmente podem ser descartados.

---

## 6. Revisão dos principais conceitos do Docker

Ao longo das aulas, estudamos diferentes componentes e recursos do Docker.

A tabela abaixo reúne os principais conceitos:

| Conceito | O que representa |
|---|---|
| Docker Engine | Tecnologia responsável por construir e executar containers. |
| Imagem | Modelo utilizado para criar containers. |
| Container | Instância criada a partir de uma imagem. |
| Dockerfile | Arquivo com instruções para construir uma imagem. |
| Docker Compose | Ferramenta para definir e gerenciar aplicações com múltiplos serviços. |
| Volume | Armazenamento gerenciado pelo Docker, utilizado para persistir dados. |
| Bind Mount | Associação de um caminho do computador com um caminho dentro do container. |
| Rede Docker | Permite a comunicação entre containers e outros componentes. |
| Variáveis de ambiente | Configurações disponibilizadas para os processos. |
| Docker Secrets | Recurso para gerenciamento de informações sensíveis no Docker Swarm. |

### 6.1. Revisão do fluxo de construção e execução

Um fluxo comum de trabalho com Docker é:

```text
Dockerfile
    ↓
docker build
    ↓
Imagem
    ↓
docker run ou docker compose up
    ↓
Container em execução
```

Nesse processo:

1. Criamos um Dockerfile com as instruções necessárias;
2. Utilizamos `docker build` para construir a imagem;
3. A imagem é armazenada localmente;
4. Utilizamos `docker run` ou Docker Compose para criar e iniciar containers;
5. Os containers executam os processos da aplicação.

### 6.2. Revisão de persistência e comunicação

Além de construir e executar containers, precisamos entender como eles armazenam dados e se comunicam.

- Volumes permitem preservar dados independentemente do ciclo de vida dos containers.
- Bind Mounts permitem compartilhar caminhos do computador com containers.
- Redes Docker permitem a comunicação entre containers.
- No Docker Compose, os serviços podem localizar uns aos outros utilizando seus nomes na rede padrão do projeto.

Esses recursos permitem construir ambientes com diferentes componentes trabalhando em conjunto.

---

## 7. Revisão dos principais comandos

| Comando | Função |
|---|---|
| `docker pull` | Baixa uma imagem. |
| `docker images` | Lista as imagens locais. |
| `docker build` | Constrói uma imagem. |
| `docker run` | Cria e inicia um container. |
| `docker ps` | Lista containers em execução. |
| `docker ps -a` | Lista todos os containers. |
| `docker stop` | Para um container. |
| `docker start` | Inicia um container parado. |
| `docker rm` | Remove um container. |
| `docker rmi` | Remove uma imagem. |
| `docker logs` | Exibe os logs de um container. |
| `docker inspect` | Apresenta detalhes de um recurso. |
| `docker exec` | Executa um comando dentro de um container em execução. |
| `docker stats` | Monitora o consumo de recursos dos containers. |
| `docker volume ls` | Lista volumes. |
| `docker network ls` | Lista redes. |
| `docker compose up -d` | Inicia os serviços em segundo plano. |
| `docker compose down` | Para e remove containers e redes do projeto Compose. |
| `docker system df` | Apresenta o uso de espaço do Docker. |
| `docker builder du` | Apresenta informações sobre o cache de construção. |
| `docker builder prune` | Remove cache de construção não utilizado. |

---

## 8. Resumo da aula

- A organização dos arquivos facilita a manutenção dos projetos.
- Imagens oficiais e tags específicas ajudam a manter as construções mais previsíveis.
- O cache de build permite reaproveitar etapas de construções anteriores.
- O `.dockerignore` exclui arquivos do contexto de construção.
- O `.gitignore` e o `.dockerignore` atuam em processos diferentes.
- Arquivos `.env` não criptografam credenciais.
- `.env.example` permite documentar as variáveis necessárias sem expor valores reais.
- O Docker disponibiliza comandos para identificar e remover recursos não utilizados.
- `docker system df` permite acompanhar o espaço utilizado.
- `docker image prune` e `docker builder prune` permitem limpar recursos específicos.
- Volumes precisam de atenção especial porque podem armazenar dados persistentes.
- Comandos de limpeza devem ser utilizados com cuidado para evitar perdas de dados.
- Conhecer os principais comandos facilita a administração e o diagnóstico do ambiente Docker.

---

## 9. Conclusão

Nesta aula, reunimos boas práticas importantes para trabalhar com Docker de maneira organizada, segura e eficiente.

Aprendemos a estruturar projetos, escolher imagens adequadas, aproveitar o cache de construção e utilizar o `.dockerignore` para evitar o envio de arquivos desnecessários ao contexto de build.

Também revisamos os cuidados com variáveis de ambiente e credenciais, além de conhecer comandos para acompanhar o espaço utilizado e remover recursos que não estão mais em uso.

Por fim, retomamos os principais conceitos e comandos estudados ao longo das aulas, desde a criação de imagens e containers até o gerenciamento de redes, volumes, serviços e diagnóstico.

Esses conhecimentos formam uma base importante para utilizar Docker em projetos reais, manter ambientes organizados e solucionar problemas com mais segurança.