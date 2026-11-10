# Detalhamento dos Módulos

Os módulos seguem as camadas descritas na [Visão Geral](Arquitetura-Visão-Geral). As histórias de usuário citadas (US) estão nas [issues do repositório](https://github.com/ES2-UFPI/TermoLOG/issues). Os nomes dos componentes ainda podem mudar durante a implementação.

## 1. Firmware

### 1.1 Nó de borda

Roda em cada ESP32 com DHT22. Lê o sensor no intervalo configurado, compara com a faixa da sala, liga ou desliga o alarme local e envia a leitura para o nó central por LoRa/LoRaWAN. Entre uma leitura e outra fica em deep sleep para economizar bateria.

**Histórias relacionadas:** US01, US03, US21

### 1.2 Nó central

Recebe as leituras dos nós de borda por LoRa/LoRaWAN e envia em lote para a API por HTTPS. As leituras ficam numa fila até a API confirmar o recebimento, então nada se perde se a internet cair. A resposta de cada envio traz a configuração nova dos nós (frequência de leitura ou faixa), quando houver, e ele repassa por LoRa/LoRaWAN ([Contrato de API](Arquitetura-Contrato-de-API)).

**Histórias relacionadas:** US01, US03

## 2. Backend (FastAPI)

Cada módulo é uma pasta com as rotas (`router.py`), as regras de negócio (`service.py`) e os modelos do banco (`models.py`).

### Diagrama de classes do domínio

Classes do banco já implementadas (SQLAlchemy), com os atributos e as relações. `?` marca campo que pode ser nulo.

```mermaid
classDiagram
    direction LR
    class Sala {
        +id: int
        +nome: str
        +descricao: str?
        +temperatura_min: float?
        +temperatura_max: float?
        +umidade_min: float?
        +umidade_max: float?
    }
    class Sensor {
        +id: int
        +sala_id: int
        +gateway_id: int
        +ativo: bool
        +data_cadastro: datetime
    }
    class Gateway {
        +id: int
        +nome: str
        +chave_api_hash: str
        +ultimo_contato: datetime?
        +data_cadastro: datetime
    }
    class Leitura {
        +id: int
        +sensor_id: int
        +sala_id: int
        +temperatura: float
        +umidade: float
        +data_hora: datetime
        +dentro_da_faixa: bool?
    }
    class Lote {
        +id: int
        +gateway_id: int
        +lote_id: UUID
        +aceitas: int
        +rejeitadas: list
        +recebido_em: datetime
    }
    class Alerta {
        +id: int
        +sala_id: int
        +sensor_id: int
        +leitura_id: int
        +tipo: TipoDoDesvio
        +data_hora: datetime
        +situacao: Situacao
        +reconhecido_em: datetime
        +acao_corretiva: str
        +encerrado_em: datetime
    }
    Sala "1" --> "0..*" Sensor : tem
    Gateway "1" --> "0..*" Sensor : atende
    Sensor "1" --> "0..*" Leitura : mede
    Sala "1" --> "0..*" Leitura : registrada em
    Gateway "1" --> "0..*" Lote : envia
    Leitura "1" --> "0..*" Alerta : abre
    Sala "1" --> "0..*" Alerta
    Sensor "1" --> "0..*" Alerta
```

- A `Leitura` guarda a `sala_id` do momento da medição. Se o sensor mudar de sala depois, o histórico não muda.
- O `Lote` guarda o resultado de cada envio do gateway, para um reenvio com o mesmo `lote_id` não gravar as leituras de novo.
- O `Alerta` tem no máximo um pendente por sala e tipo de desvio (índice único parcial no banco).

### Diagrama de classes dos serviços

As rotas recebem a sessão do banco por injeção de dependência e não têm regra de negócio. Os serviços não fazem commit: quem fecha a transação é a rota (ver [seção 4.4](#44-padrões-já-presentes-no-código)).

```mermaid
classDiagram
    direction TB
    class Session {
        <<SQLAlchemy>>
        +add()
        +flush()
        +commit()
    }
    class LeituraService {
        -sessao: Session
        +registrar_lote(gateway_id, lote_id, leituras) Lote
        +historico_do_sensor(sensor_id, inicio, fim, pagina, tamanho)
        -_motivo_da_rejeicao(leitura, sensor, agora) str?
    }
    class AlertaService {
        -sessao: Session
        -observadores: list~ObservadorDeAlerta~
        +inscrever(observador)
        +abrir(leitura, sala, tipos, agora)
        +avisar()
    }
    class SalaService {
        -sessao: Session
        +cadastrar(nome, descricao, faixa) Sala
        +listar() list~Sala~
        +obter(sala_id) Sala
        +editar(sala_id, campos) Sala
        +status() list
        +conformidade(agora) dict
    }
    class SensorService {
        -sessao: Session
        +cadastrar(sala_id, gateway_id) Sensor
        +listar_da_sala(sala_id) list~Sensor~
        +desativar(sensor_id) Sensor
    }
    class GatewayService {
        -sessao: Session
        +cadastrar(nome) Gateway
        +listar() list~Gateway~
        +autenticar(chave_api) Gateway
        +registrar_contato(gateway)
        +esta_online(gateway) bool
    }
    LeituraService --> Session
    SalaService --> Session
    SensorService --> Session
    GatewayService --> Session
    AlertaService --> Session
    LeituraService ..> Leitura : grava
    LeituraService ..> Lote : grava
    LeituraService ..> AlertaService : abrir(leitura, sala, tipos, agora)
    AlertaService ..> Alerta : abre
    LeituraService ..> SalaService : desvios(leitura, sala)
    SalaService ..> Sala
    SensorService ..> Sensor
    GatewayService ..> Gateway
```

As classes dos módulos que ainda não foram implementados (notificações, relatórios e o ciclo do alerta) estão nos diagramas da [seção 4](#4-padrões-de-projeto).

### 2.1 Leituras

Recebe os lotes enviados pelo nó central, confere se o sensor existe, está ativo e pertence àquele nó central, e grava as leituras com data, hora e sala. Ao gravar, compara cada leitura com a faixa da sala e abre um alerta pendente para cada desvio.

**Componentes:** `LeituraService`, `Leitura`, `Lote`

**Histórias relacionadas:** US01, US04

### 2.2 Salas e Sensores

Cadastro de salas e sensores. Cada sensor tem um ID único e fica vinculado a uma sala. Também guarda a faixa de temperatura e umidade de cada sala, a frequência de leitura e a data de calibração dos sensores.

**Componentes:** `SalaService`, `SensorService`, `Sala`, `Sensor`

**Histórias relacionadas:** US02, US03, US04, US05, US11, US18

### 2.3 Alertas

Abre um alerta quando uma leitura sai da faixa da sala ou quando a sala fica sem enviar leituras. O alerta começa como pendente, passa a reconhecido quando alguém confirma no painel que viu (fica registrado quem e quando) e é encerrado quando a ação corretiva é registrada. Depois de encerrado não pode mais ser alterado.

**Componentes:** `Alerta` e `AlertaService` (já criados). Previstas: as situações `Pendente`, `Reconhecido` e `Encerrado`

**Histórias relacionadas:** US07, US11, US12, US25, US26

**Padrões aplicados:** State e Observer (ver [seção 4](#4-padrões-de-projeto))

### 2.4 Notificações

Envia o alerta pelos canais que cada usuário escolheu no perfil: e-mail, push, Telegram. Se o envio falhar em um canal, os outros continuam funcionando. Fora do horário comercial, o aviso vai para o contato de plantão. Cada tentativa de envio (alerta, canal, destino, sucesso ou erro, data e hora) fica na tabela `envios_de_notificacao`, que a US20 também usa.

**Componentes:** `NotificacaoService`, `CanalNotificacao` e `CanalEmail` (já criados, [#115](https://github.com/ES2-UFPI/TermoLOG/issues/115)). Previstos: `CanalPush`, `CanalTelegram`, `ComandoDeAlarme`

**Histórias relacionadas:** US17, US20

**Padrões aplicados:** Strategy (canais) e Observer (recebe os alertas abertos). Ver [seção 4](#4-padrões-de-projeto)

### 2.5 Relatórios

Gera o relatório em PDF para a vigilância sanitária, com cabeçalho fixo (estabelecimento, sala, período e responsável técnico) e a tabela de leituras, e também o relatório de alertas com as ações corretivas. Além disso, exporta o histórico de uma sala em PDF, Excel ou CSV.

**Componentes previstos:** `RelatorioService`, `Exportador`, `ExportadorPDF`, `ExportadorExcel`, `ExportadorCSV`

**Histórias relacionadas:** US10, US15, US26

**Padrão aplicado:** Strategy (ver [seção 4](#4-padrões-de-projeto))

### 2.6 Usuários

Login com usuário e senha e controle de perfis. Só administradores podem alterar faixas, sensores e destinatários de alerta.

**Componentes previstos:** `AuthService`, `UsuarioService`, `Usuario`

**Histórias relacionadas:** US14, US24

### 2.7 Gateways

Cadastro dos nós centrais (gateways). Cada um recebe uma chave de API no cadastro, e o backend guarda só o hash dela. As rotas de envio de leituras conferem essa chave. O último contato de cada gateway mostra se ele está online.

**Componentes:** `GatewayService`, `Gateway`

**Histórias relacionadas:** US01, US07

## 3. Dashboard web (React Native + TypeScript)

Segue a estrutura do [tutorial de React](Tutorial-React-Native-&-TypeScript), com as pastas `pages`, `components`, `hooks` e `services`. Telas previstas:

- **Painel:** todas as salas com temperatura, umidade e status, destacando as que estão fora da faixa (US09, US19);
- **Sala:** gráfico do histórico com a faixa ideal marcada e botão de exportar (US15, US16);
- **Alertas:** pendentes e reconhecidos separados, com a opção de reconhecer e registrar a ação corretiva (US12, US26);
- **Relatórios:** geração do PDF por sala e período (US10);
- **Configurações:** salas, sensores, faixas e canais de alerta (US03, US11, US17);
- **Login** (US14).

## 4. Padrões de projeto

São três padrões, cada um resolvendo um problema diferente: **Strategy** para trocar a forma de fazer a mesma tarefa (canal de notificação e formato de exportação), **State** para o ciclo de vida do alerta e **Observer** para avisar quem precisa saber quando um alerta é aberto.

### 4.1 Strategy

**Problema:** a mesma tarefa pode ser feita de jeitos diferentes, escolhidos pelo usuário. Na US17 ele escolhe por quais canais quer receber os alertas, e pode escolher mais de um. Na US15 escolhe se exporta em PDF, Excel ou CSV.

**Solução:** cada jeito vira uma classe com o mesmo método. O serviço só conhece a interface e usa a estratégia escolhida.

```mermaid
classDiagram
    direction LR
    class NotificacaoService {
        +alerta_aberto(alerta, sessao)
    }
    class CanalNotificacao {
        <<interface>>
        +enviar(canal, alerta)
    }
    class CanalEmail {
        +enviar(canal, alerta)
    }
    class CanalPush {
        +enviar(canal, alerta)
    }
    class CanalTelegram {
        +enviar(canal, alerta)
    }
    NotificacaoService o-- "1..*" CanalNotificacao
    CanalNotificacao <|.. CanalEmail
    CanalNotificacao <|.. CanalPush
    CanalNotificacao <|.. CanalTelegram

    class RelatorioService {
        +exportar(sala_id, inicio, fim, formato) bytes
    }
    class Exportador {
        <<interface>>
        +exportar(dados) bytes
    }
    class ExportadorPDF {
        +exportar(dados) bytes
    }
    class ExportadorExcel {
        +exportar(dados) bytes
    }
    class ExportadorCSV {
        +exportar(dados) bytes
    }
    RelatorioService --> Exportador
    Exportador <|.. ExportadorPDF
    Exportador <|.. ExportadorExcel
    Exportador <|.. ExportadorCSV
```

Cada canal envia de um jeito diferente (servidor SMTP no e-mail, a API do Telegram, um serviço de push), mas para o módulo de notificações isso não importa: ele só precisa enviar o alerta. O `enviar` recebe o **canal do usuário** (`CanalDoUsuario`), e não o usuário: é no canal que está o destino, que pode ser outro que o do login (um e-mail da equipe, um grupo do Telegram).

```python
class CanalNotificacao(ABC):
    @abstractmethod
    def enviar(self, canal, alerta): ...

class CanalEmail(CanalNotificacao):
    def enviar(self, canal, alerta):
        ...  # envio por SMTP, para canal.destino

def canais_padrao():
    return {"email": CanalEmail()}  # Telegram e push entram aqui

class NotificacaoService:
    def __init__(self, canais):
        self.canais = canais

    def alerta_aberto(self, alerta, sessao):
        for canal in canais_ativos(sessao):
            erro = None
            try:
                self.canais[canal.tipo].enviar(canal, alerta)
            except Exception as falha:
                erro = str(falha)
            registrar_envio(sessao, alerta, canal, erro)
```

Assim dá para começar só com o e-mail e adicionar push e Telegram depois, criando uma classe nova e uma entrada em `canais_padrao`, sem mexer no `NotificacaoService`. O `try` dentro do laço atende o critério da US17 de que a falha em um canal não impede o envio pelos outros, e cada tentativa, com sucesso ou erro, fica registrada em `envios_de_notificacao`. Um canal ativo cujo tipo ainda não tem classe vira um envio com erro no registro.

Na exportação a ideia é a mesma: o relatório monta os dados uma vez só, e quem decide o formato do arquivo é o exportador escolhido.

### 4.2 State

**Problema:** o alerta passa por `pendente` → `reconhecido` → `encerrado`, e o que pode ser feito com ele depende de em que situação está. Só um alerta pendente pode ser reconhecido, só um reconhecido pode ser encerrado, e um encerrado não muda mais (US25). Com `if` espalhados pelo serviço, cada regra nova (por exemplo, reabrir ou escalar para o plantão) teria que mexer em todos eles.

**Solução:** cada situação vira uma classe que sabe quais ações aceita e para qual situação o alerta vai. O alerta delega a ação para a situação atual. É daqui que saem os 409 do [Contrato de API](Arquitetura-Contrato-de-API#27-alertas).

```mermaid
stateDiagram-v2
    [*] --> pendente : leitura fora da faixa
    pendente --> reconhecido : reconhecer(usuario)
    reconhecido --> encerrado : encerrar(acao_corretiva)
    encerrado --> [*]
```

```mermaid
classDiagram
    direction LR
    class Alerta {
        +situacao: Situacao
        +reconhecer(usuario)
        +encerrar(acao_corretiva)
    }
    class SituacaoDoAlerta {
        <<abstract>>
        +reconhecer(alerta, usuario)
        +encerrar(alerta, acao_corretiva)
    }
    class Pendente {
        +reconhecer(alerta, usuario)
    }
    class Reconhecido {
        +encerrar(alerta, acao_corretiva)
    }
    class Encerrado
    class TransicaoInvalida {
        <<exception>>
    }
    Alerta --> SituacaoDoAlerta : situação atual
    SituacaoDoAlerta <|-- Pendente
    SituacaoDoAlerta <|-- Reconhecido
    SituacaoDoAlerta <|-- Encerrado
    SituacaoDoAlerta ..> TransicaoInvalida : lança
```

```python
class TransicaoInvalida(Exception): ...  # a rota responde 409

class SituacaoDoAlerta:
    def reconhecer(self, alerta, usuario):
        raise TransicaoInvalida("alerta não está pendente")

    def encerrar(self, alerta, acao_corretiva):
        raise TransicaoInvalida("alerta precisa estar reconhecido")

class Pendente(SituacaoDoAlerta):
    def reconhecer(self, alerta, usuario):
        alerta.reconhecido_por, alerta.reconhecido_em = usuario, agora()
        alerta.situacao = "reconhecido"

class Reconhecido(SituacaoDoAlerta):
    def encerrar(self, alerta, acao_corretiva):
        alerta.acao_corretiva, alerta.encerrado_em = acao_corretiva, agora()
        alerta.situacao = "encerrado"

class Encerrado(SituacaoDoAlerta):
    def encerrar(self, alerta, acao_corretiva):
        raise TransicaoInvalida("alerta já encerrado")

SITUACOES = {"pendente": Pendente(), "reconhecido": Reconhecido(), "encerrado": Encerrado()}
```

O banco continua guardando a situação como texto (`alertas.situacao`, com `CHECK` nos três valores), e o serviço escolhe a classe pelo valor. Entra com as rotas de reconhecer e encerrar (US12, US26).

### 4.3 Observer

**Problema:** quando um alerta é aberto, mais de uma parte do sistema precisa reagir: as notificações avisam os responsáveis (US17) e o gateway precisa receber o comando para o nó apitar o alarme local (US21). Se o `LeituraService` chamar cada uma delas, ele passa a depender de todas, e cada reação nova obriga a mexer na ingestão de leituras.

**Solução:** o serviço de alertas mantém uma lista de observadores e avisa todos quando abre um alerta. Quem quiser reagir só se inscreve.

```mermaid
classDiagram
    direction LR
    class AlertaService {
        -observadores: list~ObservadorDeAlerta~
        +inscrever(observador)
        +abrir(leitura, sala, tipos, agora)
        +avisar()
    }
    class ObservadorDeAlerta {
        <<interface>>
        +alerta_aberto(alerta, sessao)
    }
    class NotificacaoService {
        +alerta_aberto(alerta, sessao)
    }
    class ComandoDeAlarme {
        +alerta_aberto(alerta, sessao)
    }
    LeituraService ..> AlertaService : abre alerta
    AlertaService o-- "0..*" ObservadorDeAlerta
    ObservadorDeAlerta <|.. NotificacaoService
    ObservadorDeAlerta <|.. ComandoDeAlarme
```

```mermaid
sequenceDiagram
    participant R as Rota do lote
    participant L as LeituraService
    participant A as AlertaService
    participant N as NotificacaoService
    participant C as ComandoDeAlarme
    R->>L: registrar_lote(...)
    L->>A: abrir(leitura, sala, tipos, agora)
    A->>A: grava o alerta pendente e guarda os novos
    R->>R: sessao.commit()
    R->>A: avisar()
    A->>N: alerta_aberto(alerta, sessao)
    N->>N: envia pelos canais (Strategy)
    A->>C: alerta_aberto(alerta, sessao)
    C->>C: enfileira o comando para o gateway
```

O `AlertaService` fica em `alertas/service.py` (#113). O `LeituraService` chama `abrir` para cada leitura fora da faixa e não conhece nenhum observador. Os observadores são inscritos na dependência `alerta_service`, em `alertas/router.py`, e hoje a lista tem o `NotificacaoService` (#115), com os canais de `canais_padrao()`. O comando de alarme entra ali também. Cada aviso recebe uma sessão própria (`sessao`), que o `avisar()` commita se o observador terminar sem erro: é nela que o `NotificacaoService` grava o registro dos envios. O `avisar()` roda depois da resposta (`BackgroundTasks`), então um servidor de e-mail lento não atrasa o gateway.

- Só um alerta novo gera aviso. O `INSERT` usa `ON CONFLICT DO NOTHING` com `RETURNING`, então uma leitura que só mantém um alerta pendente não volta na consulta e não é avisada.
- A rota chama `avisar()` depois do `commit`. Assim nenhum observador recebe um alerta que a transação desfez.
- Um erro em um observador vai para o log. Os outros observadores recebem o aviso e o lote continua gravado.

### 4.4 Padrões já presentes no código

Além dos três padrões acima, o backend já segue alguns padrões de arquitetura:

- **Service Layer:** as regras de negócio ficam nos `service.py` (diagrama da seção 2). As rotas só convertem a requisição e a resposta.
- **Injeção de dependência:** a sessão do banco (`get_sessao`) e o gateway autenticado (`gateway_autenticado`) chegam nas rotas pelo `Depends` do FastAPI. Nos testes, a sessão é trocada pela de um banco criado só para o teste.
- **Unit of Work:** a `Session` do SQLAlchemy junta todas as mudanças de uma requisição e grava tudo de uma vez no `commit`, que é feito pela rota. Se algo falhar no meio de um lote, nada fica gravado pela metade.
