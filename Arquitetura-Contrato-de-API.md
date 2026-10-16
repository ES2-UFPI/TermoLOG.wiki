# Contrato de API

Esta página define como o backend conversa com os outros dois lados do sistema:

1. **Gateway ↔ backend**, por MQTT, através do broker Mosquitto na sede.
2. **Dashboard ↔ backend**, por HTTPS, com uma API REST no FastAPI.

O contrato existe para que firmware, backend e frontend possam ser desenvolvidos em paralelo ([#28](https://github.com/ES2-UFPI/TermoLOG/issues/28)). Qualquer mudança nele deve ser combinada com quem implementa os lados afetados.

## Convenções gerais

- Todo payload é JSON em UTF-8.
- Datas e horas seguem a ISO 8601 com fuso, por exemplo `2026-10-16T14:30:00-03:00`. O backend grava em UTC. O gateway precisa sincronizar o relógio por NTP antes de enviar leituras.
- Temperatura em °C e umidade em % de umidade relativa, os dois como número decimal.
- IDs de sala, sensor, gateway, alerta e usuário são inteiros gerados pelo backend.
- Os erros da API REST usam o formato padrão do FastAPI: `{ "detail": "mensagem" }`. Nos erros de validação (422), o `detail` é a lista de campos inválidos.

---

## 1. Gateway ↔ backend (MQTT)

```mermaid
sequenceDiagram
    participant G as Gateway (nó central)
    participant B as Broker (Mosquitto)
    participant A as Backend
    G->>B: CONNECT (TLS, usuário = gateway_id, senha = chave de API)
    B-->>G: CONNACK
    G->>B: SUBSCRIBE termolog/{id}/config e termolog/{id}/leituras/ack
    B-->>G: config retida (última versão)
    G->>B: PUBLISH termolog/{id}/leituras (lote)
    B->>A: lote
    A->>A: valida e grava
    A->>B: PUBLISH termolog/{id}/leituras/ack
    B-->>G: ack
    G->>G: remove o lote da fila
```

### 1.1 Conexão

- Broker Mosquitto na sede, porta **8883**, com TLS.
- **O gateway abre a conexão** e a mantém aberta (keep alive de 60 s). Como a conexão sai da filial, ela atravessa o NAT do roteador. Por ela o backend também consegue mandar mensagens ao gateway.
- `client_id`: `gateway-{gateway_id}`.
- Usuário: o `gateway_id`. Senha: a chave de API gerada no cadastro do gateway ([`POST /gateways`](#post-gateways--admin), US27).
- **Will (LWT):** tópico `termolog/{gateway_id}/status`, payload `{ "online": false }`, QoS 1, retida. Logo depois de conectar, o gateway publica `{ "online": true }` no mesmo tópico, também retida.

**Falhas de autenticação:**

| Situação | Equivalente HTTP | O que o broker faz | O que o gateway faz |
|---|---|---|---|
| Chave ausente, inválida ou revogada | 401 | Recusa o CONNECT (CONNACK com erro de credencial) | Não tenta de novo em loop: espera com backoff (ex. 1, 2, 4… até 5 min), mantém a fila e sinaliza o erro (LED ou log) |
| Publicar ou assinar tópico de outro gateway | 403 | A ACL nega a operação | Erro de firmware: registra no log |

A ACL do broker só deixa cada gateway publicar e assinar tópicos com o **seu próprio** `gateway_id`. Por isso o backend pega o `gateway_id` do tópico, e não do payload.

### 1.2 Tópicos

| Tópico | Quem publica | Quem assina | QoS | Retida | Uso |
|---|---|---|---|---|---|
| `termolog/{gateway_id}/leituras` | gateway | backend | 1 | não | Lote de leituras ([1.3](#13-envio-de-leituras)) |
| `termolog/{gateway_id}/leituras/ack` | backend | gateway | 1 | não | Confirmação do lote ([1.4](#14-confirmação-do-lote-ack)) |
| `termolog/{gateway_id}/config` | backend | gateway | 1 | **sim** | Configuração dos sensores ([1.5](#15-configuração)) |
| `termolog/{gateway_id}/status` | gateway (e o LWT) | backend | 1 | **sim** | Gateway online ou offline ([1.6](#16-status-do-gateway)) |

O backend assina `termolog/+/leituras` e `termolog/+/status`.

### 1.3 Envio de leituras

O gateway publica em `termolog/{gateway_id}/leituras`:

```json
{
  "lote_id": "3f0c6d1e-8a2b-4c55-9b7e-2d1f0a9c4e11",
  "leituras": [
    { "sensor_id": 12, "temperatura": 4.3, "umidade": 61.0, "data_hora": "2026-10-16T14:30:00-03:00" },
    { "sensor_id": 13, "temperatura": 5.1, "umidade": 58.5, "data_hora": "2026-10-16T14:30:02-03:00" }
  ]
}
```

| Campo | Tipo | Regra |
|---|---|---|
| `lote_id` | string (UUID) | Gerado pelo gateway, um por lote. Um lote reenviado mantém o mesmo `lote_id`. |
| `leituras` | lista | De 1 a 100 itens. |
| `sensor_id` | inteiro | Sensor cadastrado e ativo ([#38](https://github.com/ES2-UFPI/TermoLOG/issues/38)). |
| `temperatura` | número | Entre -40 e 80 (limite físico do DHT22). |
| `umidade` | número | Entre 0 e 100. |
| `data_hora` | string (ISO 8601) | Hora da leitura no nó de borda. Não pode estar mais de 5 min no futuro. |

**Regras do envio:**

- O gateway só tira o lote da fila quando recebe o ack com o mesmo `lote_id` ([#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)). Se o ack não chegar em 30 s, ele reenvia o mesmo lote.
- O backend é **idempotente**. O QoS 1 pode entregar a mesma mensagem duas vezes e o gateway pode reenviar o lote, então um `lote_id` já processado não é gravado de novo: o backend só republica o ack que já tinha dado.
- A validação é **por item**. Um item inválido não derruba o lote: os itens válidos são gravados e os inválidos voltam no ack.

### 1.4 Confirmação do lote (ack)

O backend publica em `termolog/{gateway_id}/leituras/ack`.

**Lote processado** (todos os itens aceitos ou parte deles):

```json
{
  "lote_id": "3f0c6d1e-8a2b-4c55-9b7e-2d1f0a9c4e11",
  "aceitas": 2,
  "rejeitadas": []
}
```

**Lote malformado** (JSON inválido, sem `lote_id` ou com `leituras` vazia):

```json
{
  "lote_id": "3f0c6d1e-8a2b-4c55-9b7e-2d1f0a9c4e11",
  "erro": "payload_invalido",
  "detalhe": "campo 'leituras' ausente"
}
```

Se não der para ler o `lote_id`, ele vem como `null`.

| Campo | Significado |
|---|---|
| `aceitas` | Quantas leituras foram gravadas. |
| `rejeitadas[].indice` | Posição do item no array `leituras` (começa em 0). |
| `rejeitadas[].sensor_id` | Sensor do item recusado. |
| `rejeitadas[].motivo` | `sensor_nao_cadastrado`, `sensor_inativo`, `valor_fora_do_limite` ou `data_hora_invalida`. |

**O que o gateway faz com o ack:** remove o lote inteiro da fila, inclusive as rejeitadas, porque reenviar não muda o resultado, e registra as rejeitadas no log. No caso de `payload_invalido`, o gateway descarta o lote e registra o erro, porque o problema está no firmware.

**Exemplo de lote com itens inválidos:**

```json
{
  "lote_id": "9b1e2c3d-0000-4a1b-8c2d-123456789abc",
  "leituras": [
    { "sensor_id": 12, "temperatura": 4.3, "umidade": 61.0, "data_hora": "2026-10-16T14:30:00-03:00" },
    { "sensor_id": 99, "temperatura": 4.0, "umidade": 60.0, "data_hora": "2026-10-16T14:30:00-03:00" },
    { "sensor_id": 13, "temperatura": 5.1, "umidade": 140.0, "data_hora": "2026-10-16T14:30:00-03:00" }
  ]
}
```

Ack correspondente:

```json
{
  "lote_id": "9b1e2c3d-0000-4a1b-8c2d-123456789abc",
  "aceitas": 1,
  "rejeitadas": [
    { "indice": 1, "sensor_id": 99, "motivo": "sensor_nao_cadastrado" },
    { "indice": 2, "sensor_id": 13, "motivo": "valor_fora_do_limite" }
  ]
}
```

### 1.5 Configuração

O backend publica em `termolog/{gateway_id}/config` sempre que um administrador muda a faixa ou a frequência de uma sala, ou cadastra ou desativa um sensor daquele gateway. A mensagem é **retida**: quando o gateway reinicia e assina o tópico, recebe na hora a última configuração, sem precisar pedir.

```json
{
  "versao": 7,
  "sensores": [
    {
      "sensor_id": 12,
      "intervalo_leitura_s": 300,
      "faixa": { "temperatura_min": 2.0, "temperatura_max": 8.0, "umidade_min": 40.0, "umidade_max": 70.0 }
    }
  ]
}
```

- `versao` só aumenta. O gateway ignora uma configuração com versão igual ou menor que a que já aplicou.
- O gateway repassa a cada nó de borda, por LoRa, o intervalo de leitura (US03) e a faixa, usada no alarme local (US21).
- Um sensor que sai da lista foi desativado. O gateway deixa de repassar configuração para ele.

### 1.6 Status do gateway

`termolog/{gateway_id}/status` traz `{ "online": true }` ou `{ "online": false }`. O `false` é publicado pelo próprio broker quando a conexão cai (LWT). O backend usa esse status para mostrar o gateway offline no painel e para o alerta de queda de energia (US07).

---

## 2. Dashboard ↔ backend (REST)

### 2.1 Autenticação e perfis

- Depois do login, o dashboard manda o token em todas as requisições: `Authorization: Bearer <token>`.
- A sessão expira após **30 minutos sem requisições** (US27). Depois disso qualquer rota responde 401 e o dashboard volta para a tela de login.
- Perfis (US24): `administrador` e `visualizador`. As rotas marcadas como **Admin** respondem 403 para o visualizador, e a tentativa fica registrada.

**Erros comuns a todas as rotas** (não se repetem abaixo):

| Código | Quando |
|---|---|
| 401 | `{ "detail": "não autenticado" }`. Sem token, token inválido ou sessão expirada. |
| 403 | `{ "detail": "permissão insuficiente" }`. Perfil sem acesso à rota. |
| 404 | `{ "detail": "<recurso> não encontrado" }`. ID do path não existe. |
| 422 | Erro de validação do FastAPI, com a lista de campos inválidos. |

**Objeto `faixa`** (usado em salas, status e configuração):

```json
{ "temperatura_min": 2.0, "temperatura_max": 8.0, "umidade_min": 40.0, "umidade_max": 70.0 }
```

O mínimo tem que ser menor que o máximo. Se não for, a resposta é 422.

### 2.2 Sessão

### POST `/auth/login` · Público
Inicia a sessão com e-mail e senha (US27).
- **Req:** `{ "email", "senha" }`
- **200:** `{ "token", "expira_em", "usuario": { "id", "nome", "email", "perfil" } }`
- **401:** `{ "detail": "e-mail ou senha inválidos" }`. A mensagem é a mesma para e-mail inexistente e senha errada.

### POST `/auth/logout` · Logado
Encerra a sessão atual. O token deixa de valer.
- **204:** sem corpo.

### GET `/auth/me` · Logado
Retorna o usuário da sessão. O dashboard usa para decidir o que mostrar conforme o perfil.
- **200:** `{ "id", "nome", "email", "perfil" }`

### 2.3 Painel

### GET `/salas/status` · Logado
Situação atual de todas as salas em uma chamada ([#45](https://github.com/ES2-UFPI/TermoLOG/issues/45)). O dashboard chama essa rota a cada 30 s para atualizar os cards sem recarregar a página ([#48](https://github.com/ES2-UFPI/TermoLOG/issues/48)).
- **200:**
```json
[
  {
    "sala_id": 1,
    "nome": "Câmara fria 1",
    "faixa": { "temperatura_min": 2.0, "temperatura_max": 8.0, "umidade_min": 40.0, "umidade_max": 70.0 },
    "intervalo_leitura_s": 300,
    "status": "fora_da_faixa",
    "leituras": [
      { "sensor_id": 12, "temperatura": 9.1, "umidade": 61.0, "data_hora": "2026-10-16T14:30:00-03:00" }
    ]
  }
]
```
`status` pode ser `ok`, `fora_da_faixa` ou `sem_leitura`. `leituras` traz a última leitura de cada sensor ativo da sala. Uma sala sem leitura vem com a lista vazia.

### 2.4 Salas

### GET `/salas` · Logado
Lista as salas.
- **200:** `[{ "id", "nome", "descricao", "intervalo_leitura_s", "faixa" }]`

### GET `/salas/{id}` · Logado
Detalhe de uma sala com os sensores dela.
- **200:** `{ "id", "nome", "descricao", "intervalo_leitura_s", "faixa", "sensores": [{ "id", "gateway_id", "ativo", "data_cadastro" }] }`

### POST `/salas` · Admin
Cadastra uma sala ([#37](https://github.com/ES2-UFPI/TermoLOG/issues/37)).
- **Req:** `{ "nome", "descricao"?, "intervalo_leitura_s", "faixa" }`
- **201:** a sala criada, no mesmo formato de `GET /salas/{id}`.

### PATCH `/salas/{id}` · Admin
Altera nome, descrição, frequência de leitura ou faixa da sala ([#41](https://github.com/ES2-UFPI/TermoLOG/issues/41), US03). Só os campos enviados mudam.
- **Req:** qualquer subconjunto de `{ "nome", "descricao", "intervalo_leitura_s", "faixa" }`
- **200:** a sala atualizada.
- Se a faixa ou o intervalo mudar, o backend publica uma nova configuração para os gateways da sala ([1.5](#15-configuração)).

### 2.5 Sensores

### POST `/salas/{id}/sensores` · Admin
Cadastra um sensor na sala. O ID é gerado pelo backend e nunca é reaproveitado ([#36](https://github.com/ES2-UFPI/TermoLOG/issues/36)).
- **Req:** `{ "gateway_id" }`
- **201:** `{ "id", "sala_id", "sala_nome", "gateway_id", "ativo", "data_cadastro" }`

### POST `/sensores/{id}/desativar` · Admin
Desativa o sensor. Não existe exclusão: o sensor desativado mantém o ID e o histórico ([#36](https://github.com/ES2-UFPI/TermoLOG/issues/36)). Chamar de novo num sensor já inativo não muda nada.
- **200:** o sensor com `"ativo": false`.

### GET `/sensores/{id}/leituras` · Logado
Histórico de leituras de um sensor, em ordem cronológica ([#39](https://github.com/ES2-UFPI/TermoLOG/issues/39)).
- **Query:** `inicio` e `fim` (ISO 8601, opcionais), `pagina` (padrão 1), `tamanho` (padrão 100, máximo 1000).
- **200:** `{ "sensor_id", "sala_nome", "total", "pagina", "itens": [{ "temperatura", "umidade", "data_hora" }] }`

### 2.6 Gateways

### GET `/gateways` · Admin
Lista os gateways e se estão conectados ([1.6](#16-status-do-gateway)).
- **200:** `[{ "id", "nome", "online", "ultimo_contato" }]`

### POST `/gateways` · Admin
Cadastra um gateway e gera a chave de API que ele usa como senha no broker ([1.1](#11-conexão)).
- **Req:** `{ "nome" }`
- **201:** `{ "id", "nome", "chave_api" }`. A `chave_api` aparece **só nesta resposta**, porque o backend guarda apenas o hash dela. Ela tem que ser gravada no firmware do gateway.

### 2.7 Alertas

Um alerta passa por `pendente` → `reconhecido` → `encerrado`. Depois de encerrado ele não muda mais (US25).

### GET `/alertas` · Logado
Lista os alertas, com os mais recentes primeiro. Pendentes e reconhecidos aparecem separados no painel filtrando por `status` (US12).
- **Query:** `status` (`pendente`, `reconhecido` ou `encerrado`, opcional), `sala_id` (opcional).
- **200:**
```json
[
  {
    "id": 31,
    "sala_id": 1,
    "sala_nome": "Câmara fria 1",
    "sensor_id": 12,
    "tipo": "fora_da_faixa",
    "status": "reconhecido",
    "aberto_em": "2026-10-16T14:30:05-03:00",
    "leitura": { "temperatura": 9.1, "umidade": 61.0, "data_hora": "2026-10-16T14:30:00-03:00" },
    "reconhecido_por": { "id": 3, "nome": "Ana" },
    "reconhecido_em": "2026-10-16T14:35:10-03:00",
    "acao_corretiva": null,
    "encerrado_em": null
  }
]
```
`tipo` pode ser `fora_da_faixa` ou `sem_leitura`. Num alerta `sem_leitura`, o campo `leitura` vem `null`.

### POST `/alertas/{id}/reconhecer` · Logado
Marca o alerta como visto (US12). Quem reconheceu e quando saem da sessão, nunca do corpo da requisição.
- **200:** o alerta atualizado.
- **409:** `{ "detail": "alerta não está pendente" }`

### POST `/alertas/{id}/encerrar` · Logado
Registra a ação corretiva e encerra o alerta (US26).
- **Req:** `{ "acao_corretiva" }` (obrigatório, não pode ser vazio)
- **200:** o alerta encerrado.
- **409:** `{ "detail": "alerta precisa estar reconhecido" }` ou `{ "detail": "alerta já encerrado" }`

### 2.8 Relatórios

### GET `/relatorios/leituras` · Logado
Relatório de leituras de uma sala num período, para a vigilância sanitária (US10, US15).
- **Query:** `sala_id`, `inicio`, `fim`, `formato` (`pdf`, `xlsx` ou `csv`).
- **200:** o arquivo, com `Content-Type` do formato e `Content-Disposition: attachment`.

### GET `/relatorios/alertas` · Logado
Relatório dos alertas e das ações corretivas de uma sala num período (US26).
- **Query e 200:** iguais aos de `/relatorios/leituras`.

---

## Fora deste contrato por enquanto

- Nenhuma rota altera ou exclui leituras ou alertas encerrados ([#54](https://github.com/ES2-UFPI/TermoLOG/issues/54), US25). Isso é proposital.
- Cadastro de usuários, canais de notificação e plantão (US17, US20, US24) e calibração dos sensores (US18) entram aqui quando forem planejados.
