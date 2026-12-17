# 🐳₊˚⊹ Aula 06 - Redes no Docker

> 🌷 Aprendendo como os containers se comunicam entre si e com o mundo externo.

---

## 1. O que são redes no Docker?

As redes do Docker permitem que os containers se comuniquem entre si, com o computador host e com outras redes.

Uma aplicação pode ser dividida em diferentes serviços, cada um executado em seu próprio container.

Por exemplo:

- **Container da aplicação:** executa o sistema.
- **Container do banco de dados:** armazena as informações.
- **Container do servidor web:** recebe e encaminha as requisições HTTP.

Esses containers precisam trocar informações para que a aplicação funcione corretamente.

As redes do Docker permitem organizar essa comunicação, controlar quais containers podem se comunicar e manter o isolamento entre diferentes aplicações.

### 1.1. Como funciona a comunicação?

Imagine uma aplicação que utiliza dois containers: um para executar o sistema e outro para armazenar os dados.

```text
+------------------------+
|   Container aplicação |
|                        |
|   Sistema PHP          |
+------------------------+
             |
             | Comunicação
             v
+------------------------+
|   Container banco      |
|                        |
|   MySQL                |
+------------------------+
```

Nesse cenário, a aplicação precisa conseguir acessar o banco de dados para consultar, inserir e atualizar informações.

Quando os containers estão conectados à mesma rede Docker, eles podem se comunicar utilizando os mecanismos disponibilizados por essa rede.

### 1.2. O que é isolamento de rede?

O isolamento permite separar a comunicação de diferentes aplicações.

Por exemplo, podemos ter:

- Uma rede para os containers de desenvolvimento.
- Outra rede para os containers de homologação.
- Uma rede específica para os serviços de produção.

Dessa forma, não precisamos permitir que todos os containers se comuniquem indiscriminadamente.

O isolamento de rede contribui para a organização e a segurança das aplicações, embora não substitua outras medidas de controle de acesso.

## 2. Principais tipos de rede no Docker

O Docker possui diferentes drivers de rede, que determinam como os containers se conectam e se comunicam.

Nesta aula, conhecemos três dos principais:

| Driver | Funcionamento |
|---|---|
| `bridge` | Permite a comunicação entre containers conectados a uma rede bridge. |
| `host` | Compartilha diretamente a rede do host com o container. |
| `none` | Desativa a conectividade de rede externa do container, mantendo a interface de loopback. |

### 2.1. Rede bridge

A rede `bridge` permite que containers se comuniquem por meio de uma rede virtual criada pelo Docker.

É uma das opções mais utilizadas quando precisamos executar aplicações compostas por diferentes containers em um mesmo computador.

Existem duas situações importantes:

- **Bridge padrão:** rede criada automaticamente pelo Docker e utilizada quando não especificamos outra rede.
- **Bridge personalizada:** rede criada pelo usuário para conectar e organizar containers específicos.

As redes bridge personalizadas oferecem uma vantagem importante: a resolução automática de nomes por meio do DNS interno do Docker.

Isso permite que um container encontre outro utilizando seu nome, sem precisar conhecer seu endereço IP.

### 2.2. Rede host

O driver `host` permite que o container utilize diretamente a rede do computador host, sem receber uma rede virtual isolada da mesma maneira que acontece com a rede bridge.

Nesse modo, o container compartilha o espaço de rede do host.

Isso significa que não precisamos realizar o mapeamento de portas utilizando `-p`, pois a aplicação utiliza diretamente as portas disponíveis no ambiente host.

**Ponto de atenção:** o modo `host` reduz o isolamento de rede entre o container e o host. Além disso, seu comportamento e disponibilidade dependem da plataforma utilizada. No Docker Desktop, existem particularidades em relação ao funcionamento no Linux nativo.

### 2.3. Rede none

O driver `none` desativa a conectividade de rede externa do container.

O container mantém a interface de loopback, utilizada para comunicação interna com ele mesmo, mas não possui conectividade externa por meio de uma rede Docker.

Esse modo pode ser útil em situações nas quais uma aplicação não precisa se comunicar com outros serviços ou redes.

### 2.4. Comparando os drivers

| Característica | Bridge | Host | None |
|---|---|---|---|
| Rede virtual isolada | Sim | Não | Sem rede externa |
| Comunicação entre containers | Quando conectados à mesma rede | Depende da rede compartilhada | Não pela rede Docker |
| Resolução automática de nomes | Sim, em bridges personalizadas | Não é o recurso característico desse modo | Não |
| Conectividade externa | Pode existir | Utiliza a rede do host | Desativada |

Nesta aula, nosso foco foi a rede `bridge`, especialmente as redes criadas pelo próprio usuário (*user-defined bridge*).

## 3. Listando as redes existentes

O Docker cria algumas redes padrão automaticamente.

Para visualizar as redes disponíveis, utilizamos:

```powershell
docker network ls
```

Inicialmente, foram apresentadas três redes:

| Rede | Driver | Scope |
|---|---|---|
| `bridge` | bridge | local |
| `host` | host | local |
| `none` | null | local |

### 3.1. Entendendo as informações

- **NETWORK ID:** identificador único da rede.
- **NAME:** nome da rede.
- **DRIVER:** driver responsável pelo funcionamento da rede.
- **SCOPE:** escopo de utilização da rede.

O campo `Scope` indica onde a rede é utilizada. No nosso caso, as redes apresentadas possuem escopo `local`.

### 3.2. Diferença entre a bridge padrão e a personalizada

A rede `bridge` padrão é utilizada quando iniciamos um container sem especificar outra rede.

Entretanto, ela possui algumas limitações em relação às redes personalizadas.

Nas redes bridge criadas pelo usuário, o Docker disponibiliza resolução automática de nomes entre os containers conectados.

Isso significa que podemos utilizar o nome de um container para localizar outro, sem precisar consultar seu endereço IP manualmente.

Por esse motivo, as redes bridge personalizadas são geralmente preferíveis quando precisamos conectar diferentes serviços de uma aplicação.

## 4. Criando uma rede personalizada

Para organizar a comunicação entre nossos containers, criamos uma rede chamada `minha-rede`.

Utilizamos o comando:

```powershell
docker network create minha-rede
```

Por padrão, o Docker criou essa rede utilizando o driver `bridge`.

Em seguida, executamos novamente:

```powershell
docker network ls
```

A nova rede apareceu com as seguintes configurações:

| Propriedade | Valor |
|---|---|
| Nome | `minha-rede` |
| Driver | `bridge` |
| Scope | `local` |

### 4.1. O que acontece quando criamos uma rede?

Ao executar `docker network create`, o Docker cria uma rede virtual que poderá ser utilizada pelos containers.

Essa rede possui configurações próprias, como:

- Identificador.
- Driver.
- Sub-rede.
- Gateway.
- Configurações de conectividade.

O Docker também pode atribuir endereços IP automaticamente aos containers conectados.

Dessa forma, não precisamos configurar manualmente todos os detalhes de rede para realizar a comunicação básica entre os serviços.

## 5. Conectando containers à rede

Depois de criar a rede, precisamos conectar os containers a ela.

Para isso, utilizamos a opção `--network` no comando `docker run`.

Criamos dois containers utilizando a imagem `nginx:latest` e conectando ambos à rede `minha-rede`.

### 5.1. Criando o primeiro container

```powershell
docker run -d --name container1 --network minha-rede nginx:latest
```

### 5.2. Criando o segundo container

```powershell
docker run -d --name container2 --network minha-rede nginx:latest
```

### 5.3. Verificando os containers

Para verificar se estavam em execução, utilizamos:

```powershell
docker ps
```

Os dois containers apareceram com status `Up`.

### 5.4. Entendendo os parâmetros

| Parâmetro | Função |
|---|---|
| `docker run` | Cria e inicia um container. |
| `-d` | Executa o container em segundo plano. |
| `--name` | Define o nome do container. |
| `--network` | Conecta o container à rede especificada. |
| `nginx:latest` | Imagem utilizada para criar o container. |

Com isso, os dois containers passaram a fazer parte da mesma rede personalizada.

Isso permite que eles se comuniquem diretamente pela rede interna do Docker.

## 6. Comunicação entre containers

Uma das principais vantagens das redes bridge personalizadas é a resolução automática de nomes por meio do DNS interno do Docker.

DNS significa *Domain Name System* e é um sistema utilizado para traduzir nomes em endereços IP.

No Docker, esse mecanismo permite que um container encontre outro utilizando seu nome, sem precisar descobrir manualmente seu endereço IP.

### 6.1. Por que utilizar nomes em vez de endereços IP?

Cada container conectado à rede recebe um endereço IP.

Entretanto, esses endereços podem mudar quando containers são removidos e recriados.

Se uma aplicação depender diretamente de um endereço IP fixo, poderá apresentar problemas quando o endereço mudar.

Utilizando o nome do container, o Docker consegue resolver automaticamente o endereço IP correspondente dentro da rede personalizada.

Por exemplo:

```text
container1 → container2
```

O container1 pode localizar o container2 utilizando simplesmente o nome `container2`.

### 6.2. Testando a resolução de nomes

Primeiro, testamos a comunicação do `container1` para o `container2`:

```powershell
docker exec container1 getent hosts container2
```

Resultado:

```text
172.18.0.3      container2
```

Depois, testamos no sentido contrário:

```powershell
docker exec container2 getent hosts container1
```

Resultado:

```text
172.18.0.2      container1
```

Os resultados demonstraram que os dois containers conseguiram resolver os nomes um do outro.

### 6.3. Entendendo o comando

| Parte | Função |
|---|---|
| `docker exec` | Executa um comando dentro de um container em funcionamento. |
| `container1` ou `container2` | Identifica o container no qual o comando será executado. |
| `getent hosts` | Consulta informações de resolução de nomes. |
| `container2` ou `container1` | Nome do container que queremos localizar. |

O comando `getent hosts` consulta os mecanismos de resolução de nomes disponíveis no ambiente Linux do container.

Nesse caso, ele permitiu verificar se o DNS interno do Docker conseguia localizar o outro container.

**Importante:** os endereços IP apresentados são os resultados observados durante nossa prática. Eles não são valores fixos e podem ser diferentes em outras execuções.

## 7. Testando a comunicação HTTP

Além de localizar o outro container, também testamos a comunicação HTTP.

HTTP significa *Hypertext Transfer Protocol* e é um protocolo utilizado na comunicação entre clientes e servidores web.

Como nossos dois containers utilizam a imagem Nginx, cada um possui um servidor web em execução.

Executamos dentro do `container1`:

```powershell
docker exec container1 curl http://container2
```

O comando retornou o HTML da página padrão do Nginx, incluindo a mensagem:

```text
Welcome to nginx!
```

Isso comprovou que o `container1` conseguiu acessar o serviço Nginx executado no `container2`.

### 7.1. Entendendo o comando

| Parte | Função |
|---|---|
| `docker exec` | Executa um comando dentro de um container em funcionamento. |
| `container1` | Container de origem da requisição. |
| `curl` | Ferramenta utilizada para realizar requisições HTTP e outras transferências de dados. |
| `http://container2` | Endereço do serviço que queremos acessar. |

Quando executamos `curl`, o container1 utiliza o DNS interno do Docker para localizar `container2` e, em seguida, realiza uma requisição HTTP ao servidor Nginx.

### 7.2. Por que não precisamos publicar a porta com `-p`?

Uma observação importante da prática foi que não utilizamos `-p` para publicar a porta 80 no computador.

Isso aconteceu porque os dois containers estavam conectados à mesma rede bridge personalizada.

O Docker permite que containers conectados à mesma rede se comuniquem diretamente por meio de seus endereços e portas internas.

Portanto, existem duas situações diferentes:

- **Comunicação interna:** um container acessa outro pela rede Docker, sem precisar publicar a porta no computador.
- **Acesso externo:** quando queremos acessar um serviço a partir do computador host ou de outra rede, podemos precisar publicar uma porta utilizando `-p`.

Por exemplo:

```powershell
docker run -d --name meu-nginx -p 8080:80 nginx:latest
```

Nesse caso, a porta 8080 do computador é direcionada para a porta 80 do container.

Essa publicação não é necessária para a comunicação entre containers que já estão conectados à mesma rede Docker.

## 8. Inspecionando a rede

Para visualizar os detalhes de uma rede, utilizamos:

```powershell
docker network inspect minha-rede
```

Esse comando apresenta informações detalhadas sobre a configuração da rede e os containers conectados a ela.

Entre as informações apresentadas durante nossa prática, estavam:

| Propriedade | Valor observado |
|---|---|
| Nome | `minha-rede` |
| Driver | `bridge` |
| Sub-rede | `172.18.0.0/16` |
| Gateway | `172.18.0.1` |
| IPv4 | Habilitado |
| IPv6 | Desabilitado |
| Scope | `local` |

### 8.1. Entendendo as principais propriedades

- **Name:** nome da rede.
- **Driver:** tipo de rede utilizado.
- **Subnet:** faixa de endereços IP disponibilizada para a rede.
- **Gateway:** endereço utilizado como ponto de comunicação com outras redes.
- **EnableIPv4:** indica se o IPv4 está habilitado.
- **EnableIPv6:** indica se o IPv6 está habilitado.
- **Scope:** escopo de utilização da rede.

### 8.2. Containers conectados

O comando também apresentou informações sobre os containers conectados à rede.

Durante nossa prática, encontramos:

| Container | Endereço IP |
|---|---|
| `container1` | `172.18.0.2` |
| `container2` | `172.18.0.3` |

Além dos endereços IP, o Docker apresenta informações como:

- Identificadores dos containers.
- Endereços MAC.
- Configurações de conectividade.
- Endereços IP atribuídos.

Essas informações são úteis para investigar problemas de comunicação e verificar se os containers estão conectados à rede correta.

## 9. Limpando o ambiente

Após os testes, removemos os recursos criados durante a aula.

### 9.1. Parando os containers

Primeiro, interrompemos os dois containers:

```powershell
docker stop container1 container2
```

O comando `docker stop` solicita que os containers sejam encerrados.

### 9.2. Removendo os containers

Depois, removemos os containers parados:

```powershell
docker rm container1 container2
```

### 9.3. Removendo a rede personalizada

Com os containers removidos, excluímos a rede criada durante a prática:

```powershell
docker network rm minha-rede
```

Uma rede não pode ser removida enquanto ainda possui containers conectados a ela. Por isso, precisamos remover ou desconectar os containers antes.

### 9.4. Conferindo as redes restantes

Por fim, verificamos as redes disponíveis:

```powershell
docker network ls
```

O resultado apresentou novamente apenas as três redes padrão:

- `bridge`
- `host`
- `none`

A limpeza foi concluída com sucesso.

## 10. Boas práticas com redes Docker

Ao trabalhar com redes, algumas práticas ajudam a manter as aplicações organizadas e seguras.

- **Criar redes personalizadas:** utilizar redes específicas para organizar os serviços de cada aplicação.
- **Evitar depender de IPs fixos:** preferir nomes de containers ou nomes de serviços quando houver DNS disponível.
- **Publicar somente as portas necessárias:** evitar expor serviços desnecessariamente ao computador host ou à rede externa.
- **Separar serviços por rede:** limitar a comunicação entre componentes que não precisam trocar informações.
- **Inspecionar as redes:** utilizar `docker network inspect` para investigar configurações e conexões.
- **Remover recursos não utilizados:** evitar manter redes e containers de testes sem necessidade.
- **Considerar a segurança:** a comunicação em uma mesma rede não substitui autenticação, autorização ou proteção das aplicações.

## 11. Resumo da aula

- Redes Docker permitem a comunicação entre containers.
- Conhecemos os drivers `bridge`, `host` e `none`.
- A rede bridge padrão é diferente das redes bridge personalizadas.
- Redes personalizadas oferecem resolução automática de nomes por meio do DNS interno do Docker.
- `docker network ls` lista as redes existentes.
- `docker network create` cria uma rede personalizada.
- `--network` conecta um container à rede especificada.
- Containers conectados à mesma rede podem se comunicar diretamente.
- `getent hosts` permite verificar a resolução de nomes.
- `curl` permite testar a comunicação HTTP entre serviços.
- A comunicação interna entre containers não exige publicação de portas com `-p`.
- `docker network inspect` apresenta informações detalhadas de uma rede.
- `docker network rm` remove uma rede que não possui containers conectados.

## 12. Conclusão

As redes são fundamentais para executar aplicações compostas por diferentes containers.

Nesta aula, aprendemos a listar e criar redes Docker, conectar containers a uma rede personalizada e testar a comunicação entre eles.

Também compreendemos como funciona a resolução automática de nomes por meio do DNS interno, utilizando os nomes dos containers em vez de depender diretamente de seus endereços IP.

Por fim, testamos a comunicação HTTP entre dois servidores Nginx e observamos que não precisamos publicar portas no computador para permitir a comunicação interna entre containers conectados à mesma rede.

Com esses conhecimentos, temos uma base importante para trabalhar com aplicações que utilizam múltiplos serviços, como sistemas PHP conectados a bancos de dados MySQL.