# 🐳₊˚⊹ Aula 05 - Volumes e persistência de dados

> 🌷 Aprendendo a armazenar dados de forma persistente e compartilhar arquivos entre o computador e os containers utilizando Docker Volumes e Bind Mounts.

---

## 1. O que é persistência de dados?

Por padrão, os arquivos criados ou modificados na camada gravável de um container pertencem ao próprio container.

Isso significa que, quando removemos um container, os dados armazenados exclusivamente nessa camada também são removidos.

Esse comportamento pode representar um problema para aplicações que precisam preservar informações, como bancos de dados, sistemas de cadastro e aplicações que armazenam arquivos.

Para evitar a perda desses dados, o Docker oferece mecanismos de armazenamento que permitem manter as informações separadas do ciclo de vida dos containers.

Os principais são:

- **Volumes:** áreas de armazenamento gerenciadas pelo Docker.
- **Bind Mounts:** mecanismos que conectam arquivos ou diretórios do computador aos containers.

### 1.1. Por que a persistência é importante?

Imagine um sistema que utiliza MySQL para armazenar informações de usuários.

Se os dados estiverem armazenados somente na camada gravável do container, remover esse container também poderá remover os dados armazenados nele.

Com mecanismos de persistência, podemos remover e recriar containers sem necessariamente perder as informações da aplicação.

Isso permite:

- Preservar dados durante a recriação de containers.
- Compartilhar informações entre diferentes containers.
- Separar os dados da aplicação do ambiente de execução.
- Facilitar atualizações e manutenção.
- Organizar o armazenamento de aplicações.

## 2. O que são Docker Volumes?

Os **Docker Volumes** são mecanismos utilizados para armazenar dados fora da camada gravável dos containers.

Eles são gerenciados pelo Docker e possuem um ciclo de vida independente dos containers.

Isso significa que podemos remover um container sem precisar remover o volume conectado a ele.

Os volumes são especialmente úteis para aplicações que trabalham com informações que precisam ser preservadas, como:

- Bancos de dados.
- Arquivos enviados por usuários.
- Documentos e relatórios.
- Dados utilizados por diferentes serviços.
- Informações geradas durante a execução de uma aplicação.

### 2.1. Como funciona?

Imagine que temos um container conectado a um volume:

```text
+----------------------+
|       Container      |
|                      |
|   Aplicação          |
|                      |
+----------------------+
           |
           | Conexão
           v
+----------------------+
|        Volume        |
|                      |
|   Dados persistentes |
|                      |
+----------------------+
```

Quando o container é removido, o volume continua existindo e pode ser conectado a outro container.

Dessa forma, os dados armazenados permanecem disponíveis.

### 2.2. Onde os volumes são armazenados?

Os volumes são armazenados em uma área gerenciada pelo Docker.

No ambiente Linux, o caminho padrão costuma ser:

```text
/var/lib/docker/volumes/
```

Entretanto, quando utilizamos Docker Desktop com WSL 2, o armazenamento pode ficar dentro do ambiente Linux gerenciado pelo Docker.

Por isso, não precisamos acessar manualmente esse diretório para utilizar os volumes.

## 3. Criando e gerenciando volumes

Para começar nossa prática, criamos um volume chamado `meu-volume`.

### 3.1. Criando um volume

Utilizamos o comando:

```powershell
docker volume create meu-volume
```

O comando criou o volume com sucesso e retornou:

```text
meu-volume
```

A partir desse momento, o volume passou a existir no ambiente Docker e pode ser conectado a containers.

### 3.2. Listando os volumes

Para visualizar os volumes existentes, utilizamos:

```powershell
docker volume ls
```

O resultado apresentou:

```text
DRIVER    VOLUME NAME
local     meu-volume
```

O comando apresenta informações sobre os volumes disponíveis.

| Informação | Função |
|---|---|
| DRIVER | Driver utilizado para armazenar e gerenciar o volume. |
| VOLUME NAME | Nome do volume. |

Nesse caso, utilizamos o driver `local`, que é o padrão para volumes armazenados localmente no ambiente Docker.

### 3.3. Inspecionando um volume

Para consultar informações detalhadas, executamos:

```powershell
docker volume inspect meu-volume
```

Entre as informações apresentadas, encontramos:

```json
[
    {
        "CreatedAt": "2026-11-18T11:48:41Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/meu-volume/_data",
        "Name": "meu-volume",
        "Options": null,
        "Scope": "local"
    }
]
```

### 3.4. Entendendo os principais campos

| Campo | Função |
|---|---|
| `CreatedAt` | Data e horário de criação do volume. |
| `Driver` | Driver utilizado para armazenar os dados. |
| `Labels` | Metadados associados ao volume. |
| `Mountpoint` | Caminho interno onde o Docker disponibiliza os dados do volume. |
| `Name` | Nome do volume. |
| `Options` | Opções adicionais utilizadas na configuração do volume. |
| `Scope` | Escopo de utilização do volume. |

**Observação:** como utilizamos Docker Desktop com WSL 2, o caminho apresentado em `Mountpoint` pertence ao ambiente Linux gerenciado pelo Docker. Não precisamos acessar esse diretório manualmente.

## 4. Utilizando um volume em um container

Depois de criar o volume, precisamos conectá-lo a um container.

Para isso, podemos utilizar a opção `-v` no comando `docker run`.

A estrutura básica é:

```powershell
docker run -v nome-do-volume:caminho-no-container imagem
```

Nessa estrutura:

- `nome-do-volume`: identifica o volume que será utilizado.
- `caminho-no-container`: indica onde o volume será conectado dentro do container.
- `imagem`: define a imagem utilizada para criar o container.

### 4.1. Entendendo os caminhos

Durante nossa prática, utilizamos a imagem oficial do Nginx.

Seu diretório padrão para disponibilizar arquivos HTML é:

```text
/usr/share/nginx/html
```

Esse caminho pode ser encontrado na documentação da imagem Nginx ou consultando o sistema de arquivos do container.

É importante diferenciar:

- **Mountpoint:** local interno onde o Docker armazena os dados do volume.
- **Caminho no container:** diretório em que o volume será conectado e acessado pela aplicação.

O Docker realiza a conexão entre esses dois locais, permitindo que a aplicação acesse os dados armazenados no volume.

### 4.2. O que acontece quando conectamos um volume a um diretório?

Quando um volume é conectado a um diretório do container, o conteúdo do volume passa a ser disponibilizado naquele caminho.

Um detalhe importante é que, quando conectamos um volume vazio a um diretório que já possui arquivos na imagem, o Docker normalmente copia o conteúdo existente desse diretório para o volume.

No nosso exemplo, o volume foi conectado ao diretório de páginas do Nginx.

Assim, o volume passa a controlar o conteúdo disponibilizado naquele diretório, em vez de utilizarmos diretamente os arquivos presentes na imagem.

## 5. Testando a persistência de dados

Para comprovar que os dados permanecem armazenados mesmo após a remoção de um container, realizamos um teste utilizando o Nginx.

### 5.1. Criando o container

Executamos:

```powershell
docker run -d --name nginx-volume -p 8080:80 -v meu-volume:/usr/share/nginx/html nginx:latest
```

### 5.2. Entendendo o comando

| Parte | Significado |
|---|---|
| `docker run` | Cria e inicia um container. |
| `-d` | Executa o container em segundo plano. |
| `--name nginx-volume` | Define o nome do container. |
| `-p 8080:80` | Mapeia a porta 8080 do computador para a porta 80 do container. |
| `-v meu-volume:/usr/share/nginx/html` | Conecta o volume ao diretório de arquivos do Nginx. |
| `nginx:latest` | Define a imagem utilizada. |

Com isso, o container passou a utilizar o volume `meu-volume` para armazenar os arquivos presentes no diretório de páginas do Nginx.

### 5.3. Criando um arquivo dentro do volume

Com o container em execução, criamos um arquivo chamado `teste.txt`:

```powershell
docker exec nginx-volume sh -c "echo 'Meus dados continuam salvos no Docker Volume!' > /usr/share/nginx/html/teste.txt"
```

Esse comando executa uma instrução dentro do container para criar o arquivo no diretório conectado ao volume.

Entendendo os elementos:

| Parte | Função |
|---|---|
| `docker exec` | Executa um comando dentro de um container em funcionamento. |
| `nginx-volume` | Identifica o container. |
| `sh -c` | Executa uma sequência de comandos por meio do shell. |
| `echo` | Exibe o texto informado. |
| `>` | Redireciona a saída para um arquivo, criando-o ou substituindo seu conteúdo. |

Como o diretório está conectado ao volume, o arquivo é armazenado no volume, e não exclusivamente na camada gravável do container.

### 5.4. Verificando o conteúdo

Para verificar o conteúdo, executamos:

```powershell
docker exec nginx-volume cat /usr/share/nginx/html/teste.txt
```

O terminal retornou:

```text
Meus dados continuam salvos no Docker Volume!
```

Isso confirmou que o arquivo havia sido criado corretamente no diretório conectado ao volume.

### 5.5. Removendo o primeiro container

Depois do teste, paramos e removemos o container:

```powershell
docker stop nginx-volume
docker rm nginx-volume
```

Conferimos os containers existentes:

```powershell
docker ps -a
```

O container `nginx-volume` não apareceu mais na listagem.

**Importante:** removemos o container, mas mantivemos o volume `meu-volume`.

### 5.6. Criando outro container com o mesmo volume

Em seguida, criamos um novo container utilizando o volume anterior:

```powershell
docker run -d --name nginx-volume-teste -p 8080:80 -v meu-volume:/usr/share/nginx/html nginx:latest
```

Para verificar se o arquivo continuava existindo, executamos:

```powershell
docker exec nginx-volume-teste cat /usr/share/nginx/html/teste.txt
```

O resultado foi:

```text
Meus dados continuam salvos no Docker Volume!
```

<badge color="success">Teste concluído com sucesso</badge>

Mesmo depois de remover o primeiro container, conseguimos recuperar o conteúdo do arquivo utilizando outro container conectado ao mesmo volume.

Isso comprovou que os dados armazenados no volume não dependem do ciclo de vida do container.

## 6. O que são Bind Mounts?

Os **Bind Mounts** permitem conectar um arquivo ou diretório do computador diretamente a um caminho dentro do container.

Diferentemente dos volumes, que são gerenciados pelo Docker, os Bind Mounts utilizam caminhos existentes no sistema de arquivos do computador.

São muito úteis durante o desenvolvimento, pois permitem modificar arquivos no computador e visualizar as alterações dentro do container sem precisar reconstruir a imagem.

### 6.1. Como funciona?

A conexão pode ser representada assim:

```text
+--------------------------+
|       Computador         |
|                          |
|   Pasta do projeto       |
|       index.html         |
+--------------------------+
             |
             | Bind Mount
             v
+--------------------------+
|        Container         |
|                          |
|   Diretório compartilhado|
|       index.html         |
+--------------------------+
```

Dessa maneira, o container consegue acessar os arquivos presentes na pasta compartilhada.

### 6.2. Diferença em relação aos volumes

A principal diferença está no gerenciamento e na origem dos dados:

- **Volumes:** são criados e gerenciados pelo Docker.
- **Bind Mounts:** utilizam arquivos ou diretórios existentes no computador.

Nos volumes, não precisamos escolher manualmente o caminho interno de armazenamento.

Nos Bind Mounts, precisamos informar qual diretório ou arquivo do computador será compartilhado.

## 7. Utilizando Bind Mounts na prática

Para testar esse recurso, reutilizamos o projeto criado na Aula 04:

```text
projeto-dockerfile/
├── Dockerfile
└── index.html
```

Nosso diretório no Windows era:

```text
C:\Users\APLAN\Documents\Projetos_Ing\estudos-docker\projeto-dockerfile
```

### 7.1. Conferindo os arquivos

Utilizamos o comando:

```powershell
Get-ChildItem
```

Esse comando lista os arquivos e diretórios existentes no local atual do PowerShell.

O resultado apresentou:

```text
Dockerfile
index.html
```

Também aprendemos que, no PowerShell, `ls` e `dir` são aliases de `Get-ChildItem`.

### 7.2. Criando o container com Bind Mount

Antes de iniciar o novo teste, paramos e removemos o container anterior:

```powershell
docker stop nginx-volume-teste
docker rm nginx-volume-teste
```

Depois, ainda dentro da pasta `projeto-dockerfile`, executamos:

```powershell
docker run -d --name nginx-bind -p 8080:80 --mount "type=bind,source=$($PWD.Path),target=/usr/share/nginx/html" nginx:latest
```

### 7.3. Entendendo o comando

| Parte | Significado |
|---|---|
| `docker run` | Cria e inicia um container. |
| `-d` | Executa o container em segundo plano. |
| `--name nginx-bind` | Define o nome do container. |
| `-p 8080:80` | Publica a aplicação na porta 8080 do computador. |
| `--mount` | Define a configuração de montagem. |
| `type=bind` | Define que será utilizado um Bind Mount. |
| `source=$($PWD.Path)` | Indica o caminho da pasta atual do computador. |
| `target=/usr/share/nginx/html` | Define o diretório de destino dentro do container. |
| `nginx:latest` | Define a imagem utilizada. |

A expressão `$PWD.Path` permite obter o caminho completo do diretório atual no PowerShell.

Já `$()` é utilizado para executar uma expressão e inserir seu resultado dentro da string do comando.

Assim, não precisamos escrever manualmente o caminho completo da pasta.

### 7.4. Testando no navegador

Acessamos:

```text
http://localhost:8080
```

A página personalizada foi exibida corretamente.

Em seguida, abrimos o arquivo `index.html` no VS Code e adicionamos uma nova mensagem:

```html
<p>Aprendendo Docker Volumes e Bind Mounts! 🐳</p>
```

Depois de salvar o arquivo, atualizamos o navegador utilizando `Ctrl + F5`.

A alteração apareceu imediatamente, sem precisar reconstruir a imagem ou recriar o container.

<badge color="success">Teste concluído com sucesso</badge>

Isso confirmou que o Bind Mount estava compartilhando os arquivos entre o Windows e o container.

### 7.5. Por que a alteração apareceu imediatamente?

Isso acontece porque o container não está utilizando uma cópia independente do arquivo HTML armazenada na imagem.

O diretório do computador está conectado diretamente ao diretório do container.

Quando modificamos o arquivo no VS Code, a alteração é feita no arquivo original do computador. Como o diretório está compartilhado, o container passa a enxergar o conteúdo atualizado.

Essa característica é especialmente útil durante o desenvolvimento de aplicações, pois permite editar arquivos sem precisar construir novamente a imagem a cada alteração.

## 8. Volumes x Bind Mounts

Durante a aula, aprendemos que os dois mecanismos permitem armazenar e compartilhar dados, mas possuem diferenças importantes.

| Característica | Volumes | Bind Mounts |
|---|---|---|
| Gerenciamento | Gerenciados pelo Docker. | Utilizam caminhos do computador. |
| Local de armazenamento | Área gerenciada pelo Docker. | Diretórios ou arquivos do host. |
| Persistência após remover o container | Sim, enquanto o volume não for removido. | Os arquivos originais permanecem no host. |
| Uso comum | Bancos de dados e dados persistentes. | Desenvolvimento e edição de arquivos. |
| Caminho de origem | Nome do volume. | Caminho de um arquivo ou diretório do host. |

### 8.1. Quando utilizar cada um?

**Volumes**

São recomendados para armazenar dados que precisam continuar existindo independentemente dos containers.

Exemplos:

- Dados de bancos de dados.
- Arquivos enviados por usuários.
- Informações geradas por aplicações.
- Dados compartilhados entre diferentes containers.

**Bind Mounts**

São úteis principalmente durante o desenvolvimento, quando precisamos compartilhar arquivos do computador com o container.

Exemplos:

- Código-fonte de uma aplicação.
- Arquivos HTML, CSS e JavaScript.
- Arquivos de configuração.
- Projetos que precisam ser editados frequentemente.

### 8.2. Pontos de atenção

Embora sejam recursos muito úteis, é importante observar alguns cuidados:

- Um volume não é removido automaticamente quando o container é removido.
- Um Bind Mount permite que o container acesse arquivos do computador, podendo também modificá-los dependendo das permissões.
- Conectar um volume ou Bind Mount a um diretório já preenchido pode ocultar o conteúdo original daquele diretório.
- Remover um volume significa excluir os dados armazenados nele.
- Volumes e Bind Mounts não substituem a necessidade de backups.

## 9. Finalizando a prática

Depois de concluir os testes, realizamos a limpeza dos containers e do volume utilizado.

### 9.1. Parando e removendo o container

```powershell
docker stop nginx-bind
docker rm nginx-bind
```

Também removemos o container de teste anterior:

```powershell
docker rm nginx-volume-teste
```

### 9.2. Conferindo os containers

```powershell
docker ps -a
```

Após remover os containers restantes, a listagem ficou vazia.

### 9.3. Conferindo os volumes

```powershell
docker volume ls
```

Antes da limpeza, encontramos:

```text
DRIVER    VOLUME NAME
local     meu-volume
```

Como já havíamos comprovado a persistência dos dados, removemos o volume de teste:

```powershell
docker volume rm meu-volume
```

Depois, executamos novamente:

```powershell
docker volume ls
```

A listagem ficou vazia, confirmando que o volume havia sido removido.

**Observação:** a remoção de um volume é diferente da remoção de um container. Ao remover o volume, seus dados também são excluídos. Por isso, devemos ter cuidado antes de executar esse comando.

## 10. Boas práticas de armazenamento no Docker

Ao trabalhar com persistência de dados, algumas práticas ajudam a manter as aplicações organizadas e evitar perdas de informações.

- **Utilizar volumes para dados importantes:** especialmente em bancos de dados e aplicações que precisam preservar informações.
- **Separar os dados do ciclo de vida dos containers:** permitir recriar containers sem precisar excluir os dados.
- **Utilizar Bind Mounts durante o desenvolvimento:** facilitar a edição e o compartilhamento de arquivos.
- **Ter cuidado com permissões:** evitar conceder acesso desnecessário aos arquivos do computador.
- **Não remover volumes sem verificar seu conteúdo:** a exclusão pode causar perda permanente dos dados.
- **Realizar backups:** volumes oferecem persistência, mas não substituem uma estratégia de cópias de segurança.
- **Organizar os dados por aplicação:** utilizar nomes claros para facilitar a identificação dos volumes.

## 11. Resumo da aula

- Docker Volumes permitem armazenar dados independentemente dos containers.
- `docker volume create` cria um volume.
- `docker volume ls` lista os volumes existentes.
- `docker volume inspect` apresenta informações detalhadas de um volume.
- A opção `-v` permite conectar um volume a um container.
- Os dados de um volume continuam disponíveis mesmo após a remoção do container.
- Bind Mounts conectam arquivos ou diretórios do computador aos containers.
- Alterações nos arquivos compartilhados por Bind Mounts podem ser visualizadas sem reconstruir a imagem.
- Volumes são gerenciados pelo Docker, enquanto Bind Mounts utilizam caminhos do computador.
- `docker exec` permite executar comandos dentro de containers em funcionamento.
- `docker volume rm` remove um volume e os dados armazenados nele.
- Persistência de dados não substitui a necessidade de backups.

## 12. Conclusão

Volumes e Bind Mounts são mecanismos fundamentais para trabalhar com armazenamento no Docker.

Nesta aula, aprendemos como criar e gerenciar volumes, conectá-los a containers e comprovar que os dados permanecem disponíveis mesmo após a remoção de um container.

Também utilizamos Bind Mounts para compartilhar uma pasta do Windows com um container Nginx, observando como as alterações realizadas no VS Code apareceram imediatamente no navegador.

Com isso, compreendemos a diferença entre armazenamento gerenciado pelo Docker e compartilhamento direto de arquivos do computador, além da importância de separar os dados do ciclo de vida dos containers.