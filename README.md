# DevOps QuickPizza

Projeto final da disciplina DevOps Tools (UVV), prof. Renato Sousa Botacim.

## Equipe
| Integrante | GitHub | Frente |
|---|---|---|
| Lucas Dalla | @lucasdalla1 | B: Métricas e dashboards |
| Ricardo Taliuli | @taliuli10 | A: Aplicação e orquestração |
| Wolfgang Neves | @loboganng | C: Disponibilidade, alertas e testes |

Organização da equipe: [requisitos do projeto](docs/REQUISITOS.md), [frentes de trabalho](docs/FRENTES.md), [tarefas](docs/TAREFAS.md) e [como contribuir](docs/CONTRIBUINDO.md).

## Visão geral

Pequeno ambiente de produção montado com containers Docker para executar e monitorar uma aplicação web. A aplicação é o [QuickPizza](https://github.com/grafana/quickpizza), que gera combinações de pizza e foi criado pela Grafana para demonstrar observabilidade e testes de carga.

O ambiente:
- executa a aplicação em um container construído pela equipe, com limite de 1 CPU e 2 GB;
- coleta métricas de CPU, memória, rede e estado dos containers com cAdvisor e Prometheus;
- apresenta os indicadores em um dashboard próprio no Grafana;
- verifica a disponibilidade da aplicação com o Uptime Kuma e avisa no Discord quando ela cai e quando volta;
- é testado com cenários de falha, recuperação e carga (Apache JMeter).

Todos os serviços sobem com um único `docker compose up -d`.

## Arquitetura

```
┌──────────────┐  /metrics  ┌──────────────┐  PromQL  ┌───────────┐
│  QuickPizza  │◄───────────│  Prometheus  │◄─────────│  Grafana  │
│    :3333     │            │    :9090     │          │   :3000   │
└──────▲───────┘            └──────┬───────┘          └───────────┘
       │ GET /health               │ /metrics
┌──────┴───────┐            ┌──────▼───────┐
│ Uptime Kuma  │            │   cAdvisor   │ CPU, memória e rede
│    :3001     │            │    :8080     │ de cada container
└──────┬───────┘            └──────────────┘
       │ webhook
       ▼
    Discord (alertas de queda e recuperação)

Todos os serviços ficam na rede Docker "monitoring".
```

| Serviço | Imagem | Porta | Função | Dados persistentes |
|---|---|---|---|---|
| `quickpizza` | build de `./app` | 3333 | Aplicação web | não (banco em memória) |
| `cadvisor` | `ghcr.io/google/cadvisor:v0.61.1` | 8080 | Métricas dos containers | não |
| `prometheus` | `prom/prometheus:v3.7.3` | 9090 | Coleta e armazena as métricas | volume `prometheus_data` |
| `grafana` | `grafana/grafana:13.3.2` | 3000 | Dashboards | volume `grafana_data` |
| `uptime-kuma` | `louislam/uptime-kuma:2.5.12` | 3001 | Monitor HTTP e alertas no Discord | volume `uptime_kuma_data` |

Os serviços se comunicam pelo nome dentro da rede `monitoring`. As portas são publicadas apenas em `127.0.0.1`, ou seja, ficam acessíveis só na própria máquina.

## Pré-requisitos

- Docker Engine com Docker Compose v2 (testado com Docker Desktop 29 no Windows com WSL 2 e com Docker Desktop 28 no macOS com Apple Silicon)
- Git
- Cerca de 3 GB de memória livre para os containers
- Apache JMeter, apenas para o cenário de teste de carga

## Como executar

```bash
git clone https://github.com/lucasdalla1/devops-quickpizza.git
cd devops-quickpizza
git switch develop # enquanto a versão final não estiver na main
cp .env.example .env # preencher os valores localmente
docker compose up -d --build
```

O primeiro build da aplicação leva alguns minutos. Para acompanhar:

```bash
docker compose ps
docker compose logs -f quickpizza
```

| Serviço | Endereço |
|---|---|
| Aplicação | http://localhost:3333 |
| Health check | http://localhost:3333/health |
| Grafana | http://localhost:3000 (usuário e senha do `.env`) |
| Prometheus | http://localhost:9090/targets |
| cAdvisor | http://localhost:8080 |
| Uptime Kuma | http://localhost:3001 (conta criada no primeiro acesso) |

Para parar o ambiente sem perder os dados:

```bash
docker compose down
```

Para parar e apagar também os volumes (histórico do Prometheus, configurações do Grafana e **toda a configuração do Uptime Kuma**, que precisará ser refeita):

```bash
docker compose down -v
```

## Componentes
### Aplicação (QuickPizza)

O código do QuickPizza está em [`app/`](app/), importado da versão [v0.15.32](https://github.com/grafana/quickpizza/tree/v0.15.32) com a licença Apache 2.0. A origem e as alterações estão registradas em [`app/UPSTREAM.md`](app/UPSTREAM.md). A aplicação é um único binário em Go que serve a API e o frontend (Svelte) na porta **3333** e usa um banco SQLite em memória, por isso não há container de banco de dados.

**Rota `/health`:** o QuickPizza já tinha `/healthz` e `/ready`. Foi adicionada a rota `/health` em `app/pkg/http/http.go`, reaproveitando a mesma função do `/healthz`, que responde HTTP 200 enquanto a aplicação está no ar. É essa rota que o Uptime Kuma verifica.

**Dockerfile** ([`app/Dockerfile`](app/Dockerfile)), em três estágios (*multi-stage build*):

| Estágio | Imagem base | O que faz |
|---|---|---|
| `frontend` | `node:26-alpine` | Instala as dependências com `npm ci` e gera o build do frontend |
| `backend` | `golang:1.27-alpine` | Baixa os módulos Go e compila o binário estático (`CGO_ENABLED=0`), já com o frontend embutido |
| final | `gcr.io/distroless/static-debian13` | Recebe apenas o binário |

- A imagem final não tem shell, gerenciador de pacotes nem compiladores, o que a deixa pequena e reduz a superfície de ataque.
- Roda com o usuário não-root `65532`, o usuário padrão sem privilégios das imagens distroless.
- Os arquivos de dependências (`package.json`, `go.mod`) são copiados antes do código, para que o cache do Docker reaproveite a instalação quando só o código muda.
- As imagens base são fixadas por *digest* (`@sha256:...`), garantindo que o build use sempre exatamente a mesma imagem.
- `-trimpath` remove do binário os caminhos da máquina onde ele foi compilado.
- O [`.dockerignore`](app/.dockerignore) impede que `.git`, `node_modules`, builds antigos e arquivos `.env` entrem no contexto do build.

**Serviço no Compose:**

| Configuração | Valor | Motivo |
|---|---|---|
| `build` | `./app` | Imagem construída a partir do Dockerfile da equipe |
| `ports` | `127.0.0.1:3333:3333` | Acesso pelo navegador apenas na própria máquina |
| `deploy.resources.limits` | `cpus: "1.0"`, `memory: 2g` | Limite de 1 CPU e 2 GB exigido no enunciado |
| `restart` | `unless-stopped` | Reinicia se a aplicação falhar, mas respeita um `docker compose stop`, necessário para o cenário de indisponibilidade |
| `networks` | `monitoring` | Os demais serviços acessam a aplicação por `quickpizza:3333` |

Para conferir os limites com o ambiente em execução:

```bash
docker stats --no-stream
docker inspect devops-quickpizza-quickpizza-1 --format 'CPU={{.HostConfig.NanoCpus}} RAM={{.HostConfig.Memory}}'
```
### Prometheus e cAdvisor

O **cAdvisor** lê do Docker o consumo de cada container e expõe esses dados em `/metrics`. O **Prometheus** busca as métricas periodicamente (modelo *pull*) e guarda o histórico no volume `prometheus_data`.

Configuração em [`prometheus/prometheus.yml`](prometheus/prometheus.yml), com coleta a cada **5 segundos**, para que picos curtos do teste de carga apareçam nos gráficos:

| Job | Alvo | Métricas |
|---|---|---|
| `cadvisor` | `cadvisor:8080` | CPU, memória, rede e estado dos containers |
| `quickpizza` | `quickpizza:3333/metrics` | Requisições por status HTTP e tempo de resposta da aplicação |
| `prometheus` | `localhost:9090` | Saúde do próprio Prometheus |

Os alvos são acessados pelo nome do serviço, pois todos estão na rede Docker `monitoring`. A situação de cada alvo pode ser vista em http://localhost:9090/targets.

**cAdvisor no Docker Desktop (WSL 2):** a configuração padrão do cAdvisor não identifica os containers nesse ambiente. O serviço foi ajustado no `docker-compose.yml`:
- imagem `ghcr.io/google/cadvisor:v0.61.1`, compatível com o armazenamento de imagens do Docker 29 (as versões novas não são mais publicadas no `gcr.io`);
- `pid: host` e `--containerd=/proc/1/root/run/containerd/containerd.sock`, para acessar o containerd que roda dentro da VM do Docker Desktop;
- `mount --bind /proc /rootfs/proc` antes de iniciar, porque o `/` montado a partir do WSL é o da distribuição Linux, e não o da VM; sem isso as métricas de rede por container não aparecem;
- `--disable_metrics=disk`, pois a coleta de disco é incompatível com o Docker 29 e não faz parte dos requisitos.

**cAdvisor no Docker Desktop do macOS:** no Mac, os painéis de CPU, memória e rede ficavam vazios. O log do cAdvisor mostrava `Registration of the docker container factory failed ... dial unix /var/run/docker.sock: connect: no such file or directory`. O motivo: dentro da VM do Docker Desktop, `/var/run/docker.sock` é um atalho para `/Users/<usuário>/.docker/run/docker.sock`, um caminho do macOS que não existe dentro do container. Com o bind de `/var/run` o cAdvisor recebia só o atalho quebrado e, sem falar com o Docker, não sabia o nome de cada container, então o filtro `name=~"...quickpizza..."` não encontrava nada. Por isso foi adicionada a linha:

```yaml
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

Montar o socket diretamente faz o Docker Desktop entregar o socket verdadeiro ao container, em qualquer sistema. Depois disso, o log passa a mostrar `Registration of the docker container factory successfully` e o Prometheus volta a receber as séries de `devops-quickpizza-quickpizza-1`. No Windows, o esperado é que a linha não mude nada, porque lá o socket já é um arquivo de verdade dentro da VM. Isso ainda precisa ser confirmado rodando `docker compose up` numa máquina Windows.

### Grafana

O Grafana é configurado automaticamente quando sobe (*provisioning*), sem nenhum passo manual:
- [`grafana/provisioning/datasources/prometheus.yml`](grafana/provisioning/datasources/prometheus.yml): cria a fonte de dados Prometheus (`http://prometheus:9090`);
- [`grafana/provisioning/dashboards/dashboards.yml`](grafana/provisioning/dashboards/dashboards.yml): carrega os dashboards da pasta `grafana/dashboards`;
- [`grafana/dashboards/quickpizza.json`](grafana/dashboards/quickpizza.json): dashboard criado pela equipe.

Acesso em http://localhost:3000 com o usuário e a senha definidos no `.env` (`GRAFANA_ADMIN_USER` e `GRAFANA_ADMIN_PASSWORD`). Os dados ficam no volume `grafana_data`.

O dashboard **QuickPizza: infraestrutura e aplicação** tem três seções:

| Painel | Consulta (PromQL) | Leitura |
|---|---|---|
| Uso de CPU | `sum(rate(container_cpu_usage_seconds_total{...}[30s])) * 100` | *Counter* de segundos de CPU convertido em taxa com `rate()`. Como o limite é 1 CPU, 100% = limite atingido |
| Uso de memória | `sum(container_memory_working_set_bytes{...})` | *Gauge*, usado diretamente. A linha tracejada é o limite de 2 GB (`container_spec_memory_limit_bytes`) |
| Tráfego de rede | `sum(rate(container_network_receive_bytes_total{...}[30s]))` e `..._transmit_...` | *Counters* de bytes convertidos em bytes por segundo (entrada e saída) |
| Estado do container | `up{job="quickpizza"}` | 1 (UP) quando a aplicação responde à coleta, 0 (DOWN) quando está fora do ar |
| Requisições por status | `sum by (status) (rate(quickpizza_server_http_requests_total[30s]))` | Requisições por segundo separadas por código HTTP |
| Tempo de resposta | `histogram_quantile(0.95, ...)` e soma / contagem | Percentil 95 e média do tempo de resposta |
| Taxa de erros 5xx | requisições 5xx / total × 100 | Percentual de respostas com erro do servidor |

O filtro `{name=~"(.*-)?quickpizza(-[0-9]+)?"}` seleciona o container da aplicação tanto com o nome criado pelo Compose (`devops-quickpizza-quickpizza-1`) quanto com o nome simples (`quickpizza`), sem incluir os demais serviços.

### Uptime Kuma e Discord

O **Uptime Kuma** faz uma requisição HTTP para a aplicação de tempos em tempos e registra se ela respondeu. Quando o estado muda (no ar → fora do ar, ou o contrário), ele manda uma mensagem para o **Discord** por um *webhook*: uma URL secreta que permite publicar mensagens em um canal.

O Kuma não lê variáveis de ambiente para monitores e notificações. Tudo é configurado pela interface e fica salvo no banco SQLite dentro do volume `uptime_kuma_data`. Por isso o webhook não aparece no `.env` nem em nenhum arquivo do repositório. Num ambiente novo, a configuração abaixo precisa ser feita uma vez (cerca de 2 minutos). Depois ela sobrevive a `docker compose down`, `restart` e `up`; só se perde com `docker compose down -v`.

**Configuração em um ambiente novo**

1. Abrir http://localhost:3001, escolher **SQLite** como banco e criar o usuário administrador.
2. **Settings → Notifications → Setup Notification**: tipo **Discord**, colar o webhook em *Discord Webhook URL*, marcar **Default enabled**, clicar em **Test** (deve chegar uma mensagem no canal) e salvar.
3. Opcional: repetir o passo 2 com o webhook de um canal da própria equipe, para ver os alertas chegando (veja "Recebimento no Discord" nos cenários).
4. **Add New Monitor** com os valores da tabela abaixo. A notificação do Discord já vem marcada. Ao salvar, o Kuma pede confirmação porque o intervalo de retry é menor que 20 s; com um único monitor isso não pesa no desempenho.

> Não tirar print da tela de notificação: ela mostra o webhook.

| Campo | Valor | Por quê |
|---|---|---|
| Tipo | HTTP(s) | Verifica a resposta HTTP da aplicação |
| URL | `http://quickpizza:3333/health` | O Kuma está na rede `monitoring` e acessa a aplicação pelo nome do serviço, não por `localhost` |
| Heartbeat Interval | 20 s | Uma verificação a cada 20 s detecta a queda rápido o bastante para a demonstração |
| Retries | 1 | Uma falha isolada deixa o monitor em *Pending*; só a segunda falha seguida marca *Down*, o que evita alarme falso |
| Heartbeat Retry Interval | 10 s | Depois de uma falha, a nova tentativa acontece mais cedo que o intervalo normal |
| Request Timeout | 10 s | Se o `/health` demorar mais de 10 s, conta como falha |
| Accepted Status Codes | 200-299 | O `/health` responde 200 quando a aplicação está no ar |

**Quanto tempo até o alerta:** no pior caso, a aplicação cai logo depois de uma verificação. A próxima acontece em até 20 s e falha (o monitor fica *Pending*). A nova tentativa vem 10 s depois, falha de novo, o monitor vai para *Down* e a mensagem é enviada ao Discord. Somando o timeout de até 10 s de cada tentativa, o alerta sai entre **30 e 40 s** depois da queda. Nos testes reais foram 26 s e 30 s (veja o Cenário 1 e "Recebimento no Discord"). Repare que a primeira falha foi por *timeout*, não imediata: logo após o `stop`, o Kuma ainda tinha o endereço IP do container em cache e a conexão ficou esperando até os 10 s. A recuperação aparece na primeira verificação bem-sucedida, em até 20 s.

![Monitor do QuickPizza no Uptime Kuma](docs/evidencias/frente-c/kuma-monitor.jpg)

![Configuração do monitor](docs/evidencias/frente-c/kuma-monitor-config.jpg)

## Cenários de teste

### 1. Indisponibilidade

```bash
docker compose stop quickpizza
```

O que observar: no Kuma, o monitor passa por *Pending* (laranja) e depois *Down* (vermelho), e o Discord recebe a mensagem de queda. O container continua parado, porque `restart: unless-stopped` respeita uma parada manual.

Execução em 30/11/2026 (horário de Brasília), tirada do histórico de *heartbeats* do Kuma:

| Horário | Evento |
|---|---|
| 21:39:01 | `docker compose stop quickpizza` |
| 21:39:17 | 1ª verificação falha: `timeout of 10000ms exceeded`. Monitor em *Pending* |
| 21:39:27 | Nova tentativa falha: `connect EHOSTUNREACH`. Monitor em **Down** e alerta enviado ao Discord |
| 21:40:02 | `docker compose ps -a` ainda mostra `Exited`: o container não foi religado sozinho |

Tempo até o alerta: **26 s**, dentro do previsto.

![Monitor em Down](docs/evidencias/frente-c/cenario1-kuma-down.jpg)

### 2. Recuperação

```bash
docker compose start quickpizza
```

O que observar: na primeira verificação bem-sucedida, o monitor volta para *Up* e o Discord recebe a mensagem de recuperação.

| Horário | Evento |
|---|---|
| 21:43:43 | `docker compose start quickpizza` |
| 21:43:47 | Verificação responde `200 - OK`. Monitor em **Up** e aviso de recuperação enviado ao Discord |

Tempo até a recuperação: **4 s**. A verificação seguinte caiu logo depois do start; no pior caso seriam 20 s.

![Monitor de volta em Up](docs/evidencias/frente-c/cenario2-kuma-up.jpg)

Histórico de eventos do monitor, com as mudanças de estado Up → Down → Up:

![Histórico do Kuma](docs/evidencias/frente-c/kuma-historico.jpg)

#### Recebimento no Discord

O webhook oficial é o do professor e aponta para um servidor ao qual a equipe não tem acesso. Para comprovar que as mensagens chegam, a equipe criou um canal próprio (`#alertas-quickpizza`) e cadastrou o webhook dele no Kuma como uma **segunda notificação** do mesmo monitor. A do professor continua ligada, então as duas recebem o mesmo alerta.

Os cenários 1 e 2 foram repetidos com as duas notificações ligadas:

| Horário | Evento |
|---|---|
| 23:10:41 | `docker compose stop quickpizza` |
| 23:10:51 | 1ª verificação falha por *timeout*. Monitor em *Pending* |
| 23:11:01 | Nova tentativa falha por *timeout*. Monitor em **Down**; a mensagem de queda chega aos dois canais por volta de 23:11:11, cerca de **30 s** depois do stop |
| 23:11:23 | `docker compose start quickpizza` |
| 23:11:41 | Verificação responde `200 - OK`. Monitor em **Up** e mensagem de recuperação, **18 s** depois do start |

O Kuma não registrou erro de envio nos logs nessa execução nem na anterior. Ele só registra quando a chamada ao Discord falha.

Mensagens recebidas no canal da equipe. Em cima está o teste da notificação (23:08), depois a queda e a recuperação. A "Downtime Duration" de 40 s é contada entre o horário da verificação que marcou *Down* (23:11:01) e o da que marcou *Up* (23:11:41):

![Alertas de queda e recuperação no Discord](docs/evidencias/frente-c/cenarios-discord.jpg)

### 3. Teste de carga (JMeter)

O plano está em [`jmeter/quickpizza-carga.jmx`](jmeter/quickpizza-carga.jmx). Ele simula **150 usuários virtuais**, e cada um faz **10 pedidos de pizza** (`POST /api/pizza`), num total de **1.500 requisições**.

| Elemento do plano | Configuração | Por quê |
|---|---|---|
| Thread Group | 150 threads, 10 repetições, ramp-up de 1 s | Valores do enunciado. Com ramp-up de 1 s os 150 usuários ficam ativos ao mesmo tempo (veja a comparação abaixo) |
| CSV Data Set | `jmeter/usuarios.csv`, com os 100 tokens dos usuários de teste que a aplicação já cria (`testdata_load_test_users.yaml`) | Cada requisição é feita por um usuário autenticado, como num uso real |
| HTTP Header Manager | `Content-Type: application/json` e `Authorization: token ${token}` | A API de pizza exige o token do usuário |
| HTTP Request | `POST http://localhost:3333/api/pizza`, corpo `{}` | É a rota que faz o trabalho de verdade: monta uma pizza aleatória consultando ingredientes, massas e recomendações |
| Response Assertion | código de resposta `200` | Qualquer outra resposta conta como erro no relatório |

Plano aberto na interface do JMeter. Os campos mostram `${__P(threads,150)}`, `${__P(rampup,1)}` e `${__P(loops,10)}`: cada um usa o valor passado na linha de comando ou, se nada for passado, o padrão depois da vírgula (150 usuários, 1 s, 10 repetições).

![Plano de teste no JMeter](docs/evidencias/frente-c/cenario3-jmeter-plano.jpg)

Endereço, quantidade de usuários, repetições e ramp-up podem ser trocados na linha de comando com `-Jhost`, `-Jport`, `-Jthreads`, `-Jloops` e `-Jrampup`.

Rode os comandos do JMeter **na raiz do repositório** (a pasta `devops-quickpizza`). Os caminhos são relativos, e de outra pasta o JMeter não encontra o plano.

```bash
jmeter -n -t jmeter/quickpizza-carga.jmx -l jmeter/results/carga.jtl -e -o jmeter/report
```

`-n` roda sem interface gráfica, que é o modo recomendado para carga. `-l` grava cada requisição num arquivo de resultados e `-e -o` gera o relatório HTML em `jmeter/report/`. As duas pastas estão no `.gitignore`. Antes de repetir o teste, apague `jmeter/report/`, porque o JMeter não sobrescreve um relatório existente. Para abrir o plano na interface gráfica, use `jmeter -t jmeter/quickpizza-carga.jmx`.

O que observar: no Grafana, os painéis de CPU, tráfego de rede, requisições por segundo e tempo de resposta sobem durante o teste. No relatório do JMeter, a coluna de erros e os percentis de tempo de resposta.

#### Resultado

Execução em 30/11/2026, às 23:20, no Mac M4 (Docker Desktop com 10 CPUs), com a aplicação limitada a 1 CPU e 2 GB:

| Métrica (JMeter) | Valor |
|---|---|
| Requisições | 1.500 |
| Erros | **0 (0,00%)** |
| Duração | cerca de 6 s |
| Vazão | 262 requisições/s |
| Tempo de resposta médio | 430 ms |
| Mediana | 420 ms |
| p90 / p95 / p99 | 696 ms / 781 ms / 918 ms |
| Máximo | 1.210 ms |

![Relatório do JMeter](docs/evidencias/frente-c/cenario3-jmeter-relatorio.jpg)

**Por que o ramp-up de 1 s.** A primeira execução usou ramp-up de 10 s, ou seja, um usuário novo a cada 67 ms. Como cada usuário terminava os 10 pedidos em menos de 1 s, nunca houve mais de **12 usuários ativos ao mesmo tempo**. Os 1.500 pedidos passaram, mas com pouca pressão: média de 55 ms e p95 de 99 ms. Com ramp-up de 1 s, os **150 usuários ficam ativos juntos**, que é o que o cenário pede. Os dois picos aparecem nos gráficos abaixo: o primeiro, às 23:19, é o de 10 s, e o segundo, às 23:20, é o de 1 s.

| | Ramp-up 10 s | Ramp-up 1 s |
|---|---|---|
| Usuários ativos ao mesmo tempo (pico) | 12 | 150 |
| Tempo médio | 55 ms | 430 ms |
| p95 | 99 ms | 781 ms |
| Máximo | 122 ms | 1.210 ms |
| Vazão | 142 req/s | 262 req/s |
| Erros | 0 | 0 |

#### Gráficos do Grafana durante a carga

![Infraestrutura durante a carga](docs/evidencias/frente-c/cenario3-grafana-infra.jpg)

![Métricas da aplicação durante a carga](docs/evidencias/frente-c/cenario3-grafana-app.jpg)

#### Análise

- **Tempo de resposta:** com 150 usuários simultâneos o tempo médio ficou cerca de **8 vezes maior** (de 55 ms para 430 ms), e o p95 passou de 99 ms para 781 ms. A aplicação continuou respondendo, mas cada pedido esperou na fila.
- **CPU, o gargalo:** o container tem limite de 1 CPU. O contador de CPU da aplicação (`container_cpu_usage_seconds_total`) subiu de 4,9 s para 10,4 s durante a carga, ou seja, cerca de **5,6 s de CPU consumidos em uns 6 s de teste**, praticamente 1 CPU inteira o tempo todo. No mesmo intervalo, o Docker limitou a aplicação em cerca de 3 de cada 4 períodos de 100 ms (`container_cpu_cfs_throttled_periods_total` dividido por `container_cpu_cfs_periods_total`). Isso quer dizer que ela queria mais CPU do que o limite permitia. Por isso os pedidos esperaram na fila e o tempo de resposta subiu.
- **Por que o painel de CPU marca só uns 23%:** o painel calcula `rate(...[30s])`, a média dos últimos 30 s. Os 5,6 s de CPU divididos por 30 s dão cerca de 19% a 23%, dependendo de onde a janela cai. O teste durou menos que a janela, então o pico fica achatado no gráfico. Num teste mais longo (veja o comando com 100 repetições abaixo), o painel chega perto de 100%.
- **Memória:** subiu de 22 MiB para um pico de 77 MiB e se estabilizou em 58 MiB. Fica abaixo de 4% do limite de 2 GB, então memória não foi problema.
- **Requisições dentro da aplicação:** o painel "Requisições por segundo" mostra uns 550 req/s, mais que os 262 req/s do JMeter. Isso acontece porque cada pedido de pizza gera cerca de 10 chamadas HTTP internas: autenticação do token, 4 tipos de ingrediente, massas, nomes, adjetivos, ferramentas e recomendações (esta responde `201`, a segunda cor do gráfico). Os 1.500 pedidos viraram cerca de 15.000 requisições dentro da aplicação. O p95 medido pela própria aplicação chegou a uns 450 ms.
- **Erros HTTP:** nenhum. As 1.500 respostas vieram com `200`, e o painel de erros 5xx ficou em 0%.
- **Indisponibilidade:** nenhuma. A prova principal é o próprio JMeter: as 1.500 requisições receberam resposta, nenhuma por timeout ou conexão recusada. O painel de estado do container ficou verde o tempo todo. O Uptime Kuma continuou *Up*, mas não serve de prova aqui: ele verifica a cada 20 s, e as verificações caíram às 23:20:01 e às 23:20:21, antes e depois dos 6 s de carga.
- **Limitação do teste:** o JMeter rodou na mesma máquina que o Docker e disputou CPU com ele. Num ambiente real, o gerador de carga ficaria em outra máquina. Como o Mac tem 10 CPUs e a aplicação está limitada a 1, o efeito é pequeno, mas existe.

**Conclusão:** com 150 usuários simultâneos, o QuickPizza ficou no ar e não retornou erros, mas o tempo de resposta cresceu cerca de 8 vezes porque a aplicação bateu no limite de 1 CPU. Para atender essa carga com tempos menores, o primeiro ajuste seria aumentar o limite de CPU do container ou subir mais de uma réplica da aplicação.

Para a apresentação, um teste mais longo deixa os gráficos do Grafana mais visíveis ao vivo, por exemplo com 100 repetições: `jmeter -n -t jmeter/quickpizza-carga.jmx -Jloops=100 -l jmeter/results/demo.jtl`.

## Evidências

### Aplicação em container

Os cinco serviços em execução com `docker compose ps`, depois de `docker compose up -d`:

```
SERVICE       IMAGE                             STATUS                    PORTS
cadvisor      ghcr.io/google/cadvisor:v0.61.1   Up 23 seconds (healthy)   127.0.0.1:8080->8080/tcp
grafana       grafana/grafana:13.3.2            Up 21 seconds             127.0.0.1:3000->3000/tcp
prometheus    prom/prometheus:v3.7.3            Up 22 seconds             127.0.0.1:9090->9090/tcp
quickpizza    devops-quickpizza-quickpizza      Up 23 seconds             127.0.0.1:3333->3333/tcp
uptime-kuma   louislam/uptime-kuma:2.5.12       Up 23 seconds (healthy)   127.0.0.1:3001->3001/tcp
```

QuickPizza aberto no navegador em http://localhost:3333, depois de clicar em **Pizza, Please!**. A recomendação é gerada pela API da aplicação:

![QuickPizza no navegador](docs/evidencias/frente-a/quickpizza-navegador.jpg)

Resposta da rota `/health`:

```
HTTP/1.1 200 OK
Vary: Origin
Date: Sun, 29 Nov 2026 19:52:57 GMT
Content-Length: 0
```

Limites, política de reinicialização e usuário do container da aplicação:

```
$ docker stats --no-stream devops-quickpizza-quickpizza-1
NAME                             CPU %     MEM USAGE / LIMIT   MEM %
devops-quickpizza-quickpizza-1   0.00%     11.08MiB / 2GiB     0.54%

$ docker inspect devops-quickpizza-quickpizza-1 --format 'CPU={{.HostConfig.NanoCpus}} RAM={{.HostConfig.Memory}} restart={{.HostConfig.RestartPolicy.Name}} user={{.Config.User}}'
CPU=1000000000 RAM=2147483648 restart=unless-stopped user=65532:65532
```

`NanoCpus=1000000000` corresponde a 1 CPU e `Memory=2147483648` a 2 GB. A imagem final da aplicação tem **69,3 MB**, graças ao *multi-stage build* com base distroless.

### Métricas e dashboards

Alvos do Prometheus coletando cAdvisor, aplicação e o próprio Prometheus:

![Alvos do Prometheus](docs/evidencias/frente-b/prometheus-targets.png)

Consulta de CPU do container da aplicação no Prometheus, com dois períodos de carga:

![Consulta de CPU no Prometheus](docs/evidencias/frente-b/prometheus-consulta-cpu.png)

Fonte de dados Prometheus criada por provisionamento no Grafana:

![Fonte de dados no Grafana](docs/evidencias/frente-b/grafana-datasource.png)

Dashboard da equipe durante uma carga de teste (cerca de 2,3 mil requisições por segundo e 66% do limite de CPU):

![Dashboard no Grafana](docs/evidencias/frente-b/grafana-dashboard.png)
## Segurança

- **Segredos fora do Git:** as senhas ficam apenas no arquivo `.env` local, que está no `.gitignore`. O repositório traz somente o `.env.example`, com os nomes das variáveis e sem valores. O webhook do Discord é colado na interface do Uptime Kuma e fica salvo só no volume `uptime_kuma_data`; ele não aparece em nenhum arquivo, documentação ou print.
- **Imagem da aplicação:** construída em múltiplos estágios; a imagem final contém só o binário, sem compiladores nem gerenciadores de pacote, e roda com usuário não-root (`USER 65532`). O `.dockerignore` impede que `.env` e arquivos desnecessários entrem no build.
- **Portas locais:** todos os serviços publicam as portas apenas em `127.0.0.1`.
- **Grafana:** usuário administrador definido pelo `.env` e cadastro público de usuários desativado.
- **Versões fixas:** as imagens usam tags de versão específicas, sem `latest`.
- **Branches protegidas:** `main` e `develop` só recebem alterações por Pull Request com aprovação de outro integrante.
- **cAdvisor:** é o único serviço com `privileged`, necessário para ler as estatísticas do kernel; os diretórios do host são montados somente para leitura. O socket do Docker também é montado como `:ro`, mas isso só impede apagar ou trocar o arquivo; quem acessa o socket consegue usar a API do Docker. Por isso o cAdvisor usa imagem oficial com versão fixa e fica com a porta publicada só em `127.0.0.1`.
