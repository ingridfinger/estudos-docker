# 🐳₊˚⊹ Aula 11 - Logs, inspeção e diagnóstico de problemas

> 🌷 Aprendendo a monitorar containers, consultar informações detalhadas e identificar possíveis problemas utilizando ferramentas do Docker.

---

## 1. Consultando logs de containers

Os **logs** permitem acompanhar as mensagens produzidas pelos processos executados dentro de um container.

São muito úteis para entender o comportamento de uma aplicação, verificar se ela iniciou corretamente e identificar possíveis erros durante sua execução.

Por meio dos logs, podemos encontrar informações como:

- Mensagens de inicialização;
- Conexões estabelecidas;
- Operações realizadas pela aplicação;
- Avisos e mensagens informativas;
- Erros ocorridos durante a execução.

### 1.1. Visualizando todos os logs

Para consultar os registros de um container, utilizamos:

```powershell
docker logs mysql-aula10
```

O comando exibiu os registros de inicialização do MySQL, incluindo:

- Inicialização do servidor;
- Preparação do banco de dados;
- Inicialização do InnoDB;
- Configuração das conexões;
- Mensagem `ready for connections`.

A mensagem `ready for connections` confirmou que o servidor MySQL estava pronto para receber conexões na porta 3306.

### 1.2. Exibindo apenas as últimas linhas

Quando queremos consultar somente as mensagens mais recentes, podemos utilizar a opção `--tail`.

```powershell
docker logs --tail 5 mysql-aula10
```

O comando exibe apenas as cinco últimas linhas dos logs.

Essa opção é especialmente útil quando um container produz muitos registros e queremos analisar somente as mensagens mais recentes.

### 1.3. Acompanhando os logs em tempo real

Também podemos acompanhar novas mensagens à medida que são produzidas:

```powershell
docker logs -f mysql-aula10
```

A opção `-f` significa *follow* e permite acompanhar os registros continuamente.

Para interromper a visualização, utilizamos `Ctrl + C`.

**Importante:** isso não interrompe o container. Apenas encerra o acompanhamento dos logs no terminal.

### 1.4. Quando utilizar cada opção?

| Comando | Finalidade |
|---|---|
| `docker logs mysql-aula10` | Consulta os logs disponíveis. |
| `docker logs --tail 5 mysql-aula10` | Exibe somente as últimas cinco linhas. |
| `docker logs -f mysql-aula10` | Acompanha os novos registros em tempo real. |

Os logs são uma das primeiras ferramentas que podemos utilizar quando um serviço apresenta comportamento inesperado.

---

## 2. Inspecionando containers com docker inspect

O comando `docker inspect` permite consultar informações detalhadas sobre um container.

Entre as informações disponíveis, encontramos:

- Estado atual;
- Imagem utilizada;
- Configurações de inicialização;
- Variáveis de ambiente;
- Configurações de rede;
- Portas publicadas;
- Volumes associados;
- Informações de saúde (*healthcheck*);
- Código de saída e possíveis erros.

Para visualizar todas as informações, executamos:

```powershell
docker inspect mysql-aula10
```

O resultado é apresentado em formato JSON, uma estrutura organizada de dados que pode conter muitas informações sobre o recurso inspecionado.

### 2.1. Informações importantes

Durante a inspeção do `mysql-aula10`, identificamos:

| Informação | Resultado observado |
|---|---|
| Estado | `running` |
| Em execução | `true` |
| Estado de saúde | `healthy` |
| Reinicializações | `0` |
| Imagem | `mysql:8.4` |
| Porta | `3306` |
| Rede | `aula-10_default` |
| Volume | `aula-09_mysql_data` |
| IP interno | `172.19.0.2` |

Essas informações ajudam a entender como o container está configurado e qual é sua situação no momento da consulta.

**Observação:** valores como IP interno, quantidade de reinicializações e uso de recursos podem mudar conforme o ambiente e o tempo de execução. Os valores apresentados são os observados durante a prática.

### 2.2. Diferença entre running e healthy

Durante a inspeção, encontramos dois estados importantes:

- **Running:** indica que o container está em execução.
- **Healthy:** indica que o container passou no teste de saúde (*healthcheck*) configurado.

Esses estados representam informações diferentes.

Um container pode estar em execução sem estar saudável. Isso acontece porque o Docker consegue verificar se o processo principal continua ativo, mas isso não significa necessariamente que a aplicação esteja funcionando corretamente.

O `healthcheck` permite realizar verificações adicionais para avaliar a saúde do serviço.

No nosso caso, o MySQL apresentou os dois estados positivos:

```text
Status: running
Health: healthy
```

Isso indicou que o container estava em execução e havia passado na verificação de saúde configurada.

### 2.3. Consultando informações específicas com --format

O comando `docker inspect` pode apresentar uma grande quantidade de informações.

Quando precisamos consultar apenas um campo, podemos utilizar a opção `--format`.

Ela permite selecionar informações específicas utilizando templates.

Para consultar o estado de saúde:

```powershell
docker inspect --format='{{.State.Health.Status}}' mysql-aula10
```

**Resultado:**

```text
healthy
```

Também utilizamos o comando abaixo para consultar o endereço IP interno:

```powershell
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mysql-aula10
```

**Resultado observado:**

```text
172.19.0.2
```

Nesse comando:

- `.NetworkSettings.Networks` acessa as redes conectadas ao container.
- `range` percorre as redes encontradas.
- `.IPAddress` recupera o endereço IP de cada rede.

O endereço IP interno permite identificar como o container está conectado à rede Docker naquele momento.

**Importante:** não devemos considerar esse IP fixo. Ele pode mudar quando o container é recriado ou quando sua configuração de rede é alterada.

### 2.4. Por que utilizar --format?

A opção `--format` facilita a consulta de informações específicas sem precisar analisar toda a saída JSON.

Podemos utilizá-la para verificar estados, códigos de saída, endereços IP e outros campos disponíveis na estrutura retornada pelo `docker inspect`.

---

## 3. Monitorando recursos com docker stats

O comando `docker stats` permite acompanhar o consumo de recursos dos containers em execução.

Executamos:

```powershell
docker stats
```

Durante a prática, observamos os seguintes dados do `mysql-aula10`:

| Métrica | Resultado observado | Significado |
|---|---:|---|
| CPU % | 5,13% | Percentual de utilização da CPU. |
| MEM USAGE | 459,6 MiB | Memória utilizada pelo container. |
| MEM LIMIT | 3,709 GiB | Limite de memória apresentado. |
| MEM % | 12,10% | Percentual do limite de memória utilizado. |
| NET I/O | 5,49 kB / 4,5 kB | Dados recebidos e enviados pela rede. |
| BLOCK I/O | 134 MB / 17 MB | Dados lidos e escritos em dispositivos de armazenamento. |
| PIDS | 35 | Quantidade de processos e tarefas contabilizados. |

O comando atualiza as informações continuamente, permitindo acompanhar o comportamento dos containers enquanto estão em execução.

Para sair da visualização, utilizamos `Ctrl + C`.

### 3.1. Entendendo as métricas

**CPU %**

Representa a utilização da CPU pelo container em relação aos recursos de processamento disponíveis.

**MEM USAGE / MEM LIMIT**

Apresenta a quantidade de memória utilizada e o limite considerado pelo Docker.

**MEM %**

Mostra o percentual da memória utilizada em relação ao limite apresentado.

**NET I/O**

Representa o volume de dados recebidos e enviados pela rede.

**BLOCK I/O**

Apresenta a quantidade de dados lidos e escritos nos dispositivos de armazenamento.

**PIDS**

Indica a quantidade de processos e tarefas contabilizados no container.

### 3.2. Por que monitorar recursos?

O monitoramento ajuda a identificar comportamentos que podem indicar problemas.

Por exemplo:

- Consumo de memória muito elevado;
- Utilização excessiva da CPU;
- Grande volume de operações de leitura e escrita;
- Aumento inesperado de tráfego de rede.

Essas informações não identificam automaticamente a causa de um problema, mas ajudam a direcionar a investigação.

---

## 4. Consultando processos com docker top

Enquanto `docker stats` apresenta o consumo de recursos, `docker top` permite visualizar os processos em execução dentro de um container.

Executamos:

```powershell
docker top mysql-aula10
```

Durante a prática, identificamos o processo:

```text
UID   PID   PPID   C   STIME   TTY   TIME       CMD
999   566   540    1   12:31   ?     00:00:40   mysqld
```

O processo `mysqld` corresponde ao servidor MySQL.

### 4.1. Entendendo as informações

| Campo | Significado |
|---|---|
| UID | Identificador do usuário responsável pela execução do processo. |
| PID | Identificador do processo. |
| PPID | Identificador do processo pai. |
| C | Informação relacionada à utilização de CPU. |
| STIME | Horário ou momento de início do processo. |
| TTY | Terminal associado ao processo. |
| TIME | Tempo de CPU acumulado. |
| CMD | Comando ou processo executado. |

O `docker top` é útil para verificar quais processos estão ativos dentro do container.

Isso pode ajudar a identificar se o processo principal esperado está em execução e quais outros processos estão presentes.

### 4.2. Diferença entre docker stats e docker top

| Comando | O que apresenta |
|---|---|
| `docker stats` | Consumo de recursos dos containers. |
| `docker top` | Processos em execução dentro de um container. |

Os comandos se complementam: um mostra como os recursos estão sendo utilizados, enquanto o outro ajuda a identificar quais processos estão executando.

---

## 5. Identificando problemas em containers

Uma etapa importante do trabalho com Docker é identificar por que um container parou de funcionar.

Para visualizar todos os containers, inclusive os que já foram encerrados, utilizamos:

```powershell
docker ps -a
```

Durante a prática, identificamos três containers:

| Container | Estado | Interpretação |
|---|---|---|
| `app-aula10` | `Exited (0)` | Aplicação Python finalizada normalmente. |
| `mysql-aula10` | `Up (healthy)` | MySQL em execução e saudável. |
| `mysql-estudos` | `Exited (0)` | Container antigo da Aula 09, encerrado normalmente. |

### 5.1. Entendendo os estados dos containers

O comando `docker ps -a` permite visualizar containers em diferentes situações.

Alguns estados comuns são:

| Estado | Significado |
|---|---|
| `Created` | Container criado, mas ainda não iniciado. |
| `Running` | Container em execução. |
| `Exited` | Processo principal terminou e o container está encerrado. |
| `Restarting` | Container está passando por uma tentativa de reinicialização. |
| `Paused` | Processos do container estão temporariamente pausados. |

Esses estados ajudam a identificar a situação atual do container, mas precisam ser interpretados junto com outras informações.

### 5.2. Entendendo os códigos de saída

O código de saída indica como o processo principal do container terminou.

| Código | Significado |
|---|---|
| `0` | Execução concluída com sucesso. |
| `1` | Código de erro genérico utilizado pelo processo. |

Existem outros códigos de saída possíveis, dependendo da aplicação e do motivo do encerramento.

**Importante:** o estado `Exited` não significa necessariamente que ocorreu um problema.

Na Aula 10, nossa aplicação Python consultava o banco de dados, apresentava os registros encontrados e encerrava sua execução.

Por isso, o resultado `Exited (0)` era esperado.

### 5.3. Consultando os logs da aplicação

Para investigar o `app-aula10`, executamos:

```powershell
docker logs app-aula10
```

**Resultado:**

```text
Conexão com o MySQL estabelecida!

Beneficiários cadastrados:
(2, 'Maria Souza', 'Tres Lagoas')
```

As mensagens confirmaram que a aplicação conseguiu:

1. Estabelecer conexão com o MySQL;
2. Executar a consulta;
3. Recuperar o registro cadastrado;
4. Apresentar o resultado no terminal.

Portanto, o encerramento do container não representava uma falha.

Esse exemplo demonstra por que não devemos interpretar um container encerrado como um erro sem investigar os logs e o código de saída.

---

## 6. Simulando um erro proposital

Para entender como o Docker registra falhas, realizamos uma simulação controlada utilizando a imagem `aula-10-app`.

Executamos:

```powershell
docker run --name app-teste-erro aula-10-app python -c "import sys; print('Erro simulado'); sys.exit(1)"
```

O comando executou um pequeno código Python que:

1. Importou o módulo `sys`;
2. Exibiu a mensagem `Erro simulado`;
3. Encerrou o processo utilizando `sys.exit(1)`.

**Resultado exibido:**

```text
Erro simulado
```

### 6.1. Identificando o container com erro

Em seguida, consultamos os containers:

```powershell
docker ps -a
```

Identificamos o container `app-teste-erro` com o estado:

```text
Exited (1)
```

Isso indicava que o processo havia terminado com código de saída 1.

### 6.2. Consultando os logs

Para investigar o que aconteceu, executamos:

```powershell
docker logs app-teste-erro
```

**Resultado:**

```text
Erro simulado
```

A mensagem confirmou o que havia sido executado pelo programa.

Os logs mostraram a saída produzida pela aplicação, enquanto o código de saída permitiu identificar que o processo terminou indicando erro.

### 6.3. Consultando o código de saída

Também utilizamos o `docker inspect` para consultar diretamente o código de saída:

```powershell
docker inspect --format='{{.State.ExitCode}}' app-teste-erro
```

**Resultado:**

```text
1
```

Assim, confirmamos que o processo havia sido encerrado com código de erro.

### 6.4. Removendo o container de teste

Após concluir a simulação, removemos o container:

```powershell
docker rm app-teste-erro
```

A remoção do container não apagou a imagem `aula-10-app`.

Isso acontece porque containers e imagens são recursos diferentes:

- `docker rm`: remove um container.
- `docker rmi`: remove uma imagem, desde que não esteja sendo utilizada por containers existentes.

---

## 7. Diagnóstico utilizando docker inspect

Para finalizar a prática, reunimos diferentes informações em um único comando.

Executamos:

```powershell
docker inspect --format='Status={{.State.Status}} | ExitCode={{.State.ExitCode}} | Error={{.State.Error}}' app-aula10
```

**Resultado:**

```text
Status=exited | ExitCode=0 | Error=
```

### 7.1. Interpretando o resultado

**Status=exited**

Indica que o container não está mais em execução.

**ExitCode=0**

Indica que o processo principal terminou normalmente.

**Error=**

Indica que não havia uma mensagem de erro registrada nesse campo do estado do container.

Concluímos que o `app-aula10` havia finalizado corretamente, pois sua função era executar uma consulta no MySQL e encerrar o processo.

### 7.2. Combinando informações para diagnosticar problemas

O diagnóstico de containers fica mais eficiente quando utilizamos diferentes comandos em conjunto.

Por exemplo:

| Etapa | Comando | O que investigamos |
|---|---|---|
| 1 | `docker ps -a` | Identificar o estado do container. |
| 2 | `docker logs` | Consultar as mensagens produzidas. |
| 3 | `docker inspect` | Verificar configurações e informações detalhadas. |
| 4 | `docker stats` | Observar o consumo de recursos, quando o container está em execução. |
| 5 | `docker top` | Verificar os processos em execução. |

Nenhum desses comandos precisa ser utilizado isoladamente. A combinação das informações permite compreender melhor o comportamento do container.

---

## 8. Principais comandos da aula

| Comando | Função |
|---|---|
| `docker logs` | Exibe os logs de um container. |
| `docker logs --tail 5` | Exibe as últimas cinco linhas. |
| `docker logs -f` | Acompanha os logs em tempo real. |
| `docker inspect` | Exibe informações detalhadas do container. |
| `docker inspect --format` | Consulta informações específicas. |
| `docker stats` | Monitora o consumo de recursos. |
| `docker top` | Exibe os processos em execução. |
| `docker ps -a` | Lista todos os containers, inclusive os encerrados. |
| `docker rm` | Remove um container. |

---

## 9. Boas práticas de diagnóstico

Ao investigar problemas em containers, algumas práticas ajudam a tornar o processo mais organizado:

- **Consultar os logs primeiro:** eles podem revelar mensagens de erro e informações sobre a inicialização.
- **Verificar o estado do container:** utilizar `docker ps -a` para identificar se está em execução, encerrado ou reiniciando.
- **Conferir o código de saída:** verificar se o processo terminou normalmente ou indicou erro.
- **Inspecionar as configurações:** utilizar `docker inspect` para analisar rede, portas, volumes e estado.
- **Monitorar os recursos:** utilizar `docker stats` para identificar consumo elevado de CPU e memória.
- **Verificar os processos:** utilizar `docker top` para observar os processos ativos.
- **Investigar antes de remover:** evitar apagar containers ou volumes antes de entender o problema e preservar informações importantes.

Também é importante lembrar que logs e informações de inspeção podem conter dados sensíveis, como variáveis de ambiente e configurações de conexão. Antes de compartilhar essas saídas, devemos verificar seu conteúdo.

---

## 10. Resumo da aula

- Os logs permitem acompanhar o funcionamento e investigar problemas em containers.
- `docker logs` exibe as mensagens produzidas pelo container.
- `--tail` limita a quantidade de linhas exibidas.
- `-f` acompanha os logs em tempo real.
- `docker inspect` apresenta informações detalhadas sobre configurações e estados.
- `--format` permite consultar campos específicos sem exibir todo o JSON.
- `running` indica que o container está em execução.
- `healthy` indica que o container passou no teste de saúde configurado.
- `docker stats` monitora o consumo de CPU, memória, rede e armazenamento.
- `docker top` apresenta os processos em execução.
- `docker ps -a` permite identificar containers encerrados.
- O código `0` indica encerramento bem-sucedido, enquanto o código `1` indica uma execução com erro.
- A simulação com `sys.exit(1)` permitiu observar como o Docker registra uma falha.
- A combinação de logs, inspeção, monitoramento e códigos de saída ajuda a diagnosticar problemas.

## 11. Conclusão

Nesta aula, aprendemos a utilizar diferentes ferramentas do Docker para monitorar containers e investigar seu funcionamento.

Começamos consultando logs para acompanhar as mensagens produzidas pelo MySQL e, em seguida, utilizamos `docker inspect` para analisar informações detalhadas, como estado, saúde, rede, volume e endereço IP.

Também conhecemos ferramentas de monitoramento de recursos e processos, utilizando `docker stats` e `docker top`.

Por fim, investigamos containers encerrados, analisamos códigos de saída e simulamos uma falha proposital para entender como identificar problemas.

Esses conhecimentos são importantes porque, ao trabalhar com aplicações e serviços em containers, não basta apenas saber criá-los e executá-los. Também precisamos conseguir acompanhar seu comportamento, interpretar mensagens e identificar possíveis falhas.

Com isso, desenvolvemos uma base importante para administrar e solucionar problemas em ambientes Docker.