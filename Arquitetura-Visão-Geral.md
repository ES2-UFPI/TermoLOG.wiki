# Visão Geral da Arquitetura

O TermoLOG é um sistema distribuído: uma parte roda no hardware instalado nas salas, outra no servidor e outra no navegador de quem acompanha o painel. Para não misturar essas responsabilidades, a solução foi organizada em quatro camadas. Cada camada tem um papel bem definido e conversa apenas com a camada vizinha.

```mermaid
flowchart LR
    subgraph U["Unidade monitorada (farmácia, restaurante, data center)"]
        direction TB
        N1["Nó de borda<br/>ESP32 + DHT22<br/>Sala de manipulação"]
        N2["Nó de borda<br/>ESP32 + DHT22<br/>Estoque"]
        N3["Nó de borda<br/>ESP32 + DHT22<br/>Câmara fria"]
        GW["Nó central<br/>(gateway)"]
        N1 -- BLE --> GW
        N2 -- BLE --> GW
        N3 -- BLE --> GW
    end

    subgraph S["Servidor (Docker Compose)"]
        API["API FastAPI"]
        DB[("PostgreSQL")]
        API -- SQL --> DB
    end

    WEB["Dashboard web<br/>React + TypeScript"]
    EXT["Provedores de notificação<br/>e-mail, push, WhatsApp, SMS"]

    GW -- "HTTPS (via VPN)" --> API
    WEB -- "HTTPS / JSON" --> API
    API --> EXT
```

---

## Camadas

### 1. Camada de borda (nós sensores)

Formada pelos ESP32 instalados em cada sala ou câmara, cada um com um sensor DHT22. O nó acorda no intervalo configurado, lê temperatura e umidade, compara a leitura com a faixa da sala e envia o resultado para o nó central via Bluetooth Low Energy. Depois volta para o deep sleep para economizar bateria.

Essa camada também toma decisões locais simples. Se a leitura estiver fora da faixa, o próprio nó aciona o LED e o buzzer de alarme, sem esperar resposta do servidor. Assim quem está no local é avisado mesmo que a internet da unidade esteja fora do ar ([US21](https://github.com/ES2-UFPI/TermoLOG/issues/21)).

Mais adiante os nós também vão ler o sensor de abertura de porta ([US08](https://github.com/ES2-UFPI/TermoLOG/issues/8)) e acionar atuadores, como o equipamento de climatização ([US22](https://github.com/ES2-UFPI/TermoLOG/issues/22)).

### 2. Camada de concentração (nó central)

Cada unidade tem um nó central dedicado, que recebe as leituras de todos os nós de borda do local e as encaminha ao servidor por HTTPS, através da VPN. Ele é a ponte entre a rede BLE da unidade e a internet.

Duas responsabilidades dele merecem destaque:

- **fila local de envio:** se a conexão com o servidor cair, as leituras ficam guardadas no nó central e são enviadas em lote quando a conexão voltar. Como o TermoLOG serve de registro para fiscalização, um buraco no histórico não é aceitável;
- **entrega de comandos:** a cada sincronização o nó central pergunta ao servidor se existem comandos pendentes (por exemplo, mudar a frequência de leitura de um sensor) e os repassa ao nó de borda correspondente.

A comunicação é sempre iniciada pelo nó central. Com isso o servidor nunca precisa "entrar" na rede da unidade, o que simplifica a configuração de rede e mantém a VPN como único caminho até as rotas de ingestão.

> A escolha do hardware do nó central (um ESP32 dedicado ou um dispositivo como Raspberry Pi) ainda está em [Pontos em Aberto](Arquitetura-Pontos-em-Aberto). Nos dois casos a arquitetura é a mesma.

### 3. Camada de aplicação (backend)

API REST em FastAPI, executada em container Docker junto com o PostgreSQL. Aqui ficam as regras de negócio: validar e gravar as leituras, identificar desvios, abrir e acompanhar alertas, enviar notificações, gerar relatórios e controlar o acesso dos usuários.

O backend é um único serviço (monólito modular), dividido internamente em módulos por assunto: ingestão, salas e sensores, alertas, notificações, relatórios, atuação e usuários. Para uma equipe de quatro pessoas, manter um só deploy é bem mais simples do que manter vários serviços, e a separação em módulos já evita que tudo fique acoplado. Cada módulo está descrito em [Detalhamento dos Módulos](Arquitetura-Detalhamento-dos-Módulos).

### 4. Camada de apresentação (dashboard web)

Aplicação web em React + TypeScript, acessada pelo navegador do computador ou do celular ([US14](https://github.com/ES2-UFPI/TermoLOG/issues/14)). Mostra o painel com todas as salas, o histórico em gráfico, os alertas pendentes e reconhecidos, os relatórios e as telas de configuração. O dashboard não guarda regra de negócio: tudo o que ele exibe vem da API em JSON.

### Infraestrutura e serviços externos

| Recurso | Uso no TermoLOG |
|---|---|
| PostgreSQL 16 | salas, sensores, leituras, alertas, usuários e comandos |
| Docker / Docker Compose | sobe API e banco com um único comando, igual nas máquinas da equipe e no servidor |
| VPN | só os nós centrais conectados à VPN alcançam as rotas de ingestão |
| Provedores de notificação | envio dos alertas por e-mail (SMTP), push, WhatsApp e SMS |

---

## Fluxo principal: da leitura ao alerta

O diagrama abaixo mostra o caminho de uma leitura desde o sensor até o usuário.

```mermaid
sequenceDiagram
    autonumber
    participant NB as Nó de borda
    participant NC as Nó central
    participant API as API (FastAPI)
    participant DB as PostgreSQL
    participant U as Usuário

    NB->>NB: lê o DHT22 e compara com a faixa
    NB->>NC: leitura via BLE
    NC->>NC: guarda na fila local
    NC->>API: POST /api/leituras (lote via HTTPS)
    API->>DB: grava as leituras
    API->>API: verifica a faixa da sala
    alt leitura fora da faixa
        API->>DB: abre alerta
        API-->>U: notificação (e-mail, push...)
    end
    API-->>NC: 201 Created
    NC->>API: GET /api/gateways/{id}/comandos
    API-->>NC: comandos pendentes
    NC->>NB: repassa os comandos via BLE
    U->>API: painel consulta salas e alertas
```

Depois que o alerta é aberto, o responsável o reconhece pelo painel e registra a ação corretiva tomada ([US12](https://github.com/ES2-UFPI/TermoLOG/issues/12), [US26](https://github.com/ES2-UFPI/TermoLOG/issues/26)). Leituras e alertas encerrados nunca são alterados, apenas consultados e exportados ([US25](https://github.com/ES2-UFPI/TermoLOG/issues/25)).

---

## Decisões de arquitetura

| Decisão | Motivo |
|---|---|
| O alarme também é decidido no nó de borda | o aviso local não pode depender da internet nem do servidor |
| Fila de envio no nó central | quedas de conexão não podem gerar buracos no histórico |
| Comunicação sempre iniciada pelo nó central | a rede da unidade não fica exposta; os comandos são buscados pelo próprio nó |
| Envio em lote | menos requisições HTTPS e menos tempo de rádio ligado |
| Monólito modular no backend | um único deploy para uma equipe pequena, com o código separado por assunto |
| Histórico somente de inserção | leituras e alertas encerrados não são editados nem apagados, como exige a auditoria |

---

## Padrões de projeto

Alguns padrões do catálogo GoF aparecem em pontos específicos da arquitetura. A explicação de cada um, com esboço de código, está em [Detalhamento dos Módulos](Arquitetura-Detalhamento-dos-Módulos#5-padrões-de-projeto-gof).

| Padrão | Onde | Para quê |
|---|---|---|
| Adapter | firmware do nó de borda | trocar ou adicionar sensores sem mexer no restante do firmware |
| Facade | firmware do nó central e `api.ts` do dashboard | esconder BLE, fila e HTTPS (ou `fetch`, token e URL) atrás de poucas chamadas |
| Observer | ingestão de leituras | avisar alertas e status das salas sem acoplar a ingestão a esses módulos |
| State | ciclo de vida do alerta | controlar as transições pendente → reconhecido → encerrado |
| Strategy | notificações e exportação | escolher o canal (e-mail, push, WhatsApp, SMS) e o formato (PDF, Excel, CSV) |
| Template Method | relatórios | manter o mesmo cabeçalho exigido pela vigilância sanitária em todos os relatórios |
| Command | atuação nos nós | enfileirar, registrar e confirmar as ações enviadas aos dispositivos |

---

## Bibliotecas, frameworks e serviços de terceiros

| Camada | Tecnologia | Uso |
|---|---|---|
| Borda e nó central | Arduino core para ESP32 (Espressif) | base do firmware: Wi-Fi, BLE, deep sleep e `Preferences` |
| Borda | DHT sensor library + Adafruit Unified Sensor | leitura do DHT22 |
| Nó central | `HTTPClient` / `WiFiClientSecure` | envio HTTPS para a API |
| Nó central | ArduinoJson | montagem do lote de leituras e leitura dos comandos |
| Backend | FastAPI + Pydantic | rotas, validação dos dados e documentação automática (Swagger) |
| Backend | SQLModel / SQLAlchemy + psycopg | acesso ao PostgreSQL |
| Backend | Alembic | migrações do banco |
| Backend | ReportLab e openpyxl | geração de PDF e Excel |
| Backend | pytest | testes automatizados |
| Frontend | React + TypeScript + Vite | dashboard web |
| Frontend | React Router e Recharts | navegação e gráficos |
| Infraestrutura | Docker, Docker Compose e PostgreSQL 16 | ambiente de desenvolvimento e implantação |
