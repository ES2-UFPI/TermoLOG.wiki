# Planejamento das Iterações

## Atalhos

- [Como a equipe trabalha](#como-a-equipe-trabalha)
- [Visão geral das iterações](#visão-geral-das-iterações)
- [Sprint I](#sprint-i)
- [Sprint II](#sprint-ii)
- [Sprint III](#sprint-iii)
- [Sprint IV](#sprint-iv)
- [Fora do semestre](#fora-do-semestre)

## Histórico de revisões deste documento

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 04/10/2026 | 1.0 | Criação do planejamento: visão geral das iterações e planejamento da Sprint I | Victor Kauan |

---

## Como a equipe trabalha

- Sprints de duas semanas. No início de cada uma acontece a planning (escolha das histórias e divisão em tarefas); no fim, a review e a retrospectiva, que são registradas nesta página.
- O backlog fica no [GitHub Projects](https://github.com/orgs/ES2-UFPI/projects/118). Cada história de usuário é uma issue (US01 a US26), e as tarefas de cada sprint viram issues ligadas à história.
- Uma branch por tarefa, no formato `tipo/numero-descricao` (ex.: `feat/31-endpoint-leituras`). O merge na `dev` só acontece por Pull Request revisado por outro integrante. A `main` recebe o que foi apresentado na review.
- Commits no padrão Conventional Commits com o número da issue, por exemplo `feat: cria endpoint de ingestão (#31)`.
- Estimativas em pontos na sequência de Fibonacci (1, 2, 3, 5, 8, 13), usando a US04 (3 pontos) como referência.

**Definição de pronto.** Uma tarefa só é considerada concluída quando:

- o código foi revisado e aprovado no Pull Request;
- os testes passam (pytest no backend; `tsc --noEmit` e lint no dashboard);
- a funcionalidade pode ser demonstrada no protótipo ou no Wokwi;
- a wiki foi atualizada, caso a mudança altere rotas, banco ou arquitetura.

### Áreas de responsabilidade

A divisão segue os tutoriais que cada integrante preparou, mas todos passam por mais de uma área ao longo das sprints.

| Integrante | Área principal | Apoio |
|---|---|---|
| Victor Kauan | Dashboard web (React + TypeScript) | integração do dashboard com a API |
| Davi Sousa | Firmware dos nós de borda e do nó central (ESP32) | montagem do protótipo |
| Luanderson Carvalho | Banco de dados (PostgreSQL) e Docker | relatórios e exportação |
| João Pedro | Backend (FastAPI) | implantação e VPN |

---

## Visão geral das iterações

A ordem das sprints foi definida pelas dependências entre as histórias. Sem a leitura chegando ao servidor nada mais funciona, então a Sprint I monta o caminho completo, ainda que simples: sensor, nó central, API, banco e painel. Com os dados entrando, a Sprint II trata do principal valor do sistema, que é avisar quando algo sai da faixa. A Sprint III cuida do que a fiscalização cobra (relatórios, controle de acesso e registros que não podem ser alterados), e a Sprint IV adiciona recursos que deixam a instalação mais confiável.

As datas são uma previsão e podem ser ajustadas conforme o calendário da disciplina.

```mermaid
gantt
    title Iterações do TermoLOG (previsão)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Sprints
    Sprint I - leitura de ponta a ponta    :s1, 2026-10-07, 14d
    Sprint II - alertas e histórico        :s2, after s1, 14d
    Sprint III - relatórios e auditoria    :s3, after s2, 14d
    Sprint IV - confiabilidade e operação  :s4, after s3, 14d
```

| Sprint | Período previsto | Objetivo | Histórias | Pontos | Padrões GoF envolvidos |
|---|---|---|---|---:|---|
| I | 07/10 a 20/10 | Leitura saindo do sensor e chegando ao painel | US01, US04, US09, US11 | 32 | Adapter, Facade, Observer |
| II | 21/10 a 03/11 | Alertas, notificações, comandos e histórico | US03, US12, US16, US17, US21, US26 | 37 | State, Strategy, Command |
| III | 04/11 a 17/11 | Relatórios, acesso e auditoria | US10, US14, US15, US19, US24, US25 | 31 | Template Method, Strategy |
| IV | 18/11 a 01/12 | Confiabilidade e operação | US02, US05, US07, US08, US13, US18, US20 | 35 | Observer, Adapter |

Os padrões citados em cada sprint estão explicados em [Detalhamento dos Módulos](Arquitetura-Detalhamento-dos-Módulos#5-padrões-de-projeto-gof).

---

# Sprint I

**Objetivo:** uma leitura real do DHT22 sai do nó de borda, passa pelo nó central, é gravada no PostgreSQL pela API e aparece no painel, destacada quando estiver fora da faixa da sala.

## Informações da Sprint

| Descrição | Valor |
|---|---|
| Data de início | 07/10/2026 |
| Data de término | 20/10/2026 |
| Duração (prevista) | 14 dias |
| Líder da Sprint | Victor Kauan |
| Total de pontos planejados | 32 |

## Planejamento da Sprint I

| História de Usuário | Atividades planejadas | Pontos | Responsável(is) |
|---|---|---:|---|
| Base do projeto (tarefa técnica) | Criar a estrutura de pastas do backend e do dashboard; `docker-compose.yml` com API e PostgreSQL; configurar o Alembic e a primeira migração; pipeline de CI com pytest e `tsc --noEmit`. | 3 | Luanderson Carvalho, João Pedro |
| [US01](https://github.com/ES2-UFPI/TermoLOG/issues/1) Registro automático de leituras | Firmware do nó de borda: leitura do DHT22 com novas tentativas, interface `Sensor` e envio via BLE; firmware do nó central: receber via BLE, guardar na fila e enviar o lote por HTTPS; endpoint `POST /api/leituras`; tabela `leitura` com data, hora e sensor; aviso de sala sem leitura no painel. | 13 | Davi Sousa, João Pedro, Luanderson Carvalho |
| [US04](https://github.com/ES2-UFPI/TermoLOG/issues/4) ID único por sensor | Tabela `sensor` com código único; cadastro de sensor vinculado à sala; rejeitar leitura de sensor não cadastrado; consulta do histórico pelo código do sensor. | 3 | Luanderson Carvalho, João Pedro |
| [US11](https://github.com/ES2-UFPI/TermoLOG/issues/11) Faixas de referência | Faixa mínima e máxima de temperatura e umidade por sala; rota para alterar a faixa; `VerificadorDeFaixa` como primeiro observador da ingestão; faixa exibida no cartão da sala. | 5 | João Pedro, Victor Kauan |
| [US09](https://github.com/ES2-UFPI/TermoLOG/issues/9) Painel central | Serviço `api.ts`; hook `useSalas` com atualização a cada 10 s; página do painel com cartões de sala (temperatura, umidade e status); destaque por cor das salas fora da faixa. | 8 | Victor Kauan |

Nesta sprint, uma leitura fora da faixa apenas destaca a sala no painel. A abertura do alerta e o envio de notificações ficam para a Sprint II (US12 e US17).

### Riscos

- **Comunicação BLE entre dois ESP32.** É a parte com mais incerteza técnica, e o Wokwi não simula Bluetooth, então ela só pode ser testada nas placas reais. Se travar, o plano B é o nó de borda enviar direto por Wi-Fi para a API, mantendo o mesmo formato de lote, e a parte BLE passa para a Sprint II.
- **Backend e dashboard começando juntos.** Os schemas de `Sala` e `Leitura` serão combinados no primeiro dia da sprint, e o dashboard usa dados mockados até a API ficar pronta.

## Sprint Review

_A preencher no fechamento da sprint._

## Retrospectiva da Sprint

_A preencher no fechamento da sprint._

---

# Sprint II

**Objetivo:** quando uma sala sair da faixa, o sistema abre um alerta, avisa as pessoas certas e aciona o alarme local; o responsável consegue reconhecer o alerta e registrar o que foi feito.

> Planejamento inicial. As atividades e os responsáveis são confirmados na planning da sprint.

| Descrição | Valor |
|---|---|
| Data de início | 21/10/2026 |
| Data de término | 03/11/2026 |
| Líder da Sprint | João Pedro |
| Total de pontos planejados | 37 |

| História de Usuário | Atividades previstas | Pontos | Responsável(is) |
|---|---|---:|---|
| [US12](https://github.com/ES2-UFPI/TermoLOG/issues/12) Reconhecimento de alertas | Abertura do alerta pelo `VerificadorDeFaixa`; ciclo de vida com o padrão State (pendente → reconhecido → encerrado); rotas de reconhecer e encerrar; tela de alertas com pendentes e reconhecidos separados. | 8 | João Pedro, Victor Kauan |
| [US26](https://github.com/ES2-UFPI/TermoLOG/issues/26) Ação corretiva | Campo de ação corretiva ao encerrar o alerta; ação visível no histórico da sala. O relatório de ações corretivas fica para a Sprint III, junto com a US10. | 3 | João Pedro, Victor Kauan |
| [US17](https://github.com/ES2-UFPI/TermoLOG/issues/17) Canal de alerta | Interface `CanalNotificacao` (Strategy); canais de e-mail e push; escolha dos canais no perfil; log de envio por canal. WhatsApp e SMS entram quando houver conta em um provedor. | 8 | João Pedro, Luanderson Carvalho |
| [US21](https://github.com/ES2-UFPI/TermoLOG/issues/21) Alarme sonoro e luminoso | Buzzer e LED no nó de borda acionados pela decisão local; botão para desligar no local; envio dos eventos de acionamento e desligamento para a API. | 5 | Davi Sousa |
| [US03](https://github.com/ES2-UFPI/TermoLOG/issues/3) Frequência de leitura por sala | Fila de comandos no banco (Command); rotas de busca e confirmação de comandos; nó central repassa via BLE; nó de borda aplica o novo intervalo sem reiniciar; frequência exibida no painel. | 8 | Davi Sousa, João Pedro |
| [US16](https://github.com/ES2-UFPI/TermoLOG/issues/16) Gráfico do histórico | Rota de leituras por período com agregação (`date_trunc`); gráfico de temperatura e umidade com Recharts; faixa ideal marcada; escolha entre dia, semana e mês. | 5 | Victor Kauan, Luanderson Carvalho |

---

# Sprint III

**Objetivo:** o sistema gera os documentos cobrados na fiscalização, controla quem pode alterar o quê e garante que o histórico não seja modificado.

> Planejamento inicial. As atividades e os responsáveis são confirmados na planning da sprint.

| Descrição | Valor |
|---|---|
| Data de início | 04/11/2026 |
| Data de término | 17/11/2026 |
| Líder da Sprint | Luanderson Carvalho |
| Total de pontos planejados | 31 |

| História de Usuário | Atividades previstas | Pontos | Responsável(is) |
|---|---|---:|---|
| [US10](https://github.com/ES2-UFPI/TermoLOG/issues/10) Relatório em PDF | Classe base `Relatorio` com cabeçalho fixo (Template Method); `RelatorioDeLeituras` e `RelatorioDeAlertas`; geração do PDF; tela de relatórios com sala e período. | 8 | Luanderson Carvalho, Victor Kauan |
| [US15](https://github.com/ES2-UFPI/TermoLOG/issues/15) Exportação em um clique | Formatos PDF, Excel e CSV com a interface `FormatoExportacao` (Strategy); botão de exportar na tela da sala, respeitando o filtro aplicado. | 5 | Luanderson Carvalho |
| [US14](https://github.com/ES2-UFPI/TermoLOG/issues/14) Acesso pelo celular | Login com usuário e senha e token JWT; ajustes de layout responsivo em todas as páginas. | 5 | Victor Kauan, João Pedro |
| [US24](https://github.com/ES2-UFPI/TermoLOG/issues/24) Perfis de usuário | Perfis administrador e visualizador; dependência `exigir_perfil`; registro de tentativas negadas; esconder no dashboard o que o perfil não pode alterar. | 5 | João Pedro |
| [US25](https://github.com/ES2-UFPI/TermoLOG/issues/25) Registros imutáveis | Remover as permissões de `UPDATE` e `DELETE` do usuário da API na tabela `leitura`; trigger que bloqueia alteração de alerta encerrado; testes garantindo o bloqueio. | 3 | Luanderson Carvalho |
| [US19](https://github.com/ES2-UFPI/TermoLOG/issues/19) Indicador de conformidade | Percentual de salas dentro da faixa, geral e por sala, atualizado pelo observador de status; componente no painel. | 5 | Victor Kauan, Davi Sousa |

---

# Sprint IV

**Objetivo:** o monitoramento continua confiável quando algo dá errado (sensor parado, queda de energia, porta aberta, calibração vencida) e a equipe de plantão é avisada fora do horário comercial.

> Planejamento inicial. As atividades e os responsáveis são confirmados na planning da sprint.

| Descrição | Valor |
|---|---|
| Data de início | 18/11/2026 |
| Data de término | 01/12/2026 |
| Líder da Sprint | Davi Sousa |
| Total de pontos planejados | 35 |

| História de Usuário | Atividades previstas | Pontos | Responsável(is) |
|---|---|---:|---|
| [US05](https://github.com/ES2-UFPI/TermoLOG/issues/5) Redundância de sensores | Mais de um sensor por sala; o status da sala usa o sensor que está respondendo; alerta quando um sensor redundante para. | 5 | João Pedro, Davi Sousa |
| [US07](https://github.com/ES2-UFPI/TermoLOG/issues/7) Queda de energia | Detecção da perda de alimentação externa no nó central; eventos de início e fim; alerta específico; período marcado no gráfico. | 8 | Davi Sousa, Victor Kauan |
| [US08](https://github.com/ES2-UFPI/TermoLOG/issues/8) Abertura de porta | Sensor magnético no nó de borda; eventos de abertura e fechamento; marcação no gráfico e filtro no histórico. | 5 | Davi Sousa, Victor Kauan |
| [US18](https://github.com/ES2-UFPI/TermoLOG/issues/18) Calibração vencendo | Validade da calibração por sensor; tarefa diária que avisa com antecedência configurável; sinalização no painel. | 3 | João Pedro |
| [US02](https://github.com/ES2-UFPI/TermoLOG/issues/2) Comprovante de calibração | Upload de PDF ou imagem por sensor; lista em ordem cronológica; download do arquivo. | 3 | Luanderson Carvalho |
| [US20](https://github.com/ES2-UFPI/TermoLOG/issues/20) Aviso ao plantão | Horário comercial por unidade; contato de plantão; direcionar o alerta conforme o horário e registrar no log. | 3 | João Pedro |
| [US13](https://github.com/ES2-UFPI/TermoLOG/issues/13) Mapa da unidade | Upload da planta baixa; posicionamento das câmaras; status por cor; clique abre o detalhe da sala. | 8 | Victor Kauan, Luanderson Carvalho |

É a sprint com mais histórias. Se alguma sprint anterior atrasar, a US13 e a US02 voltam para o backlog.

---

# Fora do semestre

Três histórias ficaram fora do planejamento deste semestre:

| História | Motivo |
|---|---|
| [US22](https://github.com/ES2-UFPI/TermoLOG/issues/22) Controle da climatização | Mexe em equipamento real e exige limites de segurança bem testados. A estrutura de comandos da Sprint II já deixa o caminho pronto (um novo `AcionarClimatizacao`). |
| [US23](https://github.com/ES2-UFPI/TermoLOG/issues/23) Integração com nobreak | Depende do modelo de nobreak e da interface de comunicação dele. Quando for feita, entra como um novo adaptador no nó central. |
| [US06](https://github.com/ES2-UFPI/TermoLOG/issues/6) Mapeamento térmico | É mais um procedimento de instalação do que uma funcionalidade. No sistema, seria um formulário com anexo; se sobrar tempo na Sprint IV, é a primeira a entrar. |
