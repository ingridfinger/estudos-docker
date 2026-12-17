# 🐳₊˚⊹ Aula 04 - Dockerfile e construção de imagens

> 🌷 Aprendendo a criar imagens Docker personalizadas a partir de um Dockerfile e executar aplicações em containers.

---

## 1. O que é um Dockerfile?

O **Dockerfile** é um arquivo de texto que contém instruções utilizadas pelo Docker para construir uma imagem personalizada.

Por meio dele, podemos definir como o ambiente da aplicação será preparado, quais arquivos serão adicionados e qual processo deverá ser executado quando um container for iniciado.

Entre as configurações que podemos definir estão:

- Qual imagem será utilizada como base.
- Quais arquivos serão adicionados à imagem.
- Quais comandos serão executados durante a construção.
- Qual será o diretório de trabalho da aplicação.
- Quais portas serão utilizadas pela aplicação.
- Qual comando será executado quando o container iniciar.

O Dockerfile permite automatizar a construção de imagens e manter um padrão na configuração dos ambientes.

### 1.1. Como funciona o processo?

O processo de construção e execução de uma aplicação pode ser representado da seguinte maneira:

```text
Dockerfile
    |
    | docker build
    v
Imagem personalizada
    |
    | docker run
    v
Container
    |
    v
Aplicação em execução
```

Cada etapa possui uma finalidade:

1. **Dockerfile:** contém as instruções utilizadas para preparar a imagem.
2. **docker build:** interpreta as instruções e constrói a imagem.
3. **Imagem:** armazena a estrutura necessária para criar containers.
4. **docker run:** cria e inicia um container utilizando a imagem.
5. **Container:** executa a aplicação.

É importante entender que o Dockerfile não é executado diretamente como um programa. Ele é interpretado pelo Docker durante o processo de construção da imagem.

## 2. Principais instruções do Dockerfile

Um Dockerfile pode conter diferentes instruções, cada uma responsável por uma etapa da construção ou configuração da imagem.

As instruções mais utilizadas incluem:

| Instrução | Função |
|---|---|
| `FROM` | Define a imagem base utilizada na construção. |
| `WORKDIR` | Define o diretório de trabalho dentro da imagem. |
| `COPY` | Copia arquivos do contexto de construção para dentro da imagem. |
| `ADD` | Adiciona arquivos ou recursos à imagem, com funcionalidades adicionais em relação ao `COPY`. |
| `RUN` | Executa comandos durante a construção da imagem. |
| `CMD` | Define o comando padrão executado quando o container inicia. |
| `ENTRYPOINT` | Define o executável principal do container. |
| `EXPOSE` | Documenta a porta que a aplicação utiliza dentro do container. |
| `ENV` | Define variáveis de ambiente disponíveis no container. |

Nem todas essas instruções precisam aparecer em todos os Dockerfiles. A escolha depende das necessidades da aplicação.

### 2.1. Entendendo as instruções utilizadas na prática

**FROM**

Define a imagem base que será utilizada para construir a nova imagem.

Exemplo:

```dockerfile
FROM nginx:latest
```

Nesse caso, utilizamos a imagem do Nginx como ponto de partida para criar nossa imagem personalizada.

**WORKDIR**

Define o diretório de trabalho dentro da imagem.

Exemplo:

```dockerfile
WORKDIR /app
```

A partir dessa instrução, comandos como `RUN`, `COPY` e outros que utilizam caminhos relativos passam a considerar esse diretório como referência.

**COPY**

Copia arquivos ou diretórios do contexto de construção para dentro da imagem.

Exemplo:

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Nesse caso, o arquivo `index.html` presente no contexto de construção é copiado para o diretório utilizado pelo Nginx para disponibilizar páginas HTML.

**RUN**

Executa comandos durante a construção da imagem.

É utilizado, por exemplo, para instalar dependências e preparar o ambiente.

Exemplo:

```dockerfile
RUN apt-get update
```

Esse comando é executado durante o processo de construção, e não a cada inicialização do container.

**CMD**

Define o comando padrão que será executado quando o container for iniciado.

Exemplo:

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

A instrução `CMD` pode ser substituída por parâmetros informados no momento da execução do container, dependendo da forma como ele foi configurado.

**EXPOSE**

Documenta a porta utilizada pela aplicação dentro do container.

Exemplo:

```dockerfile
EXPOSE 80
```

Essa instrução não publica automaticamente a porta no computador. Para permitir o acesso externo, precisamos configurar o mapeamento de portas ao executar o container.

### 2.2. Diferença entre RUN, CMD e ENTRYPOINT

Essas três instruções possuem finalidades diferentes:

| Instrução | Quando é utilizada? | Finalidade |
|---|---|---|
| `RUN` | Durante a construção da imagem. | Executa comandos para preparar o ambiente. |
| `CMD` | Quando o container é iniciado. | Define o comando ou os argumentos padrão. |
| `ENTRYPOINT` | Quando o container é iniciado. | Define o executável principal do container. |

Uma forma simples de lembrar:

- `RUN` prepara a imagem.
- `CMD` define o comportamento padrão de inicialização.
- `ENTRYPOINT` define o processo principal que será executado.

### 2.3. Entendendo o EXPOSE e o mapeamento de portas

É importante não confundir `EXPOSE` com a publicação de portas.

No Dockerfile:

```dockerfile
EXPOSE 80
```

A instrução documenta que a aplicação utiliza a porta 80 dentro do container.

Já no comando de execução:

```bash
docker run -p 8080:80 nginx
```

O parâmetro `-p` publica a porta 80 do container por meio da porta 8080 do computador.

Portanto:

- `EXPOSE`: documenta a porta utilizada pela aplicação.
- `-p`: configura o encaminhamento de tráfego entre o computador e o container.

## 3. Criando nosso primeiro projeto

Para colocar os conceitos em prática, criamos uma pasta chamada `projeto-dockerfile`.

Dentro dela, criamos dois arquivos:

```text
projeto-dockerfile/
├── Dockerfile
└── index.html
```

Cada arquivo possui uma responsabilidade:

- **Dockerfile:** contém as instruções para construir a imagem personalizada.
- **index.html:** contém o conteúdo da página que será disponibilizada pelo Nginx.

Essa organização mantém os arquivos necessários à construção da imagem dentro do mesmo contexto de projeto.

### 3.1. Arquivo index.html

Criamos uma página HTML simples para ser servida pelo Nginx:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu primeiro Dockerfile</title>
</head>
<body>
    <h1>Olá, Docker! 🐳</h1>
    <p>Minha primeira página servida por uma imagem personalizada.</p>
</body>
</html>
```

Esse arquivo contém o conteúdo que será apresentado no navegador quando acessarmos o servidor web.

O Nginx utiliza um diretório padrão para disponibilizar páginas HTML. Na imagem utilizada, esse diretório é:

```text
/usr/share/nginx/html/
```

Por isso, posteriormente, copiamos nosso arquivo para esse local.

## 4. Criando nosso Dockerfile

Em seguida, criamos um arquivo chamado exatamente `Dockerfile`, sem extensão, com as seguintes instruções:

```dockerfile
# Define a imagem base que será utilizada
FROM nginx:latest

# Copia nossa página HTML para a pasta padrão do Nginx
COPY index.html /usr/share/nginx/html/index.html

# Documenta a porta utilizada pela aplicação
EXPOSE 80
```

### 4.1. Entendendo o arquivo

**1. FROM nginx:latest**

```dockerfile
FROM nginx:latest
```

Define a imagem do Nginx como base para a construção da nossa imagem personalizada.

Isso significa que não precisamos configurar manualmente um servidor web do zero. Aproveitamos uma imagem que já contém o Nginx e seus componentes necessários.

**2. COPY**

```dockerfile
COPY index.html /usr/share/nginx/html/index.html
```

Copia o arquivo `index.html` do contexto de construção para o diretório padrão de páginas do Nginx dentro da imagem.

Dessa forma, nossa página personalizada passa a substituir o arquivo HTML padrão disponibilizado pela imagem base.

**3. EXPOSE 80**

```dockerfile
EXPOSE 80
```

Documenta que o serviço utiliza a porta 80 dentro do container.

Essa instrução não realiza a publicação da porta. O acesso pelo navegador será configurado posteriormente com o parâmetro `-p`.

## 5. Construindo nossa imagem

Com os arquivos preparados, executamos o comando:

```powershell
docker build -t minha-pagina:v1 .
```

Esse comando solicita ao Docker a construção de uma imagem personalizada a partir do Dockerfile.

### 5.1. Entendendo o comando

| Parte | Significado |
|---|---|
| `docker build` | Constrói uma imagem Docker. |
| `-t` | Define o nome e a tag da imagem. |
| `minha-pagina:v1` | Nome da imagem (`minha-pagina`) e sua tag (`v1`). |
| `.` | Indica que o contexto de construção é a pasta atual. |

### 5.2. O que é o contexto de construção?

O contexto de construção (*build context*) é o conjunto de arquivos e diretórios que o Docker pode acessar durante o processo de construção da imagem.

No comando:

```powershell
docker build -t minha-pagina:v1 .
```

O ponto final representa o diretório atual.

Como o `Dockerfile` e o `index.html` estavam dentro da pasta `projeto-dockerfile`, executamos o comando a partir dela.

Isso permitiu que o Docker encontrasse os arquivos necessários para executar a instrução `COPY`.

É importante lembrar que somente arquivos disponíveis no contexto de construção podem ser copiados dessa maneira.

Também podemos utilizar um arquivo `.dockerignore` para excluir do contexto arquivos que não precisam participar da construção, como arquivos temporários, dependências locais ou informações sensíveis.

### 5.3. O que acontece durante o build?

Durante a construção da imagem, o Docker:

1. Identifica o contexto de construção.
2. Localiza e interpreta o Dockerfile.
3. Obtém ou reutiliza a imagem base `nginx:latest`.
4. Executa as instruções na ordem definida.
5. Copia o arquivo `index.html` para o diretório especificado.
6. Registra as configurações da imagem.
7. Gera a imagem personalizada `minha-pagina:v1`.

### 5.4. Entendendo o cache de construção

O Docker pode utilizar um mecanismo de cache para evitar a repetição de etapas que já foram executadas e cujos resultados continuam válidos.

Por exemplo, como a imagem Nginx já havia sido baixada na aula anterior, o Docker pôde reutilizá-la durante a construção.

Além disso, quando construímos novamente uma imagem sem modificar determinadas instruções ou seus arquivos de entrada, o Docker pode aproveitar etapas anteriores armazenadas em cache.

Isso torna o processo de construção mais eficiente.

Entretanto, quando modificamos um arquivo utilizado em uma instrução `COPY`, por exemplo, a etapa correspondente precisa ser executada novamente. Etapas posteriores também podem precisar ser reconstruídas.

### 5.5. Resultado da construção

A construção foi concluída com sucesso e gerou a imagem personalizada:

```text
minha-pagina:v1
```

Podemos confirmar que ela está armazenada localmente utilizando:

```powershell
docker images
```

Esse comando lista as imagens disponíveis no ambiente Docker.

## 6. Executando nosso container

Depois de construir a imagem, criamos um container com o comando:

```powershell
docker run -d -p 8080:80 --name minha-pagina minha-pagina:v1
```

Esse comando cria e inicia um container utilizando a imagem que acabamos de construir.

### 6.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker run` | Cria e inicia um container. |
| `-d` | Executa o container em segundo plano. |
| `-p 8080:80` | Mapeia a porta 8080 do computador para a porta 80 do container. |
| `--name minha-pagina` | Define o nome do container. |
| `minha-pagina:v1` | Define a imagem utilizada. |

### 6.2. Testando no navegador

Com o container em execução, acessamos o endereço:

```text
http://localhost:8080
```

A página personalizada foi exibida corretamente, mostrando a mensagem:

**Olá, Docker! 🐳**

Inicialmente, o navegador ainda apresentou a página padrão do Nginx. Após atualizar utilizando `Ctrl + F5`, a página criada por nós foi exibida.

O atalho `Ctrl + F5` força uma atualização da página, solicitando novamente os recursos ao servidor e evitando o uso de determinados conteúdos armazenados no cache do navegador.

Esse teste confirmou que:

- A imagem personalizada foi construída corretamente.
- O container foi iniciado com sucesso.
- O Nginx conseguiu disponibilizar nosso arquivo HTML.
- O mapeamento de portas permitiu acessar a aplicação pelo navegador.

## 7. Verificando o conteúdo dentro do container

Para confirmar se nosso HTML havia sido copiado corretamente, executamos:

```powershell
docker exec minha-pagina cat /usr/share/nginx/html/index.html
```

Esse comando executa o programa `cat` dentro do container em funcionamento, exibindo o conteúdo do arquivo HTML.

### 7.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker exec` | Executa um comando em um container em funcionamento. |
| `minha-pagina` | Nome do container no qual o comando será executado. |
| `cat` | Comando utilizado para exibir o conteúdo de um arquivo. |
| `/usr/share/nginx/html/index.html` | Caminho do arquivo dentro do container. |

O resultado exibiu o conteúdo do arquivo HTML armazenado dentro do container.

Isso confirmou que a instrução `COPY` havia funcionado corretamente.

É importante lembrar que `docker exec` não cria um novo container. Ele apenas executa um comando em um container que já está em funcionamento.

## 8. Imagem x Container: reforçando o conceito

Durante a prática, vimos novamente que imagem e container são elementos diferentes.

- **Imagem:** contém os arquivos e as configurações utilizados como base para criar containers.
- **Container:** é uma instância criada a partir de uma imagem, na qual a aplicação é executada.

Também aprendemos que, na configuração utilizada, o arquivo HTML é copiado para dentro da imagem durante a construção.

Isso significa que o arquivo original no computador e o arquivo armazenado na imagem são cópias independentes.

### 8.1. O que acontece quando alteramos o HTML?

Imagine que modificamos o arquivo `index.html` original no computador.

Essa alteração não atualiza automaticamente:

- A imagem que já foi construída.
- O container que já foi criado a partir dessa imagem.

Isso acontece porque o conteúdo foi copiado durante o processo de construção.

Para aplicar uma alteração, precisamos:

1. Modificar o arquivo HTML original.
2. Construir novamente a imagem.
3. Atualizar ou recriar o container utilizando a imagem atualizada.

Por exemplo, podemos construir uma nova versão:

```powershell
docker build -t minha-pagina:v2 .
```

Depois, precisamos criar um container utilizando a nova imagem, em vez de continuar utilizando o container anterior.

### 8.2. Volumes e Bind Mounts

Mais adiante, estudaremos **Volumes e Bind Mounts**, que permitem compartilhar arquivos e diretórios entre o computador e os containers.

Esses recursos são especialmente úteis durante o desenvolvimento, pois permitem trabalhar com arquivos sem precisar reconstruir a imagem a cada alteração.

Entretanto, eles possuem finalidades diferentes:

- **Volumes:** gerenciados pelo Docker e utilizados principalmente para persistência de dados.
- **Bind Mounts:** conectam um arquivo ou diretório específico do computador a um caminho dentro do container.

## 9. Finalizando a prática

Depois de testar nossa aplicação, realizamos a limpeza do ambiente.

### 9.1. Parando o container

```powershell
docker stop minha-pagina
```

O comando interrompe a execução do container, mas não o remove.

### 9.2. Removendo o container

```powershell
docker rm minha-pagina
```

O comando remove o container, desde que esteja parado.

### 9.3. Conferindo os containers

```powershell
docker ps -a
```

Utilizamos esse comando para verificar os containers existentes.

Após a remoção, o container `minha-pagina` não apareceu mais na listagem.

### 9.4. Conferindo as imagens

```powershell
docker images
```

Nossa imagem personalizada continuou armazenada:

```text
minha-pagina:v1
```

Isso confirmou novamente que remover um container não significa remover a imagem utilizada para criá-lo.

Se quiséssemos remover a imagem, poderíamos utilizar:

```powershell
docker rmi minha-pagina:v1
```

Esse comando remove a imagem local, desde que ela não esteja sendo utilizada por containers existentes.

## 10. Boas práticas ao trabalhar com Dockerfiles

Ao criar Dockerfiles, algumas práticas ajudam a manter as imagens organizadas, eficientes e seguras.

- **Escolher imagens base confiáveis:** utilizar imagens oficiais ou de fontes conhecidas.
- **Preferir versões específicas:** evitar depender de `latest` quando for importante manter previsibilidade entre ambientes.
- **Organizar as instruções:** manter o Dockerfile simples e fácil de compreender.
- **Aproveitar o cache:** organizar as etapas de construção para evitar reconstruções desnecessárias.
- **Utilizar `.dockerignore`:** evitar enviar arquivos desnecessários ou sensíveis para o contexto de construção.
- **Evitar credenciais no Dockerfile:** senhas e tokens não devem ser incluídos diretamente nas instruções da imagem.
- **Construir imagens menores:** incluir somente os componentes necessários para executar a aplicação.
- **Testar a imagem:** verificar se o container inicia e se a aplicação funciona corretamente.

## 11. Resumo da aula

- Dockerfile é um arquivo que contém instruções para construir imagens personalizadas.
- `FROM` define a imagem base.
- `WORKDIR` define o diretório de trabalho.
- `COPY` copia arquivos para dentro da imagem.
- `RUN` executa comandos durante a construção.
- `CMD` define o comando padrão executado na inicialização do container.
- `ENTRYPOINT` define o executável principal do container.
- `EXPOSE` documenta a porta utilizada pela aplicação.
- `docker build` constrói imagens personalizadas.
- O contexto de construção determina quais arquivos podem ser utilizados durante o build.
- O Docker pode reutilizar etapas armazenadas em cache para acelerar construções.
- `docker run` cria e inicia containers.
- `docker exec` permite executar comandos dentro de containers em funcionamento.
- Alterações em arquivos copiados para a imagem exigem uma nova construção para serem aplicadas.
- Volumes e Bind Mounts permitem compartilhar arquivos e dados entre o computador e os containers.

## 12. Conclusão

O Dockerfile permite automatizar a construção de imagens personalizadas, definindo como uma aplicação e seus componentes serão organizados para execução em containers.

Nesta aula, aprendemos a utilizar instruções como `FROM`, `COPY` e `EXPOSE`, construímos nossa primeira imagem personalizada baseada no Nginx e executamos um container para disponibilizar uma página HTML.

Também verificamos o conteúdo armazenado dentro do container, compreendemos a diferença entre arquivos locais, imagens e containers e realizamos a limpeza dos recursos utilizados.

Esses conhecimentos são fundamentais para criar ambientes personalizados e preparar aplicações para execução com Docker.