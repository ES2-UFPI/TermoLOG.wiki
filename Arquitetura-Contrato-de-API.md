# Contrato de API

Esta página define como o backend conversa com os outros dois lados do sistema, sempre por HTTPS com uma API REST no FastAPI:

1. **Gateway (nó central) ↔ backend**: envio das leituras e retorno de configuração e comandos.
2. **Dashboard ↔ backend**: tudo o que o painel web mostra e altera.

O contrato existe para que firmware, backend e frontend possam ser desenvolvidos em paralelo ([#28](https://github.com/ES2-UFPI/TermoLOG/issues/28)). Qualquer mudança nele deve ser combinada com quem implementa os lados afetados.

## Convenções gerais

- Todo payload é JSON em UTF-8.
- Datas e horas seguem a ISO 8601 com fuso, por exemplo `2026-10-16T14:30:00-03:00`. O backend grava e **responde em UTC** (`2026-10-16T17:30:00Z`); quem exibe converte para o fuso local. O gateway precisa sincronizar o relógio por NTP antes de enviar leituras.
- Temperatura em °C e umidade em % de umidade relativa, os dois como número decimal.
- IDs de sala, sensor, gateway, comando, alerta e usuário são inteiros gerados pelo backend.
- Os erros usam o formato padrão do FastAPI: `{ "detail": "mensagem" }`. Nos erros de validação (422), o `detail` é a lista de campos inválidos.
- **Sprint I:** as marcações **Logado** e **Admin** ainda não são exigidas pelo backend. O login entra com a [#55](https://github.com/ES2-UFPI/TermoLOG/issues/55) na Sprint II. Campos ligados a histórias fora da sprint, como `intervalo_leitura_s` (US03), podem vir `null` até a história ser feita.

---

## 1. Gateway ↔ backend

O gateway fica atrás do NAT da filial, sem IP público, então **o backend nunca chama o gateway**. Toda conversa começa com o gateway enviando um lote, e tudo o que o backend precisa mandar de volta (confirmação, configuração nova e comandos) vai **na resposta** desse envio.

```mermaid
sequenceDiagram
    participant N as Nó de borda
    participant G as Gateway (nó central)
    participant A as Backend
    N->>G: leitura (LoRa)
    G->>G: guarda na fila
    G->>A: POST /gateways/{id}/leituras (lote)
    A-->>G: 201 (ack + config nova + comandos)
    G->>G: tira o lote da fila e guarda os comandos por sensor
    N->>G: próxima leitura (LoRa)
    G-->>N: ack + comando pendente, na janela de recepção do nó
    N->>N: executa (ex. apita) e volta ao deep sleep
```

### 1.1 Autenticação

O gateway manda em todas as requisições a chave de API gerada no cadastro dele ([`POST /gateways`](#post-gateways--admin), US27):

```
Authorization: Bearer <chave_api>
```

| Código | Quando | O que o gateway faz |
|---|---|---|
| 401 | `{ "detail": "credencial inválida" }`. Chave ausente, inválida ou revogada. | Não reenvia em loop: espera com backoff (ex. 1, 2, 4… até 5 min), mantém a fila e sinaliza o erro (LED ou log). |
| 403 | `{ "detail": "credencial não pertence a este gateway" }`. A chave é válida, mas o `{id}` da URL é de outro gateway. | Erro de configuração do firmware: registra no log e mantém a fila. |

O backend confere a chave e o `{id}` antes de validar os campos do lote: com credencial errada, um lote com campo faltando ou inválido responde 401/403. A exceção é um corpo que nem é JSON válido, que responde **422** mesmo com a chave errada, porque o corpo é lido antes da autenticação. O JSON é gerado pelo firmware, então JSON quebrado é defeito dele ([#90](https://github.com/ES2-UFPI/TermoLOG/issues/90)).


### POST `/gateways/{id}/leituras` · Gateway

Registra um lote de leituras que o gateway recebeu dos seus nós ([#30](https://github.com/ES2-UFPI/TermoLOG/issues/30)).

- **Req:**
```json
{
  "lote_id": "3f0c6d1e-8a2b-4c55-9b7e-2d1f0a9c4e11",
  "versao_config": 7,
  "comandos_concluidos": [4],
  "leituras": [
    { "sensor_id": 12, "temperatura": 4.3, "umidade": 61.0, "data_hora": "2026-10-16T14:30:00-03:00" },
    { "sensor_id": 13, "temperatura": 5.1, "umidade": 58.5, "data_hora": "2026-10-16T14:30:02-03:00" }
  ]
}
```

| Campo | Tipo | Regra |
|---|---|---|
| `lote_id` | string (UUID) | Gerado pelo gateway, um por lote. Um lote reenviado mantém o mesmo `lote_id`. |
| `versao_config` | inteiro | Versão da configuração que o gateway já aplicou. Depois de ligar, manda `0`. |
| `comandos_concluidos` | lista de inteiros | IDs dos comandos já entregues aos nós desde o último envio ([1.3](#13-comandos-do-servidor-para-o-nó)). Pode ser vazia. |
| `leituras` | lista | De 0 a 100 itens. Lista vazia é um **heartbeat** ([1.2](#12-regras-do-envio)). |
| `sensor_id` | inteiro | Sensor cadastrado, ativo e vinculado a este gateway ([#38](https://github.com/ES2-UFPI/TermoLOG/issues/38)). Sensor de outro gateway é recusado como `sensor_nao_cadastrado`. |
| `temperatura` | número | Entre -40 e 80 (limite físico do DHT22). |
| `umidade` | número | Entre 0 e 100. |
| `data_hora` | string (ISO 8601) | Hora da leitura no nó de borda, com fuso. Sem fuso ou mais de 5 min no futuro, o item é recusado como `data_hora_invalida`. |

- **201:**
```json
{
  "lote_id": "3f0c6d1e-8a2b-4c55-9b7e-2d1f0a9c4e11",
  "aceitas": 2,
  "rejeitadas": [],
  "config": null,
  "comandos": [
    { "id": 5, "sensor_id": 12, "tipo": "apitar", "duracao_s": 10, "expira_em": "2026-10-16T15:30:00-03:00" }
  ]
}
```

| Campo | Significado |
|---|---|
| `aceitas` | Quantas leituras foram gravadas. |
| `rejeitadas[].indice` | Posição do item no array `leituras` (começa em 0). |
| `rejeitadas[].sensor_id` | Sensor do item recusado. |
| `rejeitadas[].motivo` | `sensor_nao_cadastrado`, `sensor_inativo`, `valor_fora_do_limite` ou `data_hora_invalida`. Se o item tiver mais de um problema, vale o primeiro nessa ordem. |
| `config` | Configuração completa dos sensores do gateway, só quando `versao_config` está desatualizada. Se não, `null` ([1.4](#14-configuração)). |
| `comandos` | Comandos pendentes para os nós desse gateway. Lista vazia se não houver. |

- **422:** lote malformado (JSON inválido, sem `lote_id` ou com mais de 100 leituras). JSON inválido responde 422 antes de a chave ser conferida ([1.1](#11-autenticação)). O gateway descarta o lote e registra o erro no log, porque reenviar não resolve: o problema está no firmware.
- **401 / 403:** ver [1.1](#11-autenticação).

### 1.2 Regras do envio

- **Fila:** o gateway só tira o lote da fila quando recebe o 201 ([#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)). Sem resposta (internet fora, timeout de 30 s, erro 5xx), reenvia o mesmo lote com o mesmo `lote_id` quando a conexão voltar.
- **Idempotência:** um `lote_id` já processado não é gravado de novo. O backend devolve o mesmo resultado da primeira vez. Isso cobre o caso em que o lote chegou, mas a resposta se perdeu no caminho.
- **Sensor desativado:** vale o estado do sensor quando o lote chega. Leituras que estavam na fila do gateway e chegam depois da desativação são recusadas como `sensor_inativo`, mesmo que tenham sido medidas antes. Guardar a data da desativação para aceitar essas leituras fica para depois.
- **Validação por item:** um item inválido não derruba o lote. Os válidos são gravados e os inválidos voltam em `rejeitadas`. O gateway tira o lote inteiro da fila, inclusive as rejeitadas, porque reenviar não muda o resultado, e registra as rejeitadas no log.
- **Heartbeat:** se a fila ficar vazia por 60 s, o gateway envia um lote com `leituras: []`. É assim que ele recebe configuração e comandos mesmo sem leituras novas, e é por esse contato que o backend sabe que o gateway está online ([`GET /gateways`](#get-gateways--admin)).

### 1.3 Comandos do servidor para o nó

Um comando (por exemplo, apitar o buzzer de um nó) faz dois saltos, e nos dois quem recebe nunca é chamado diretamente:

1. **Backend → gateway:** o comando fica pendente no backend até o próximo envio do gateway e vai no campo `comandos` da resposta. Atraso máximo: o intervalo de envio do gateway (60 s no pior caso, por causa do heartbeat).
2. **Gateway → nó:** o nó passa a maior parte do tempo em deep sleep, com o rádio desligado. O gateway guarda o comando numa fila por `sensor_id` e só o entrega quando aquele nó acorda e envia a próxima leitura. O nó deixa o rádio ouvindo por cerca de 1 s depois de cada envio, e o gateway responde nessa janela com o ack da leitura e o comando. Atraso máximo: o intervalo de leitura do nó.

Depois de entregar o comando ao nó, o gateway informa o `id` em `comandos_concluidos` no próximo lote. Até isso acontecer, o backend continua mandando o mesmo comando, e o gateway ignora um `id` que já tem na fila. Um comando que passa do `expira_em` sem ser entregue é descartado pelo gateway e pelo backend.

| Tipo | Campos | Efeito no nó |
|---|---|---|
| `apitar` | `duracao_s` | Liga o buzzer pelo tempo indicado. |

O alarme por leitura fora da faixa **não** depende de comando: o nó compara cada leitura com a faixa que recebeu na configuração e apita sozinho (US21).

### 1.4 Configuração

Sempre que um administrador muda a faixa ou a frequência de uma sala, ou cadastra ou desativa um sensor, a versão da configuração dos gateways afetados aumenta. Na próxima resposta a esses gateways, o campo `config` vem preenchido:

```json
{
  "versao": 8,
  "sensores": [
    {
      "sensor_id": 12,
      "intervalo_leitura_s": 300,
      "faixa": { "temperatura_min": 2.0, "temperatura_max": 8.0, "umidade_min": 40.0, "umidade_max": 70.0 }
    }
  ]
}
```

- A configuração vem sempre completa, não só o que mudou. O gateway substitui a anterior e passa a mandar `versao_config: 8`.
- Depois de reiniciar, o gateway manda `versao_config: 0` e recebe a configuração completa no primeiro envio.
- O gateway repassa a cada nó, por LoRa e na mesma janela de recepção dos comandos, o intervalo de leitura (US03) e a faixa usada no alarme local (US21).
- Um sensor que sai da lista foi desativado. O gateway deixa de repassar configuração para ele.

### 1.5 Exemplo de lote com itens inválidos

```json
{
  "lote_id": "9b1e2c3d-0000-4a1b-8c2d-123456789abc",
  "versao_config": 8,
  "comandos_concluidos": [],
  "leituras": [
    { "sensor_id": 12, "temperatura": 4.3, "umidade": 61.0, "data_hora": "2026-10-16T14:30:00-03:00" },
    { "sensor_id": 99, "temperatura": 4.0, "umidade": 60.0, "data_hora": "2026-10-16T14:30:00-03:00" },
    { "sensor_id": 13, "temperatura": 5.1, "umidade": 140.0, "data_hora": "2026-10-16T14:30:00-03:00" }
  ]
}
```

Resposta **201**:

```json
{
  "lote_id": "9b1e2c3d-0000-4a1b-8c2d-123456789abc",
  "aceitas": 1,
  "rejeitadas": [
    { "indice": 1, "sensor_id": 99, "motivo": "sensor_nao_cadastrado" },
    { "indice": 2, "sensor_id": 13, "motivo": "valor_fora_do_limite" }
  ],
  "config": null,
  "comandos": []
}
```

---

## 2. Dashboard ↔ backend

### 2.1 Autenticação e perfis

- Depois do login, o dashboard manda o token em todas as requisições: `Authorization: Bearer <token>`.
- A sessão expira após **30 minutos sem requisições** (US27). Depois disso qualquer rota responde 401 e o dashboard volta para a tela de login. A busca automática do painel a cada 30 s conta como requisição, então, com a aba aberta, quem encerra a sessão é o próprio dashboard: após 30 minutos sem clique nem tecla, a próxima ação chama `POST /auth/logout` e volta para a tela de login.
- Perfis (US24): `administrador` e `visualizador`. As rotas marcadas como **Admin** respondem 403 para o visualizador, e a tentativa fica registrada.
- **Registro dos acessos negados** ([#98](https://github.com/ES2-UFPI/TermoLOG/issues/98)): cada 403 de rota Admin grava, antes da resposta, o usuário, o método, o caminho pedido (com os ids, sem a query string, cortado em 2048 caracteres) e a data e hora. A gravação não é desfeita pela requisição recusada e, se falhar, a resposta é 500 em vez de 403. O banco recusa alterar ou apagar esses registros (`UPDATE`, `DELETE` e `TRUNCATE`), como nas leituras e nos alertas, e por isso um usuário com registro não pode ser excluído. Não há rota de consulta por enquanto: se for preciso, ela entra neste contrato.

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

- Cada limite é opcional: `null` quer dizer **sem limite daquele lado**. Assim a sala pode ter faixa completa, só máximo (ex.: câmara fria `{ "temperatura_min": null, "temperatura_max": 8.0, ... }`), só mínimo ou só umidade ([PR #67](https://github.com/ES2-UFPI/TermoLOG/pull/67)).
- Quando os dois limites de uma grandeza estão preenchidos, o mínimo tem que ser menor que o máximo. Se não for, a resposta é 422.
- Uma leitura está **dentro da faixa** quando a temperatura e a umidade respeitam os limites preenchidos. Valor igual ao limite conta como dentro, e uma sala sem nenhum limite nunca tem leitura fora ([#42](https://github.com/ES2-UFPI/TermoLOG/issues/42)).

### 2.2 Sessão

### POST `/auth/login` · Público
Inicia a sessão com e-mail e senha (US27).
- **Req:** `{ "email", "senha" }`
- **200:** `{ "token", "expira_em", "usuario": { "id", "nome", "email", "perfil" } }`
- **401:** `{ "detail": "e-mail ou senha inválidos" }`. A mensagem é a mesma para e-mail inexistente e senha errada.
- **429:** `{ "detail": "muitas tentativas, tente mais tarde" }`, com o cabeçalho `Retry-After` (segundos até poder tentar de novo). Vem depois de 5 logins errados no mesmo e-mail ou 20 vindos do mesmo IP em 15 minutos ([#173](https://github.com/ES2-UFPI/TermoLOG/issues/173)). O limite conta por IP de quem conecta; atrás de um proxy reverso, o IP real vem do `X-Forwarded-For`, se o proxy estiver em `FORWARDED_ALLOW_IPS` (README). Enquanto durar, nem a senha certa entra, e a resposta é a mesma para e-mail cadastrado ou não. As tentativas recusadas com 429 não contam como erro. Um login certo zera a contagem daquele e-mail. O painel mostra o `detail` e não precisa tratar o 429 de outro jeito.

### POST `/auth/logout` · Logado
Encerra a sessão atual. O token deixa de valer.
- **204:** sem corpo.

### GET `/auth/me` · Logado
Retorna o usuário da sessão. O dashboard usa para decidir o que mostrar conforme o perfil.
- **200:** `{ "id", "nome", "email", "perfil" }`

### GET `/auth/me/canais` · Logado
Canais por onde o usuário da sessão recebe os alertas (US17, [#114](https://github.com/ES2-UFPI/TermoLOG/issues/114)). Não há rota para ver ou alterar os canais de outro usuário.
- **200:** a lista na ordem do último `PUT`; vazia se o usuário não escolheu nenhum canal.
```json
[
  { "tipo": "email", "destino": "ana@exemplo.com", "ativo": true },
  { "tipo": "telegram", "destino": "-1001234567890", "ativo": true },
  {
    "tipo": "push",
    "destino": {
      "endpoint": "https://fcm.googleapis.com/fcm/send/abc123",
      "keys": { "p256dh": "BNcRdre...", "auth": "tBHItJI5svbpez7KI4CCXg" }
    },
    "ativo": false
  }
]
```

### PUT `/auth/me/canais` · Logado
Substitui a lista inteira de canais do usuário da sessão. Lista vazia remove todos.
- **Req:** a lista no formato acima, com até 10 canais. `ativo` é opcional (padrão `true`); um canal com `ativo: false` fica guardado, mas não recebe alertas. Vários canais podem estar ativos ao mesmo tempo.
- **200:** a lista salva, já normalizada, no formato do `GET`.
- **422:** destino inválido para o tipo, tipo desconhecido, canal repetido ou mais de 10 canais. Os canais anteriores não mudam.

| `tipo` | `destino` | Regra |
|---|---|---|
| `email` | texto | Endereço de e-mail válido. É guardado em minúsculas e sem espaços nas pontas. |
| `telegram` | texto | `chat_id` numérico, diferente de 0; negativo para grupos. O nome público (`@canal`) não é aceito, porque o bot precisa do número. Enviado como texto, não como número. O usuário não precisa descobrir o número: [`POST /auth/me/canais/telegram/vinculo`](#post-authmecanaistelegramvinculo--logado) liga o chat por um link. |
| `push` | objeto | A inscrição que o navegador devolve em `PushSubscription.toJSON()`: `endpoint` em `https` (até 2048 caracteres) e `keys.p256dh` (65 bytes) e `keys.auth` (16 bytes) em base64url. Campos a mais, como `expirationTime`, são ignorados. |

Um canal é repetido quando tem o mesmo `tipo` e o mesmo destino depois de normalizado (no push, o mesmo `endpoint`).


### POST `/auth/me/canais/telegram/vinculo` · Logado
Gera o link que liga um chat do Telegram à conta do usuário da sessão, sem ele precisar saber o `chat_id` (US17, [#116](https://github.com/ES2-UFPI/TermoLOG/issues/116)). O fluxo:

1. O painel chama esta rota e mostra o `link` (ou abre-o).
2. O usuário abre o link no Telegram e toca em **Iniciar**; o Telegram manda `/start <codigo>` ao bot.
3. O backend recebe essa mensagem e cria o canal `telegram` do usuário com o `chat_id`; o bot responde no chat que o vínculo foi feito. Não há rota para isso: o backend busca as mensagens do bot no Telegram (*long polling*, `getUpdates`), então funciona sem URL pública. Depois de alguns segundos, o canal aparece em `GET /auth/me/canais`; o painel pode consultar a lista de tempos em tempos enquanto o link está válido.

- **Req:** sem corpo.
- **201:**
```json
{
  "codigo": "mP3x9Qk2VnT7aB1cD4eF6g",
  "link": "https://t.me/termolog_bot?start=mP3x9Qk2VnT7aB1cD4eF6g",
  "expira_em": "2026-11-11T13:10:00Z"
}
```
- **503:** `{ "detail": "Telegram não configurado" }`. O servidor está sem o token do bot (`TELEGRAM_BOT_TOKEN`) ou o Telegram não respondeu à consulta do nome do bot (token inválido, Telegram fora do ar). O nome do bot é descoberto pelo token (`getMe`) e guardado; `TELEGRAM_BOT_USERNAME`, se definido, só serve para forçá-lo. A resposta é a mesma nos dois casos, nenhum código é gerado, e a causa fica no log do servidor. Uma consulta que falhou não é repetida por 30 segundos.

O código vale por **10 minutos** e **uma única vez**. Cada usuário tem no máximo um vínculo pendente: pedir outro invalida o anterior. O código só aparece nesta resposta; o servidor guarda apenas o hash dele. Um `/start` com código inválido (inclusive fora do formato `A-Z a-z 0-9 _ -`, até 64 caracteres), vencido ou já usado não vincula nada, e o bot responde isso no chat; um `/start` sem código explica como gerar o link. Se o chat já é um canal do usuário, ele é reativado (`ativo: true`) em vez de duplicado. Se o usuário já tem 10 canais, o chat não é vinculado e o bot avisa no chat; o código não é gasto, e vale o mesmo link depois que o usuário remover um canal (se ainda estiver dentro dos 10 minutos).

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
    "intervalo_leitura_s": null,
    "status": "fora_da_faixa",
    "conformidade_24h": 87.5,
    "leituras": [
      { "sensor_id": 12, "temperatura": 9.1, "umidade": 61.0, "data_hora": "2026-10-16T17:30:00Z" },
      { "sensor_id": 13, "temperatura": 5.0, "umidade": 60.5, "data_hora": "2026-10-16T17:30:02Z" }
    ]
  }
]
```
- `leituras` traz a última leitura (pela `data_hora`) de **cada sensor ativo** da sala, em ordem de `sensor_id`. Sensor ativo que nunca enviou leitura não aparece. Uma sala sem leitura vem com a lista vazia.
- `status` é calculado sobre essa lista:
  - `sem_leitura`: a lista está vazia;
  - `fora_da_faixa`: pelo menos uma leitura da lista está fora da faixa da sala;
  - `ok`: todas estão dentro da faixa, inclusive quando a sala não tem faixa.
- `conformidade_24h` é o percentual (0 a 100, uma casa decimal) das leituras da sala nas **últimas 24 h** que ficaram dentro da faixa, somando todos os sensores ([#144](https://github.com/ES2-UFPI/TermoLOG/issues/144), US19):
  - a janela vai de 24 h antes até o momento da consulta; leitura com `data_hora` no futuro não entra;
  - vale a classificação gravada com cada leitura, ou seja, a faixa que a sala tinha na hora da medição. Mudar a faixa depois não altera o valor;
  - vem `null` quando a sala não tem leitura nessa janela. Sala sem leitura não conta como conforme (100) nem como não conforme (0).
- `intervalo_leitura_s` vem `null` até a US03.

### GET `/salas/indicadores` · Logado
Resumo do painel: quantas salas estão dentro da faixa agora ([#144](https://github.com/ES2-UFPI/TermoLOG/issues/144), US19).
- **200:**
```json
{ "salas_dentro_da_faixa": 66.7, "salas_ok": 2, "salas_fora_da_faixa": 1, "salas_sem_leitura": 1 }
```
- As contagens usam o mesmo `status` de `GET /salas/status`.
- `salas_dentro_da_faixa` é o percentual (0 a 100, uma casa decimal) de salas `ok` entre as salas com leitura: `salas_ok / (salas_ok + salas_fora_da_faixa)`. Salas `sem_leitura` ficam fora da conta.
- Vem `null` quando nenhuma sala tem leitura.

### 2.4 Salas

### GET `/salas` · Logado
Lista as salas.
- **200:** `[{ "id", "nome", "descricao", "intervalo_leitura_s", "faixa" }]`

### GET `/salas/{id}` · Logado
Detalhe de uma sala com os sensores dela.
- **200:** `{ "id", "nome", "descricao", "intervalo_leitura_s", "faixa", "sensores": [{ "id", "gateway_id", "ativo", "data_cadastro" }] }`

### GET `/salas/{id}/historico` · Logado
Série histórica da sala para o gráfico do painel: temperatura e umidade agregadas em intervalos ([#104](https://github.com/ES2-UFPI/TermoLOG/issues/104), US16). Diferente de `GET /sensores/{id}/leituras` ([#39](https://github.com/ES2-UFPI/TermoLOG/issues/39)), que é por sensor e traz cada leitura, esta é por sala e traz um número limitado de pontos.
- **Query:** `periodo` (`dia`, `semana` ou `mes`; padrão `dia`) e `fim` (ISO 8601, opcional; padrão: agora). A janela termina em `fim`, o que permite ao gráfico voltar para períodos anteriores. Um `fim` sem fuso vale como UTC ([#87](https://github.com/ES2-UFPI/TermoLOG/issues/87)).
- **200:**
```json
{
  "sala_id": 1,
  "nome": "Câmara fria 1",
  "periodo": "dia",
  "intervalo_s": 300,
  "inicio": "2026-10-19T12:10:00Z",
  "fim": "2026-10-20T12:07:00Z",
  "faixa": { "temperatura_min": 2.0, "temperatura_max": 8.0, "umidade_min": 40.0, "umidade_max": 70.0 },
  "pontos": [
    {
      "inicio": "2026-10-20T12:05:00Z",
      "quantidade": 3,
      "temperatura": { "media": 6.0, "min": 4.0, "max": 8.0 },
      "umidade": { "media": 60.0, "min": 50.0, "max": 70.0 }
    }
  ]
}
```
- Cada ponto resume as leituras de **todos os sensores** da sala no intervalo que começa em `inicio`: `media` (duas casas decimais), `min` e `max` da temperatura e da umidade, e a `quantidade` de leituras.
- O tamanho do intervalo depende do período e, com ele, o máximo de pontos:

| `periodo` | Duração | `intervalo_s` | Máximo de pontos |
|---|---|---|---|
| `dia` | até 24 h | 300 (5 min) | 288 |
| `semana` | até 7 dias | 3600 (1 h) | 168 |
| `mes` | até 30 dias | 14400 (4 h) | 180 |

- Os intervalos começam em múltiplos do `intervalo_s` contados a partir de 1970-01-01T00:00:00Z. Por isso o `inicio` da janela e o de cada ponto caem em minuto múltiplo de 5 (`dia`), em hora cheia (`semana`) ou em hora UTC múltipla de 4 (`mes`). A janela vai do `inicio` (o primeiro intervalo inteiro) até `fim`: são exatamente o máximo de pontos, contando para trás a partir do intervalo que contém `fim`. Por isso ela é até um intervalo menor que a duração nominal, e o último intervalo pode estar incompleto.
- **Intervalo sem leitura não vira ponto**: nenhum valor é inventado nem interpolado. O gráfico deve deixar o vão em branco.
- `faixa` é a faixa atual da sala, no mesmo formato de `GET /salas/{id}`, para o gráfico marcar a faixa ideal. Os limites `null` não têm linha.
- Datas sempre em UTC; quem exibe converte para o fuso local.
- **404:** `{ "detail": "sala não encontrada" }`
- **422:** `periodo` fora de `dia`, `semana` e `mes`, `fim` que não é uma data ou `fim` fora do intervalo que o calendário suporta (`{ "detail": "fim fora do intervalo suportado" }`).

### POST `/salas` · Admin
Cadastra uma sala ([#37](https://github.com/ES2-UFPI/TermoLOG/issues/37)).
- **Req:** `{ "nome", "descricao"?, "intervalo_leitura_s"?, "faixa"? }`. Sem `faixa`, a sala fica sem limites. `intervalo_leitura_s` é opcional até a US03.
- **201:** a sala criada, no mesmo formato de `GET /salas/{id}`.

### PATCH `/salas/{id}` · Admin
Altera nome, descrição, frequência de leitura ou faixa da sala ([#41](https://github.com/ES2-UFPI/TermoLOG/issues/41), US03). Só os campos enviados mudam.
- **Req:** qualquer subconjunto de `{ "nome", "descricao", "intervalo_leitura_s", "faixa" }`
- **200:** a sala atualizada.
- Se a faixa ou o intervalo mudar, a versão da configuração dos gateways da sala aumenta e eles recebem a nova no próximo envio ([1.4](#14-configuração)).

### POST `/salas/{id}/climatizacao` · Admin
Envia um comando ao ar-condicionado da sala pelo nó de `sensor_climatizacao_id` (US22, #160). O comando segue pelo gateway e chega ao nó no próximo ciclo de leitura dele (1.3).
- **Req:** `{ "acao": "ligar" }`, `{ "acao": "desligar" }` ou `{ "acao": "ajustar", "temperatura_c": 22 }`. `temperatura_c` é um inteiro de 16 a 30, obrigatório em `ajustar` e recusado nas outras ações.
- **202:** o comando criado, no formato de um item do `GET`, com `"situacao": "pendente"`. O 202 indica que o comando foi aceito, mas ainda não chegou ao nó.
- **404:** `{ "detail": "sala não encontrada" }`
- **409:** `{ "detail": "sensor inativo" }`, quando o sensor de climatização da sala está desativado.
- **422:** `{ "detail": "sala sem sensor de climatização" }`, ou `acao` e `temperatura_c` fora das regras acima.

### GET `/salas/{id}/climatizacao` · Logado
Histórico dos comandos de climatização da sala, do mais recente ao mais antigo.
- **200:** `[{ "id", "sala_id", "sensor_id", "acao", "temperatura_c", "usuario": { "id", "nome" }, "criado_em", "expira_em", "situacao" }]`
- `usuario` é quem enviou o comando. `situacao` é `pendente`, `entregue` ou `expirado` (1.3).
- `sala_id` é a sala do momento do comando. Se o sensor de climatização da sala mudar, os comandos do sensor anterior continuam no histórico, com o `sensor_id` antigo.
- **404:** `{ "detail": "sala não encontrada" }`


### 2.5 Sensores

### GET `/salas/{id}/sensores` · Admin
Devolve a lista de sensores de uma sala, incluindo os desativados.
- **Path:** `id` (int) — ID da sala
- **200:** `[ { "id", "ativo", "data_cadastro", "sala_id", "sala_nome" } ]` (lista vazia se a sala não tem sensores)
- **404:** `{ "detail": "sala não encontrada" }`

### POST `/salas/{id}/sensores` · Admin
Cadastra um sensor na sala. O ID é gerado pelo backend e nunca é reaproveitado ([#36](https://github.com/ES2-UFPI/TermoLOG/issues/36)).
- **Req:** `{ "gateway_id" }`
- **201:** `{ "id", "sala_id", "sala_nome", "gateway_id", "ativo", "data_cadastro" }`
- **404:** `{ "detail": "sala não encontrada" }` ou `{ "detail": "gateway não encontrado" }`

### POST `/sensores/{id}/desativar` · Admin
Desativa o sensor. Não existe exclusão: o sensor desativado mantém o ID e o histórico ([#36](https://github.com/ES2-UFPI/TermoLOG/issues/36)). Chamar de novo num sensor já inativo não muda nada.
- **200:** o sensor com `"ativo": false`.

### POST `/sensores/{id}/comandos` · Admin
Cria um comando para o nó do sensor, por exemplo apitar o buzzer para localizar o aparelho. O comando segue pelo gateway e chega ao nó no próximo ciclo de leitura dele ([1.3](#13-comandos-do-servidor-para-o-nó)).
- **Req:** `{ "tipo": "apitar", "duracao_s": 10 }`
- **202:** `{ "id", "sensor_id", "tipo", "duracao_s", "status": "pendente", "expira_em" }`. O 202 indica que o comando foi aceito, mas ainda não chegou ao nó.
- **409:** `{ "detail": "sensor inativo" }`

### GET `/sensores/{id}/leituras` · Logado
Histórico de leituras de um sensor, em ordem cronológica ([#39](https://github.com/ES2-UFPI/TermoLOG/issues/39)).
- **Query:** `inicio` e `fim` (ISO 8601, opcionais), `pagina` (padrão 1), `tamanho` (padrão 100, máximo 1000).
- `inicio` e `fim` devem vir com fuso. Sem fuso, valem como UTC: `2026-10-16T12:00:00` é o mesmo que `2026-10-16T12:00:00Z` ([#87](https://github.com/ES2-UFPI/TermoLOG/issues/87)).
- **200:** `{ "sensor_id", "sala_nome", "total", "pagina", "itens": [{ "temperatura", "umidade", "data_hora" }] }`
- **422:** `{ "detail": "inicio não pode ser depois de fim" }`

### 2.6 Gateways

### GET `/gateways` · Admin
Lista os gateways. `online` é `true` quando o último envio ou heartbeat ([1.2](#12-regras-do-envio)) foi há menos de 3 minutos.
- **200:** `[{ "id", "nome", "online", "ultimo_contato" }]`

### POST `/gateways` · Admin
Cadastra um gateway e gera a chave de API que ele usa para se autenticar ([1.1](#11-autenticação)).
- **Req:** `{ "nome" }`
- **201:** `{ "id", "nome", "chave_api" }`. A `chave_api` aparece **só nesta resposta**, porque o backend guarda apenas o hash dela. Ela tem que ser gravada no firmware do gateway.

### 2.7 Alertas

Um alerta passa por `pendente` → `reconhecido` → `encerrado`. Depois de encerrado ele não muda mais (US25). Os nomes dos campos são os da tabela `alertas` ([#92](https://github.com/ES2-UFPI/TermoLOG/issues/92)).

O banco também recusa um `UPDATE` feito por fora da API que saia desse fluxo ([#88](https://github.com/ES2-UFPI/TermoLOG/issues/88)). `reconhecido_por` e `reconhecido_em` só são gravados na passagem de `pendente` para `reconhecido`, e `acao_corretiva` e `encerrado_em` só na passagem de `reconhecido` para `encerrado`.

### GET `/alertas` · Logado
Lista os alertas, com os mais recentes primeiro. Pendentes e reconhecidos aparecem separados no painel filtrando por `situacao` (US12).
- **Query:** `situacao` (`pendente`, `reconhecido` ou `encerrado`, opcional), `sala_id` (opcional).
- **200:**
```json
[
  {
    "id": 31,
    "sala_id": 1,
    "sala_nome": "Câmara fria 1",
    "sensor_id": 12,
    "tipo": "temperatura_acima",
    "situacao": "reconhecido",
    "data_hora": "2026-10-16T17:30:05Z",
    "leitura": { "temperatura": 9.1, "umidade": 61.0, "data_hora": "2026-10-16T17:30:00Z" },
    "reconhecido_por": { "id": 3, "nome": "Ana" },
    "reconhecido_em": "2026-10-16T17:35:10Z",
    "acao_corretiva": null,
    "encerrado_em": null
  }
]
```
- `tipo` diz a grandeza e o lado do desvio em relação à faixa da sala: `temperatura_abaixo`, `temperatura_acima`, `umidade_abaixo` ou `umidade_acima`. Uma leitura com temperatura e umidade fora da faixa abre um alerta para cada uma.
- `data_hora` é a hora em que o backend abriu o alerta; a hora da medição é a `data_hora` da `leitura` que o abriu.
- Enquanto um alerta está `pendente`, as leituras seguintes da sala com o mesmo `tipo` não abrem outro.
- `reconhecido_por` vem `null` enquanto o alerta não foi reconhecido.

### POST `/alertas/{id}/reconhecer` · Logado
Marca o alerta como visto (US12). Quem reconheceu e quando saem da sessão, nunca do corpo da requisição.
- **200:** o alerta atualizado, no formato do `GET /alertas`.
- **409:** `{ "detail": "alerta não está pendente" }`, para alerta reconhecido ou encerrado.
- **404:** `{ "detail": "alerta não encontrado" }`
- **422:** `id` fora de 1 a 2.147.483.647.

### POST `/alertas/{id}/encerrar` · Logado
Registra a ação corretiva e encerra o alerta (US26).
- **Req:** `{ "acao_corretiva" }`, obrigatório, com 1 a 2000 caracteres. O backend remove os espaços das pontas antes de gravar, então um texto só com espaços conta como vazio ([#102](https://github.com/ES2-UFPI/TermoLOG/issues/102)).
- `encerrado_em` é a hora do servidor. Do corpo, a rota só lê `acao_corretiva`.
- **200:** o alerta encerrado, no formato do `GET /alertas`.
- **409:** `{ "detail": "alerta precisa estar reconhecido" }` para alerta pendente, ou `{ "detail": "alerta já encerrado" }`.
- **404:** `{ "detail": "alerta não encontrado" }`
- **422:** `acao_corretiva` ausente, vazia ou com mais de 2000 caracteres, ou `id` fora de 1 a 2.147.483.647.

### 2.8 Relatórios

### GET `/relatorios/leituras` · Logado
Relatório de leituras de uma sala num período, para a vigilância sanitária (US10, US15).
- **Query:** `sala_id`, `inicio`, `fim`, `formato` (`pdf`, `xlsx` ou `csv`).
- **200:** o arquivo, com `Content-Type` do formato e `Content-Disposition: attachment`.
- **Cabeçalho do relatório:** nome do estabelecimento (variável de ambiente `ESTABELECIMENTO_NOME`; sem ela, "Não informado"), sala, período, responsável técnico (o usuário logado) e faixa configurada da sala.
- **Tabela:** data e hora no horário de Brasília, temperatura, umidade e ID do sensor, em ordem cronológica. Período sem leituras gera o arquivo com o cabeçalho e a tabela vazia.
- **PDF** ([#107](https://github.com/ES2-UFPI/TermoLOG/issues/107)): A4, com o cabeçalho repetido no topo de todas as páginas e, no rodapé, "Página X de Y" e a hora em que foi gerado. Nenhuma linha da tabela é cortada na quebra de página. Os valores fora da faixa saem em negrito, com a linha em destaque e "(acima)" ou "(abaixo)" ao lado, para continuar legível impresso em preto e branco. A comparação é com a faixa atual da sala, a mesma do cabeçalho: o sistema não guarda a faixa que valia na hora de cada leitura.
- **422:** `inicio` ou `fim` sem fuso, `inicio` depois de `fim`, formato ainda não disponível ou, no PDF, período com mais de 200.000 leituras (`{ "detail": "o período tem N leituras e o PDF aceita até 200.000: escolha um período menor ou baixe em CSV" }`; um mês de uma sala com 4 sensores ainda cabe). Hoje `csv` e `pdf` estão prontos; `xlsx` entra com a [#108](https://github.com/ES2-UFPI/TermoLOG/issues/108).
- **404:** `{ "detail": "sala não encontrada" }`

### GET `/relatorios/alertas` · Logado
Relatório dos alertas e das ações corretivas de uma sala num período (US26).
- **Query e 200:** iguais aos de `/relatorios/leituras`.

---

## Fora deste contrato por enquanto

- Nenhuma rota altera ou exclui leituras ou alertas encerrados ([#54](https://github.com/ES2-UFPI/TermoLOG/issues/54), US25). Isso é proposital.
- Cadastro de usuários e plantão (US20, US24) e calibração dos sensores (US18) entram aqui quando forem planejados.
