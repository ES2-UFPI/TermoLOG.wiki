# Detalhamento dos Módulos

Esta página detalha os módulos de cada camada apresentada na [Visão Geral](Arquitetura-Visão-Geral): o que cada um faz, os componentes previstos, as histórias de usuário que atende e, quando faz sentido, o padrão de projeto GoF aplicado. Os nomes de classes e arquivos são uma previsão e podem mudar durante a implementação.

## Sumário

1. [Firmware](#1-firmware)
2. [Backend (FastAPI)](#2-backend-fastapi)
3. [Dashboard web (React + TypeScript)](#3-dashboard-web-react--typescript)
4. [Banco de dados](#4-banco-de-dados)
5. [Padrões de projeto (GoF)](#5-padrões-de-projeto-gof)

## Mapa dos módulos

```mermaid
flowchart TB
    subgraph FW["Firmware (ESP32)"]
        NB["Nó de borda"]
        NC["Nó central"]
    end

    subgraph BE["Backend (FastAPI)"]
        ING["Ingestão"]
        SAL["Salas e Sensores"]
        ALE["Alertas"]
        NOT["Notificações"]
        REL["Relatórios"]
        ATU["Atuação"]
        USU["Usuários e Acesso"]
    end

    subgraph FE["Dashboard web"]
        PAG["Páginas"]
        SRV["services/api.ts"]
    end

    NB -- BLE --> NC
    NC -- "leituras e eventos" --> ING
    NC -- "busca comandos" --> ATU
    ING -- "valida sensor" --> SAL
    ING -. "leitura registrada" .-> ALE
    ING -. "leitura registrada" .-> SAL
    ALE --> NOT
    REL --> SAL
    REL --> ALE
    SAL -- "faixa e frequência" --> ATU
    PAG --> SRV
    SRV -- HTTPS --> USU
```

As setas tracejadas são eventos (padrão [Observer](#53-observer)): a ingestão não chama os outros módulos, só avisa que uma leitura foi registrada. O módulo de Usuários e Acesso protege todas as rotas da API; no diagrama ele aparece apenas como porta de entrada do dashboard para não poluir o desenho.

---

## 1. Firmware

Dois programas diferentes rodam em ESP32: o do nó de borda e o do nó central. Os dois são escritos em C++ com o core Arduino, como no [Tutorial ESP32 & DHT22](Tutorial-ESP32-&-DHT22).

### 1.1 Nó de borda

Responsável por medir o ambiente e, quando necessário, agir sobre ele. O ciclo de funcionamento é:

1. acorda do deep sleep;
2. lê o DHT22 com até três tentativas (o sensor às vezes devolve `NaN` na primeira leitura);
3. compara a leitura com a faixa da sala, que fica gravada na flash do próprio nó;
4. liga ou desliga o alarme local;
5. conecta ao nó central via BLE e envia a leitura junto com a tensão da bateria;
6. recebe os comandos pendentes, se houver (novo intervalo de leitura, nova faixa);
7. volta a dormir pelo intervalo configurado.

Quando o alarme está ligado, o nó não entra em deep sleep, porque o buzzer e o LED precisam continuar acionados. Ele fica acordado repetindo o ciclo até a leitura voltar para a faixa ou até alguém desligar o alarme pelo botão do próprio nó.

**Componentes previstos**

| Componente | Responsabilidade |
|---|---|
| `Sensor` | interface comum para qualquer sensor de temperatura e umidade |
| `DHT22Sensor` | adaptador da biblioteca DHT para a interface `Sensor` |
| `SensorPorta` | leitura do sensor magnético de porta |
| `AlarmeLocal` | controla LED e buzzer e trata o botão de desligar |
| `ConfigNo` | faixa da sala e intervalo de leitura, gravados com `Preferences` |
| `ClienteBLE` | conexão com o nó central, envio da leitura e recebimento de comandos |

**Histórias relacionadas:** [US01](https://github.com/ES2-UFPI/TermoLOG/issues/1), [US03](https://github.com/ES2-UFPI/TermoLOG/issues/3), [US08](https://github.com/ES2-UFPI/TermoLOG/issues/8), [US21](https://github.com/ES2-UFPI/TermoLOG/issues/21), [US22](https://github.com/ES2-UFPI/TermoLOG/issues/22).

**Padrão aplicado:** [Adapter](#51-adapter). O restante do firmware depende só da interface `Sensor`, e não da biblioteca de um sensor específico.

### 1.2 Nó central

Fica ligado na energia o tempo todo, com bateria de reserva, e faz a ponte entre os nós de borda e o servidor.

**Componentes previstos**

| Componente | Responsabilidade |
|---|---|
| `Gateway` | fachada usada pelo `loop()`: inicializa tudo e sincroniza com a API |
| `ServidorBLE` | serviço GATT que recebe as leituras e entrega comandos aos nós de borda |
| `FilaDeEnvio` | guarda as leituras até a API confirmar o recebimento |
| `ClienteAPI` | requisições HTTPS: envio do lote e consulta de comandos pendentes |
| `MonitorEnergia` | percebe quando a alimentação externa cai e o nó passa para a bateria |

O nó central marca o horário de cada leitura assim que ela chega via BLE, usando o relógio sincronizado por NTP. Dessa forma o banco guarda o momento em que a leitura foi feita, e não o momento em que chegou ao servidor, o que faz diferença quando o lote fica parado na fila durante uma queda de internet.

Formato do lote enviado para a API:

```json
{
  "gateway": "GW-0001",
  "leituras": [
    {
      "sensor": "TL-0007",
      "temperatura": 22.4,
      "umidade": 58.1,
      "bateria_mv": 3910,
      "medido_em": "2026-10-04T14:05:00-03:00"
    }
  ]
}
```

**Histórias relacionadas:** [US01](https://github.com/ES2-UFPI/TermoLOG/issues/1), [US03](https://github.com/ES2-UFPI/TermoLOG/issues/3), [US05](https://github.com/ES2-UFPI/TermoLOG/issues/5), [US07](https://github.com/ES2-UFPI/TermoLOG/issues/7).

**Padrões aplicados:** [Facade](#52-facade) na classe `Gateway` e [Command](#57-command) na entrega de comandos aos nós de borda.

---

## 2. Backend (FastAPI)

O backend é um monólito modular: cada módulo é uma pasta com suas próprias rotas, regras e modelos.

```
backend/
├── app/
│   ├── main.py            # cria o app e registra o router de cada módulo
│   ├── db.py              # engine e sessão do banco
│   ├── ingestao/
│   ├── salas/
│   ├── alertas/
│   ├── notificacoes/
│   ├── relatorios/
│   ├── atuacao/
│   └── usuarios/
├── migrations/            # Alembic
├── tests/
└── Dockerfile
```

Dentro de cada módulo:

| Arquivo | Conteúdo |
|---|---|
| `router.py` | rotas FastAPI: recebem a requisição, chamam o serviço e devolvem a resposta |
| `service.py` | regras de negócio do módulo |
| `models.py` | tabelas (SQLModel) e schemas de entrada e saída |

Duas regras simples mantêm os módulos independentes: rotas não acessam o banco diretamente, e um módulo não grava nas tabelas de outro. Se precisar, chama o serviço do outro módulo.

### 2.1 Ingestão

Porta de entrada dos dados que vêm dos nós centrais. Recebe o lote de leituras, confere se cada sensor está cadastrado e ativo, grava as leituras e avisa os outros módulos que há leitura nova. Também recebe eventos que não são leituras: abertura de porta, queda de energia e acionamento ou desligamento do alarme local.

Leituras de sensores desconhecidos são descartadas e registradas em log, sem rejeitar o lote inteiro. A resposta informa quantas leituras foram aceitas e quantas foram rejeitadas, e a partir dela o nó central limpa a fila.

**Componentes previstos:** `router.py` (`POST /api/leituras`, `POST /api/eventos`), `IngestaoService`, `PublicadorDeLeituras`, `Leitura`, `Evento`, `LoteLeituras` (schema).

**Histórias relacionadas:** [US01](https://github.com/ES2-UFPI/TermoLOG/issues/1), [US04](https://github.com/ES2-UFPI/TermoLOG/issues/4), [US05](https://github.com/ES2-UFPI/TermoLOG/issues/5), [US07](https://github.com/ES2-UFPI/TermoLOG/issues/7), [US08](https://github.com/ES2-UFPI/TermoLOG/issues/8), [US21](https://github.com/ES2-UFPI/TermoLOG/issues/21).

**Padrão aplicado:** [Observer](#53-observer). O `PublicadorDeLeituras` mantém a lista de interessados, e a ingestão não sabe quem está ouvindo.

### 2.2 Salas e Sensores

Cadastros básicos: unidades, salas, sensores e nós centrais. Aqui ficam a faixa de referência de cada sala, a frequência de leitura, o código único de cada sensor, os sensores redundantes e os dados de calibração.

O módulo também mantém o **status atual** de cada sala (última leitura, horário e se está dentro da faixa), que é o que o painel consulta. Esse status é atualizado por um observador da ingestão, então o painel não precisa calcular nada a partir do histórico.

Para indicar sala sem leitura (critério da US01), uma tarefa periódica iniciada no `lifespan` da API compara o horário da última leitura com a frequência configurada. Se passar de duas vezes o intervalo esperado, a sala aparece como "sem comunicação".

Quando o administrador muda a faixa ou a frequência de uma sala, o serviço gera um comando para o nó de borda daquela sala (ver [Atuação](#26-atuação)).

**Componentes previstos:** `SalaService`, `SensorService`, `CalibracaoService`, `AtualizadorDeStatus` (observador), `VerificadorDeSilencio` (tarefa periódica), `Unidade`, `Sala`, `Sensor`, `Gateway`, `Calibracao`.

**Histórias relacionadas:** [US02](https://github.com/ES2-UFPI/TermoLOG/issues/2), [US03](https://github.com/ES2-UFPI/TermoLOG/issues/3), [US04](https://github.com/ES2-UFPI/TermoLOG/issues/4), [US05](https://github.com/ES2-UFPI/TermoLOG/issues/5), [US06](https://github.com/ES2-UFPI/TermoLOG/issues/6), [US11](https://github.com/ES2-UFPI/TermoLOG/issues/11), [US18](https://github.com/ES2-UFPI/TermoLOG/issues/18), [US19](https://github.com/ES2-UFPI/TermoLOG/issues/19).

**Padrão aplicado:** [Observer](#53-observer), já que o `AtualizadorDeStatus` é um dos observadores da ingestão.

### 2.3 Alertas

Compara cada leitura com a faixa da sala e abre um alerta quando há desvio. Também abre alertas de outros tipos: sala sem comunicação, queda de energia, sensor redundante parado e calibração vencendo.

Para não criar um alerta novo a cada leitura enquanto a sala continua fora da faixa, existe no máximo um alerta aberto por sala e por tipo. As leituras seguintes ficam associadas a esse mesmo alerta.

Ciclo de vida de um alerta:

```mermaid
stateDiagram-v2
    [*] --> Pendente: desvio detectado
    Pendente --> Reconhecido: usuário reconhece (quem e quando)
    Reconhecido --> Encerrado: ação corretiva registrada
    Encerrado --> [*]
```

Um alerta encerrado não aceita mais nenhuma alteração ([US25](https://github.com/ES2-UFPI/TermoLOG/issues/25)).

**Componentes previstos:** `VerificadorDeFaixa` (observador), `AlertaService`, `Alerta`, `EstadoAlerta`, `Pendente`, `Reconhecido`, `Encerrado`.

**Histórias relacionadas:** [US05](https://github.com/ES2-UFPI/TermoLOG/issues/5), [US07](https://github.com/ES2-UFPI/TermoLOG/issues/7), [US11](https://github.com/ES2-UFPI/TermoLOG/issues/11), [US12](https://github.com/ES2-UFPI/TermoLOG/issues/12), [US18](https://github.com/ES2-UFPI/TermoLOG/issues/18), [US25](https://github.com/ES2-UFPI/TermoLOG/issues/25), [US26](https://github.com/ES2-UFPI/TermoLOG/issues/26).

**Padrões aplicados:** [Observer](#53-observer) no `VerificadorDeFaixa` e [State](#54-state) no ciclo de vida do alerta.

### 2.4 Notificações

Envia os alertas pelos canais que cada usuário escolheu no perfil: e-mail, push, WhatsApp ou SMS. Se um canal falhar, a falha é registrada e o envio continua pelos outros.

O módulo também decide **para quem** enviar. Dentro do horário comercial da unidade, o alerta vai para os responsáveis cadastrados; fora dele, vai para o contato de plantão. Todo envio fica registrado no log do alerta.

**Componentes previstos:** `NotificacaoService`, `CanalNotificacao`, `CanalEmail`, `CanalPush`, `CanalWhatsApp`, `CanalSMS`, `EnvioNotificacao` (log).

**Histórias relacionadas:** [US17](https://github.com/ES2-UFPI/TermoLOG/issues/17), [US18](https://github.com/ES2-UFPI/TermoLOG/issues/18), [US20](https://github.com/ES2-UFPI/TermoLOG/issues/20).

**Padrão aplicado:** [Strategy](#55-strategy). Cada canal é uma estratégia com o mesmo método `enviar`. A ideia é começar com e-mail e push; WhatsApp e SMS entram como novas classes quando a equipe tiver conta em um provedor, sem mexer no `NotificacaoService`.

### 2.5 Relatórios e Exportação

Gera o relatório em PDF exigido pela vigilância sanitária, com cabeçalho fixo (estabelecimento, sala, período e responsável técnico) e a tabela de leituras. Também gera o relatório de alertas com as ações corretivas e exporta o histórico de uma sala em PDF, Excel ou CSV.

**Componentes previstos:** `Relatorio` (classe base), `RelatorioDeLeituras`, `RelatorioDeAlertas`, `FormatoExportacao`, `FormatoPDF`, `FormatoExcel`, `FormatoCSV`.

**Histórias relacionadas:** [US10](https://github.com/ES2-UFPI/TermoLOG/issues/10), [US15](https://github.com/ES2-UFPI/TermoLOG/issues/15), [US26](https://github.com/ES2-UFPI/TermoLOG/issues/26).

**Padrões aplicados:** [Template Method](#56-template-method) na estrutura do relatório, combinado com [Strategy](#55-strategy) na escolha do formato do arquivo.

### 2.6 Atuação

Leva ações do servidor até os nós: alterar a frequência de leitura, atualizar a faixa gravada no nó e, futuramente, ligar ou desligar a climatização.

Como o servidor não abre conexão com o nó central, os comandos ficam numa fila no banco com status `pendente`. O nó central busca os pendentes a cada sincronização, repassa via BLE e confirma a execução; a partir daí o comando fica como `executado`. Esse registro é também o histórico das ações feitas sobre os equipamentos.

**Componentes previstos:** `router.py` (`GET /api/gateways/{id}/comandos`, `POST /api/comandos/{id}/confirmacao`), `Comando`, `AlterarFrequencia`, `AtualizarFaixa`, `AcionarClimatizacao`, `ComandoService`, `ComandoRegistro`.

**Histórias relacionadas:** [US03](https://github.com/ES2-UFPI/TermoLOG/issues/3), [US11](https://github.com/ES2-UFPI/TermoLOG/issues/11), [US22](https://github.com/ES2-UFPI/TermoLOG/issues/22).

**Padrão aplicado:** [Command](#57-command).

### 2.7 Usuários e Acesso

Login com usuário e senha, perfis de administrador e visualizador e registro das tentativas de acesso negadas. A autenticação usa token JWT no cabeçalho `Authorization`. As rotas que alteram configurações críticas (faixas, sensores, destinatários de alerta) exigem perfil de administrador, usando uma dependência do FastAPI:

```python
@router.put("/salas/{sala_id}/faixa")
def alterar_faixa(
    sala_id: int,
    faixa: FaixaIn,
    usuario: Usuario = Depends(exigir_perfil("admin")),
):
    ...
```

Os nós centrais não usam esse login. Cada um terá um token próprio, separado dos usuários; a forma exata está em [Pontos em Aberto](Arquitetura-Pontos-em-Aberto).

**Componentes previstos:** `AuthService`, `UsuarioService`, `exigir_perfil`, `Usuario`, `AcessoNegado`.

**Histórias relacionadas:** [US14](https://github.com/ES2-UFPI/TermoLOG/issues/14), [US24](https://github.com/ES2-UFPI/TermoLOG/issues/24), [US25](https://github.com/ES2-UFPI/TermoLOG/issues/25).

### 2.8 Rotas previstas

| Método | Rota | Módulo | Usada por |
|---|---|---|---|
| POST | `/api/leituras` | Ingestão | nó central |
| POST | `/api/eventos` | Ingestão | nó central (porta, energia, alarme) |
| GET | `/api/gateways/{id}/comandos` | Atuação | nó central |
| POST | `/api/comandos/{id}/confirmacao` | Atuação | nó central |
| POST | `/api/auth/login` | Usuários | dashboard |
| GET | `/api/salas` | Salas | painel |
| GET | `/api/salas/{id}/leituras?inicio=&fim=` | Salas | gráfico do histórico |
| PUT | `/api/salas/{id}/faixa` | Salas | configurações (admin) |
| GET | `/api/alertas?estado=pendente` | Alertas | tela de alertas |
| POST | `/api/alertas/{id}/reconhecer` | Alertas | tela de alertas |
| POST | `/api/alertas/{id}/encerrar` | Alertas | tela de alertas |
| GET | `/api/relatorios/leituras?sala=&inicio=&fim=&formato=pdf` | Relatórios | tela de relatórios |

---

## 3. Dashboard web (React + TypeScript)

Segue a mesma estrutura de pastas do [Tutorial React + TypeScript](Tutorial-React-Native-&-TypeScript):

```
src/
├── pages/        # uma página por rota
├── components/   # peças reutilizáveis: cartão de sala, gráfico, lista de alertas
├── hooks/        # estado + chamadas à API (useSalas, useAlertas)
├── services/     # api.ts: todas as chamadas HTTP
└── types.ts      # tipos que espelham os schemas da API
```

| Página | Rota | Conteúdo | Histórias |
|---|---|---|---|
| Login | `/login` | acesso com usuário e senha | US14 |
| Painel | `/` | cartões de todas as salas com temperatura, umidade e status; indicador de conformidade | US09, US19 |
| Sala | `/salas/:id` | gráfico do histórico com a faixa marcada, eventos de porta e energia, botão de exportar | US08, US15, US16 |
| Alertas | `/alertas` | pendentes e reconhecidos separados; reconhecer e registrar ação corretiva | US12, US26 |
| Relatórios | `/relatorios` | geração do PDF por sala e período | US10 |
| Mapa | `/mapa` | planta baixa com o status de cada câmara por cor | US13 |
| Configurações | `/config` | salas, sensores, faixas, frequência, canais de alerta e usuários (só admin) | US03, US04, US11, US17, US24 |

**Componentes principais:** `CartaoSala`, `GraficoHistorico` (Recharts, com `ReferenceArea` marcando a faixa ideal), `IndicadorConformidade`, `ListaAlertas`, `FormularioFaixa`, `BotaoExportar`.

**Atualização do painel:** na primeira versão o hook `useSalas` consulta a API a cada 10 segundos (polling). Se isso ficar pesado, o backend ganha mais um observador que envia as leituras por WebSocket, sem precisar mexer na ingestão.

**Padrão aplicado:** [Facade](#52-facade) em `services/api.ts`. As páginas chamam funções como `api.salas()` ou `api.reconhecerAlerta(id)` e não lidam com `fetch`, URL base, token ou tratamento de erro.

---

## 4. Banco de dados

```mermaid
erDiagram
    UNIDADE ||--o{ SALA : possui
    UNIDADE ||--o{ GATEWAY : possui
    UNIDADE ||--o{ USUARIO : tem
    SALA ||--o{ SENSOR : "monitorada por"
    SENSOR ||--o{ LEITURA : gera
    SENSOR ||--o{ CALIBRACAO : tem
    SALA ||--o{ EVENTO : registra
    SALA ||--o{ ALERTA : gera
    USUARIO |o--o{ ALERTA : reconhece
    GATEWAY ||--o{ COMANDO : recebe

    SALA {
        int id PK
        string nome
        numeric temp_min
        numeric temp_max
        numeric umid_min
        numeric umid_max
        int intervalo_s
    }
    SENSOR {
        string codigo PK
        int sala_id FK
        bool ativo
        date calibracao_validade
    }
    LEITURA {
        bigint id PK
        string sensor_codigo FK
        numeric temperatura
        numeric umidade
        int bateria_mv
        timestamptz medido_em
    }
    ALERTA {
        int id PK
        int sala_id FK
        string tipo
        string estado
        timestamptz aberto_em
        int reconhecido_por FK
        timestamptz reconhecido_em
        string acao_corretiva
        timestamptz encerrado_em
    }
    COMANDO {
        int id PK
        string gateway_id FK
        json payload
        string status
        timestamptz criado_em
        timestamptz executado_em
    }
```

Tabelas sem atributos no diagrama (unidade, gateway, usuário, evento e calibração) foram simplificadas para facilitar a leitura.

Observações:

- `leitura` é de longe a maior tabela. Ela terá um índice em `(sensor_codigo, medido_em)`, que é o filtro usado pelos gráficos e relatórios. Se o volume crescer muito, a extensão TimescaleDB pode ser adicionada sem mudar o modelo.
- O usuário de banco usado pela API não tem permissão de `UPDATE` nem `DELETE` na tabela `leitura`. Na tabela `alerta`, uma trigger bloqueia qualquer alteração quando o estado é `encerrado`. Assim a regra da [US25](https://github.com/ES2-UFPI/TermoLOG/issues/25) vale mesmo que alguém acesse o banco por fora da API.

---

## 5. Padrões de projeto (GoF)

Os padrões abaixo foram escolhidos porque resolvem problemas que já aparecem nas histórias de usuário. A tabela resume onde cada um entra, e em seguida há uma explicação curta com um esboço de código.

| Padrão | Tipo | Onde | Histórias |
|---|---|---|---|
| [Adapter](#51-adapter) | Estrutural | firmware do nó de borda | US01 |
| [Facade](#52-facade) | Estrutural | firmware do nó central e `api.ts` do dashboard | US01, US09 |
| [Observer](#53-observer) | Comportamental | ingestão → alertas e status das salas | US01, US09, US11, US19 |
| [State](#54-state) | Comportamental | ciclo de vida do alerta | US12, US25, US26 |
| [Strategy](#55-strategy) | Comportamental | canais de notificação e formatos de exportação | US15, US17 |
| [Template Method](#56-template-method) | Comportamental | estrutura dos relatórios | US10, US26 |
| [Command](#57-command) | Comportamental | comandos enviados aos nós | US03, US22 |

### 5.1 Adapter

**Problema:** a biblioteca do DHT22 tem a sua própria API (`readTemperature()`, `readHumidity()`). Se o código de envio e de alarme chamar essa biblioteca diretamente, trocar o sensor (por um SHT31, que é mais preciso, por exemplo) obriga a mexer no firmware inteiro.

**Solução:** o firmware define a interface `Sensor`, e cada sensor real ganha um adaptador para ela.

```cpp
struct Leitura {
  float temperatura;
  float umidade;
};

// Interface que o restante do firmware conhece
class Sensor {
public:
  virtual void iniciar() = 0;
  virtual bool ler(Leitura& out) = 0;
  virtual ~Sensor() {}
};

// Adapta a biblioteca da Adafruit para a interface Sensor
class DHT22Sensor : public Sensor {
  DHT dht;
public:
  explicit DHT22Sensor(uint8_t pino) : dht(pino, DHT22) {}

  void iniciar() override { dht.begin(); }

  bool ler(Leitura& out) override {
    out.temperatura = dht.readTemperature();
    out.umidade = dht.readHumidity();
    return !isnan(out.temperatura) && !isnan(out.umidade);
  }
};

DHT22Sensor dht22(4);
Sensor* sensor = &dht22;   // daqui para frente o código só usa "sensor"
```

Para trocar de sensor basta escrever outro adaptador e mudar uma linha.

### 5.2 Facade

**Problema:** o nó central lida com Wi-Fi, NTP, servidor BLE, fila de envio e HTTPS. Se o `loop()` coordenar tudo isso diretamente, o arquivo principal vira uma sequência difícil de entender e de testar.

**Solução:** a classe `Gateway` oferece poucas operações de alto nível e esconde os subsistemas.

```cpp
class Gateway {
public:
  void iniciar();       // Wi-Fi, NTP e servidor BLE
  void sincronizar();   // envia a fila para a API e busca comandos pendentes
private:
  ServidorBLE ble;      // ao receber uma leitura, coloca na fila
  FilaDeEnvio fila;
  ClienteAPI api;
};

Gateway gateway;

void setup() { gateway.iniciar(); }

void loop() {
  gateway.sincronizar();
  delay(30000);
}
```

O mesmo raciocínio vale no dashboard. O arquivo `services/api.ts` é a fachada da API: as funções internas `get` e `post` cuidam da URL base, do token de login e dos erros, e as páginas só enxergam isto:

```ts
export const api = {
  salas: () => get<Sala[]>('/salas'),
  historico: (salaId: number, inicio: string, fim: string) =>
    get<Leitura[]>(`/salas/${salaId}/leituras?inicio=${inicio}&fim=${fim}`),
  reconhecerAlerta: (id: number) => post(`/alertas/${id}/reconhecer`),
};
```

### 5.3 Observer

**Problema:** quando uma leitura chega, várias coisas precisam acontecer: verificar a faixa e abrir alerta, atualizar o status da sala no painel, recalcular a conformidade e, mais para frente, enviar a leitura por WebSocket. Se o `IngestaoService` chamar cada uma dessas funções, ele passa a depender de todos os módulos e cresce a cada funcionalidade nova.

**Solução:** a ingestão publica que uma leitura foi registrada, e cada módulo interessado se inscreve para ser avisado.

```python
# ingestao/eventos.py
from typing import Protocol

class ObservadorDeLeitura(Protocol):
    def ao_registrar(self, leitura: Leitura) -> None: ...

class PublicadorDeLeituras:
    def __init__(self) -> None:
        self._observadores: list[ObservadorDeLeitura] = []

    def inscrever(self, observador: ObservadorDeLeitura) -> None:
        self._observadores.append(observador)

    def notificar(self, leitura: Leitura) -> None:
        for observador in self._observadores:
            try:
                observador.ao_registrar(leitura)
            except Exception:
                logger.exception("falha em %s", type(observador).__name__)
```

```python
# main.py
publicador.inscrever(VerificadorDeFaixa(alerta_service))   # módulo de alertas
publicador.inscrever(AtualizadorDeStatus(sala_service))    # painel e conformidade
```

A leitura é gravada no banco antes da notificação. Se um observador falhar, a leitura continua salva e os demais observadores rodam normalmente.

### 5.4 State

**Problema:** o alerta se comporta de um jeito diferente em cada etapa. Pendente pode ser reconhecido; reconhecido pode receber a ação corretiva e ser encerrado; encerrado não aceita mais nada. Com vários `if alerta.estado == ...` espalhados pelas rotas, é fácil esquecer uma verificação e acabar permitindo editar um alerta que já foi encerrado.

**Solução:** cada estado é uma classe que sabe quais operações são permitidas nele.

```python
# alertas/estados.py
class TransicaoInvalida(Exception):
    pass

class EstadoAlerta:
    nome = ""

    def reconhecer(self, alerta, usuario):
        raise TransicaoInvalida(f"alerta {self.nome} não pode ser reconhecido")

    def encerrar(self, alerta, acao_corretiva):
        raise TransicaoInvalida(f"alerta {self.nome} não pode ser encerrado")

class Pendente(EstadoAlerta):
    nome = "pendente"

    def reconhecer(self, alerta, usuario):
        alerta.reconhecido_por = usuario.id
        alerta.reconhecido_em = agora()
        alerta.estado = Reconhecido.nome

class Reconhecido(EstadoAlerta):
    nome = "reconhecido"

    def encerrar(self, alerta, acao_corretiva):
        alerta.acao_corretiva = acao_corretiva
        alerta.encerrado_em = agora()
        alerta.estado = Encerrado.nome

class Encerrado(EstadoAlerta):
    nome = "encerrado"   # estado final: qualquer operação cai na exceção da classe base

ESTADOS = {e.nome: e() for e in (Pendente, Reconhecido, Encerrado)}
```

O `Alerta` guarda no banco só o nome do estado e delega a operação para o objeto correspondente:

```python
class Alerta(SQLModel, table=True):
    ...
    def reconhecer(self, usuario):
        ESTADOS[self.estado].reconhecer(self, usuario)
```

Na rota, `TransicaoInvalida` vira uma resposta `409 Conflict`.

### 5.5 Strategy

O Strategy aparece em dois lugares.

**Canais de notificação.** O usuário escolhe no perfil por quais canais quer ser avisado. Cada canal é uma estratégia com a mesma interface:

```python
# notificacoes/canais.py
class CanalNotificacao(ABC):
    @abstractmethod
    def enviar(self, destinatario: Usuario, alerta: Alerta) -> None: ...

class CanalEmail(CanalNotificacao):
    def enviar(self, destinatario, alerta):
        ...  # SMTP

class CanalPush(CanalNotificacao):
    def enviar(self, destinatario, alerta):
        ...  # Web Push

CANAIS: dict[str, CanalNotificacao] = {
    "email": CanalEmail(),
    "push": CanalPush(),
}
```

```python
# notificacoes/service.py
def notificar(alerta: Alerta, destinatario: Usuario) -> None:
    for nome in destinatario.canais:
        try:
            CANAIS[nome].enviar(destinatario, alerta)
            registrar_envio(alerta, nome, sucesso=True)
        except Exception:
            registrar_envio(alerta, nome, sucesso=False)   # segue para o próximo canal
```

Adicionar WhatsApp ou SMS é criar uma classe nova e uma linha no dicionário. O `try` por canal atende o critério da US17 de que a falha em um canal não impede os outros.

**Formatos de exportação.** `FormatoPDF`, `FormatoExcel` e `FormatoCSV` implementam a mesma interface `FormatoExportacao`, e o formato escolhido no botão de exportar define qual deles o relatório usa. O uso aparece junto com o Template Method, logo abaixo.

### 5.6 Template Method

**Problema:** todo relatório entregue à fiscalização precisa do mesmo cabeçalho: estabelecimento, sala, período e responsável técnico. O que muda é o conteúdo: a tabela de leituras em um, a lista de alertas com ações corretivas em outro.

**Solução:** a classe base define a sequência fixa de montagem, e as subclasses preenchem apenas as partes que variam.

```python
# relatorios/relatorios.py
class Relatorio(ABC):
    def __init__(self, formato: FormatoExportacao):
        self.formato = formato   # Strategy: PDF, Excel ou CSV

    def gerar(self, filtro: FiltroRelatorio) -> bytes:
        # método-template: a ordem dos passos é a mesma para todo relatório
        cabecalho = self.cabecalho(filtro)
        colunas = self.colunas()
        linhas = self.linhas(filtro)
        return self.formato.exportar(cabecalho, colunas, linhas)

    def cabecalho(self, filtro) -> dict:
        sala = buscar_sala(filtro.sala_id)
        return {
            "estabelecimento": sala.unidade.nome,
            "sala": sala.nome,
            "periodo": f"{filtro.inicio:%d/%m/%Y} a {filtro.fim:%d/%m/%Y}",
            "responsavel_tecnico": sala.unidade.responsavel_tecnico,
        }

    @abstractmethod
    def colunas(self) -> list[str]: ...

    @abstractmethod
    def linhas(self, filtro) -> list[list]: ...


class RelatorioDeLeituras(Relatorio):
    def colunas(self):
        return ["Data/hora", "Sensor", "Temperatura (°C)", "Umidade (%)"]

    def linhas(self, filtro):
        return [[l.medido_em, l.sensor_codigo, l.temperatura, l.umidade]
                for l in buscar_leituras(filtro)]


class RelatorioDeAlertas(Relatorio):
    def colunas(self):
        return ["Aberto em", "Tipo", "Reconhecido por", "Ação corretiva"]

    def linhas(self, filtro):
        ...
```

Uso na rota:

```python
FORMATOS = {"pdf": FormatoPDF(), "xlsx": FormatoExcel(), "csv": FormatoCSV()}

relatorio = RelatorioDeLeituras(FORMATOS[formato])
arquivo = relatorio.gerar(filtro)
```

O Template Method garante o cabeçalho em todos os relatórios, e o Strategy decide o formato do arquivo. Os dois são independentes: um relatório novo já funciona em todos os formatos, e um formato novo serve para todos os relatórios.

### 5.7 Command

**Problema:** o servidor precisa mandar ações para os nós (mudar o intervalo de leitura, atualizar a faixa, ligar a climatização), mas não consegue falar com eles na hora: o nó central só busca comandos quando sincroniza, e o nó de borda só recebe quando acorda. Além disso, toda ação sobre um equipamento precisa ficar registrada (US22).

**Solução:** cada ação vira um objeto comando. Ele é salvo no banco, entregue quando o nó estiver disponível e marcado como executado depois da confirmação.

```python
# atuacao/comandos.py
class Comando(ABC):
    tipo: str

    def __init__(self, sensor: str):
        self.sensor = sensor

    @abstractmethod
    def parametros(self) -> dict: ...

    def serializar(self) -> dict:
        return {"tipo": self.tipo, "sensor": self.sensor, **self.parametros()}


class AlterarFrequencia(Comando):
    tipo = "alterar_frequencia"

    def __init__(self, sensor: str, intervalo_s: int):
        super().__init__(sensor)
        self.intervalo_s = intervalo_s

    def parametros(self):
        return {"intervalo_s": self.intervalo_s}


class AtualizarFaixa(Comando):
    tipo = "atualizar_faixa"
    ...
```

```python
# atuacao/service.py
def enfileirar(session: Session, comando: Comando, gateway_id: str) -> None:
    session.add(ComandoRegistro(
        gateway_id=gateway_id,
        payload=comando.serializar(),
        status="pendente",
    ))
    session.commit()
```

No firmware, o nó de borda lê o campo `tipo` do comando recebido e aplica a mudança no próximo ciclo, sem reiniciar (critério da US03). Com isso o projeto ganha três coisas de graça: fila (o comando espera até o nó buscar), histórico (cada comando tem data de criação e de execução) e retentativa (se o nó não confirmar, o comando continua pendente na próxima sincronização).

---

## Referências

- GAMMA, E.; HELM, R.; JOHNSON, R.; VLISSIDES, J. *Padrões de Projeto: soluções reutilizáveis de software orientado a objetos*. Porto Alegre: Bookman, 2000.
- [Refactoring Guru: Padrões de Projeto](https://refactoring.guru/pt-br/design-patterns)
- [FastAPI: Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)
