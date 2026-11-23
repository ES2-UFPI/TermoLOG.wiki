## Atalhos

* [Sprint I](https://github.com/ES2-UFPI/TermoLOG/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint---1a-itera%C3%A7%C3%A3o)
* [Sprint II](https://github.com/ES2-UFPI/TermoLOG/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint---2a-itera%C3%A7%C3%A3o)

## Histórico de revisões deste documento

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 04/10/2026 | 1.0 | Criação do planejamento da Sprint I | Victor Kauan |
| 14/10/2026 | 1.1 | Detalhamento da Sprint I em issues | Victor Kauan |
| 14/10/2026 | 1.2 | Datas da disciplina, estimativa por atividade e pontos das histórias como soma das atividades | Victor Kauan |
| 14/10/2026 | 1.3 | Autenticação incluída na previsão da Sprint II | Victor Kauan |
| 24/10/2026 | 1.4 | Fechamento da Sprint I: release v0.1.0, review, burndown, retrospectiva e avaliação de desempenho | Victor Kauan |
| 27/10/2026 | 1.5 | Sprint Review: feedback do professor, o que foi planejado e o que foi implementado | Victor Kauan |
| 04/11/2026 | 2.0 | Planejamento da Sprint II | Davi Sousa |
| 04/11/2026 | 2.1 | Sprint II passa a cobrir todo o Product Backlog restante | Davi Sousa |
| 04/11/2026 | 2.2 | Replanejamento da Sprint II: histórias acima da capacidade voltam para o Product Backlog e a US22 passa a ser controle por infravermelho. Histórias removidas: US03, US05, US14, US16, US18, US19 e US20 | Luanderson Carvalho |
| 05/11/2026 | 2.3 | US16 e US14, as duas primeiras candidatas, voltam para a Sprint II (115 pontos) | Luanderson Carvalho |
| 10/11/2026 | 2.4 | Burndown parcial da Sprint II, até 10/11 | Davi Sousa |
| 10/11/2026 | 2.5 | Observação sobre os dias sem fechamento no burndown da Sprint II | Davi Sousa |
| 12/11/2026 | 2.6 | Burndown parcial da Sprint II, até 12/11 | Davi Sousa |
| 12/11/2026 | 2.7 | Indícios de teste da Sprint II, um por integrante | Davi Sousa |
| 16/11/2026 | 2.8 | Burndown parcial da Sprint II, até 16/11 | Victor Kauan |
| 16/11/2026 | 2.9 | Avaliação de desempenho da Sprint II | Davi Sousa |
| 16/11/2026 | 2.9 | Sprint Review II, testes e integração contínua, e indícios de teste trocados por atividades da Sprint II | Victor Kauan |
| 16/11/2026 | 2.10 | Burndown final da Sprint II e entrega da [#221](https://github.com/ES2-UFPI/TermoLOG/issues/221) | Victor Kauan |
| 16/11/2026 | 2.11 | Link da release v0.2.0 | Victor Kauan |
| 16/11/2026 | 2.12 | Situação da US22 no padrão da US01 na Sprint I: atividades da sprint concluídas, história aberta | Victor Kauan |
| 16/11/2026 | 2.13 | Telas do incremento na Sprint Review II | Victor Kauan |
| 23/11/2026 | 2.14 | Padrões de projeto usados na Sprint II (Strategy, State e Observer) e por quê | Victor Kauan |

## Estimativas

As atividades foram estimadas em story points na escala de Fibonacci (1, 2, 3, 5, 8, 13), considerando **complexidade**, **incerteza** e **esforço**. A atividade de referência, com 1 ponto, é a [#38](https://github.com/ES2-UFPI/TermoLOG/issues/38). Os pontos de cada história são a soma das suas atividades, e o valor de cada atividade aparece entre parênteses ao lado da issue. Na Sprint I, o responsável por cada atividade foi atribuído na própria issue. Na Sprint II, as issues não têm responsável definido no planejamento: cada integrante pega a próxima atividade livre do Sprint Backlog, na ordem de execução.

## Padrões de projeto

Três padrões do GoF, introduzidos na Sprint II e detalhados em [Detalhamento dos Módulos, seção 4](Arquitetura-Detalhamento-dos-Módulos#4-padrões-de-projeto):

| Padrão | Onde | Para quê |
|---|---|---|
| **Strategy** | `backend/notificacoes/canais.py` (canal de notificação, US17) e `backend/relatorios/exportadores.py` (formato do relatório, US10/US26) | Trocar a forma de fazer a mesma tarefa sem o serviço conhecer cada implementação: um canal (push, por exemplo) ou formato (Excel) novo é só mais uma classe, sem mudar o `NotificacaoService` nem o router de relatórios. |
| **State** | `backend/alertas/situacoes.py` | O ciclo de vida do alerta (pendente → reconhecido → encerrado, US12) fica numa classe por situação, cada uma só permitindo a sua própria transição. Evita if/elif espalhado pelo serviço e transforma transição inválida (ex.: reabrir um alerta encerrado) num 409, em vez de um estado inconsistente no banco. |
| **Observer** | `backend/alertas/service.py` (`AlertaService`, sujeito) e `backend/notificacoes/service.py` (`NotificacaoService`, observador) | O `AlertaService` abre e encerra alertas sem saber quem precisa ser avisado disso. Um novo efeito ao abrir um alerta (ex.: o alarme sonoro local, [#21](https://github.com/ES2-UFPI/TermoLOG/issues/21), no Product Backlog) só se inscreve como observador, sem mudar o `AlertaService`. A falha de um observador (um canal de notificação fora do ar) não impede os outros nem a abertura do alerta. |

# Sprint - 1a Iteração

## Informações da Sprint

| Descrição | Valor |
|---|---|
| Data de início | 15/10/2026 |
| Data de término | 27/10/2026 |
| Duração (prevista) | 13 dias |
| Líder da Sprint | [Victor Kauan](https://github.com/victor-kauan-coder) |
| Total de pontos planejados | 55 |

**Meta:** cadastrar salas e sensores, definir a faixa de cada sala e acompanhar no painel, em tempo real, a temperatura e a umidade de todas as salas, com destaque para as que estão fora da faixa.

## Papéis

| Papel | Nome |
|---|---|
| Product Owner | [Victor Kauan](https://github.com/victor-kauan-coder) |
| Scrum Master / Líder da Sprint | [Victor Kauan](https://github.com/victor-kauan-coder) |
| Desenvolvedor/Revisor | [Davi Sousa](https://github.com/SoaresDavidson) |
| Desenvolvedor/Revisor | [João Pedro](https://github.com/AthomicalGD) |
| Desenvolvedor/Revisor | [Luanderson Carvalho](https://github.com/luan-crvlh) |
| Desenvolvedor/Revisor | [Victor Kauan](https://github.com/victor-kauan-coder) |

### Planejamento da Sprint I

| História de Usuário | Atividades planejadas na Sprint | Issue(s) | Pontos | Responsável(is) | Finalizada? |
|---|---|---|---:|---|:---:|
| Tarefas técnicas de base | Definir a stack; criar a estrutura do repositório e o padrão de branches; configurar o CI; definir a Definition of Done. | [#49](https://github.com/ES2-UFPI/TermoLOG/issues/49) (1), [#50](https://github.com/ES2-UFPI/TermoLOG/issues/50) (1), [#51](https://github.com/ES2-UFPI/TermoLOG/issues/51) (3), [#52](https://github.com/ES2-UFPI/TermoLOG/issues/52) (1) | 6 | [Davi Sousa](https://github.com/SoaresDavidson), [João Pedro](https://github.com/AthomicalGD), [Victor Kauan](https://github.com/victor-kauan-coder) | ✅ |
| Coleta automática de temperatura e umidade por sala [#1](https://github.com/ES2-UFPI/TermoLOG/issues/1) | Configurar o Docker Compose (FastAPI + PostgreSQL); definir o contrato de envio de leituras; criar a tabela de leituras; criar o endpoint de ingestão em lote; ler o DHT22 no nó de borda; criar o simulador de nó central. | [#27](https://github.com/ES2-UFPI/TermoLOG/issues/27) (5), [#28](https://github.com/ES2-UFPI/TermoLOG/issues/28) (2), [#29](https://github.com/ES2-UFPI/TermoLOG/issues/29) (1), [#30](https://github.com/ES2-UFPI/TermoLOG/issues/30) (3), [#31](https://github.com/ES2-UFPI/TermoLOG/issues/31) (3), [#34](https://github.com/ES2-UFPI/TermoLOG/issues/34) (2) | 16 | [Davi Sousa](https://github.com/SoaresDavidson), [João Pedro](https://github.com/AthomicalGD), [Luanderson Carvalho](https://github.com/luan-crvlh) | ✅ ¹ |
| Identificador único de sensor por sala [#4](https://github.com/ES2-UFPI/TermoLOG/issues/4) | Criar as tabelas de sala e sensor; gerar ID único e não reutilizável; criar os endpoints de salas e sensores; recusar leituras de sensores inválidos; criar o histórico por ID do sensor. | [#35](https://github.com/ES2-UFPI/TermoLOG/issues/35) (2), [#36](https://github.com/ES2-UFPI/TermoLOG/issues/36) (2), [#37](https://github.com/ES2-UFPI/TermoLOG/issues/37) (3), [#38](https://github.com/ES2-UFPI/TermoLOG/issues/38) (1), [#39](https://github.com/ES2-UFPI/TermoLOG/issues/39) (2) | 10 | [Luanderson Carvalho](https://github.com/luan-crvlh) | ✅ |
| Faixas mínima e máxima de temperatura e umidade por sala [#11](https://github.com/ES2-UFPI/TermoLOG/issues/11) | Adicionar as faixas à sala; criar os endpoints de faixa; verificar se a leitura está na faixa; abrir alerta pendente fora da faixa; exibir a faixa no card da sala. | [#40](https://github.com/ES2-UFPI/TermoLOG/issues/40) (1), [#41](https://github.com/ES2-UFPI/TermoLOG/issues/41) (1), [#42](https://github.com/ES2-UFPI/TermoLOG/issues/42) (2), [#43](https://github.com/ES2-UFPI/TermoLOG/issues/43) (3), [#44](https://github.com/ES2-UFPI/TermoLOG/issues/44) (1) | 8 | [João Pedro](https://github.com/AthomicalGD), [Victor Kauan](https://github.com/victor-kauan-coder) | ✅ |
| Registros históricos somente leitura [#25](https://github.com/ES2-UFPI/TermoLOG/issues/25) | Bloquear alteração e exclusão de leituras e alertas no banco. | [#54](https://github.com/ES2-UFPI/TermoLOG/issues/54) (2) | 2 | [João Pedro](https://github.com/AthomicalGD) | ✅ |
| Painel central com status de todas as salas [#9](https://github.com/ES2-UFPI/TermoLOG/issues/9) | Criar o projeto do frontend; criar o endpoint de status das salas; criar a tela do painel com um card por sala; destacar as salas fora da faixa; atualizar o painel automaticamente. | [#53](https://github.com/ES2-UFPI/TermoLOG/issues/53) (3), [#45](https://github.com/ES2-UFPI/TermoLOG/issues/45) (3), [#46](https://github.com/ES2-UFPI/TermoLOG/issues/46) (3), [#47](https://github.com/ES2-UFPI/TermoLOG/issues/47) (2), [#48](https://github.com/ES2-UFPI/TermoLOG/issues/48) (2) | 13 | [Victor Kauan](https://github.com/victor-kauan-coder) | ✅ |

O envio das leituras por LoRa ([#32](https://github.com/ES2-UFPI/TermoLOG/issues/32)) e do nó central para a API ([#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)), com 8 pontos cada, ficou para a Sprint II: são as atividades de maior risco e dependem da definição do nó central. Nesta sprint, o simulador ([#34](https://github.com/ES2-UFPI/TermoLOG/issues/34)) faz esse papel.

¹ As 6 atividades da US01 planejadas para a Sprint I foram concluídas. A história continua aberta porque o envio pela placa ([#32](https://github.com/ES2-UFPI/TermoLOG/issues/32) e [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)) é da Sprint II.

## Sprint Review

**Release:** [v0.1.0](https://github.com/ES2-UFPI/TermoLOG/releases/tag/v0.1.0), com o merge da `dev` na `main`. As release notes listam as novidades, melhorias e correções.

**Resultado:** 55 de 55 pontos entregues e 26 de 26 atividades fechadas. Toda atividade passou por PR para a `dev`, revisado e aprovado por outro integrante, com o CI verde (ruff, biome, build e testes). A meta da sprint foi cumprida com os dados do simulador; a coleta da placa até a API depende do LoRa, que ficou para a Sprint II.

**Velocidade:** 55 pontos em 13 dias, a referência de capacidade para o Sprint Planning II.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ES2-UFPI/TermoLOG/images/painel-escuro.png" width="800" alt="Painel do TermoLOG com a câmara fria de vacinas fora da faixa em destaque">
</p>

### O que foi planejado?

A meta da sprint e as 6 linhas da tabela [Planejamento da Sprint I](#planejamento-da-sprint-i), somando 55 pontos. O envio pela placa via LoRa ([#32](https://github.com/ES2-UFPI/TermoLOG/issues/32) e [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)) ficou de fora desde o início.

### O que foi implementado?

| História | Planejado | Implementado | Situação |
|---|---|---|:---:|
| Tarefas de base | Stack, estrutura do repositório, CI e Definition of Done | Stack no README, padrão de branches `nome#issue`, CI com lint, build e testes em todo PR, pedido automático de revisão e a [Definition of Done](https://github.com/ES2-UFPI/TermoLOG/blob/main/docs/definition-of-done.md) | ✅ |
| US01 [#1](https://github.com/ES2-UFPI/TermoLOG/issues/1) | Ambiente, contrato, tabela e ingestão de leituras, leitura do DHT22 e simulador | Docker Compose com API e PostgreSQL, `POST /gateways/{id}/leituras` com chave de API por gateway, firmware do ESP32 lendo o DHT22 com intervalo configurável e deep sleep, simulador de gateways com seed | ✅ atividades da sprint, história aberta |
| US04 [#4](https://github.com/ES2-UFPI/TermoLOG/issues/4) | Sala e sensor com ID único, recusa de sensor inválido, histórico por sensor | Cadastro de salas e sensores, ID que nunca é reaproveitado, leituras de sensor não cadastrado ou inativo recusadas, `GET /sensores/{id}/leituras` | ✅ aceita |
| US11 [#11](https://github.com/ES2-UFPI/TermoLOG/issues/11) | Faixa por sala, verificação da leitura, alerta pendente e faixa no card | Faixa mínima e máxima de temperatura e umidade, cada leitura marcada dentro ou fora, alerta pendente aberto fora da faixa, faixa no card do painel | ✅ aceita |
| US25 [#25](https://github.com/ES2-UFPI/TermoLOG/issues/25) | Bloquear alteração e exclusão de leituras e alertas | Triggers no PostgreSQL recusam `UPDATE` e `DELETE` em leituras e alertas | ✅ aceita |
| US09 [#9](https://github.com/ES2-UFPI/TermoLOG/issues/9) | Projeto do frontend, status das salas e painel com destaque e atualização automática | Painel web com um card por sala, destaque das salas fora da faixa e atualização a cada 30 s sem recarregar | ✅ aceita |

As histórias foram aceitas pelo PO conforme a DoD, depois de testadas em 24/10 no sistema integrado (API, banco, simulador e painel). A evidência de cada critério está no comentário de aceite da issue.

A demonstração em 27/10 seguiu a ordem de prioridade do backlog: US01, US04, US11, US25 e US09.

### Burndown

Pontos restantes no início de cada dia, pela data de fechamento de cada issue no GitHub. É a mesma conta da coluna "Atual" da planilha de reunião diária (55, 31 e 22 nas reuniões de 15, 20 e 22/10). A linha ideal vai de 55 em 15/10 a 0 em 27/10.

```mermaid
xychart-beta
    title "Burndown da Sprint I (pontos restantes)"
    x-axis ["15/10", "16/10", "17/10", "18/10", "19/10", "20/10", "21/10", "22/10", "23/10", "24/10", "25/10", "26/10", "27/10"]
    y-axis "Pontos" 0 --> 55
    line [55, 50.4, 45.8, 41.2, 36.7, 32.1, 27.5, 22.9, 18.3, 13.8, 9.2, 4.6, 0]
    line [55, 46, 40, 31, 31, 31, 25, 22, 8, 4, 0, 0, 0]
```

No gráfico, a linha reta é a ideal e a que desce em degraus é a real.

| Dia | 15/10 | 16/10 | 17/10 | 18/10 | 19/10 | 20/10 | 21/10 | 22/10 | 23/10 | 24/10 | 25/10 | 26/10 | 27/10 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ideal | 55 | 50,4 | 45,8 | 41,2 | 36,7 | 32,1 | 27,5 | 22,9 | 18,3 | 13,8 | 9,2 | 4,6 | 0 |
| Real | 55 | 46 | 40 | 31 | 31 | 31 | 25 | 22 | 8 | 4 | 0 | 0 | 0 |

O real ficou abaixo do ideal a partir do 2º dia. De 18 a 20/10 ficou parado em 31 porque nada fechou no fim de semana; a maior queda foi em 22/10, com a integração da faixa com o painel (7 atividades fechadas no mesmo dia). Todas as atividades estavam fechadas em 24/10.

### Feedback da Sprint Review

- O ID único do sensor (US04) não agrega tanto valor para o cliente num primeiro momento.
- Registrar na retrospectiva os problemas que o time teve na sprint.

### Adaptação do Product Backlog

| Mudança | Motivo |
|---|---|
| Os critérios "nos relatórios" da US04 e da US11 e a exportação da US25 passaram para a US10 [#10](https://github.com/ES2-UFPI/TermoLOG/issues/10) | O relatório ainda não existe; cada parte ficou na história que o entrega |
| "Cada alerta mostra o ID do sensor e o nome da sala" entrou na US12 [#12](https://github.com/ES2-UFPI/TermoLOG/issues/12) | O alerta já é gravado com o sensor, mas a lista de alertas na tela é da US12 |
| A US01 continua aberta, com a [#32](https://github.com/ES2-UFPI/TermoLOG/issues/32) e a [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33) na Sprint II | O envio da placa até a API depende do nó central, que ainda não foi definido |
| Entraram na Sprint II as correções da revisão do contrato ([#87](https://github.com/ES2-UFPI/TermoLOG/issues/87) a [#92](https://github.com/ES2-UFPI/TermoLOG/issues/92)) e os cadastros e o histórico pelo painel ([#93](https://github.com/ES2-UFPI/TermoLOG/issues/93) a [#96](https://github.com/ES2-UFPI/TermoLOG/issues/96)) | Desvios do código em relação ao contrato e funções que hoje só existem na API |

## Retrospectiva da Sprint

### Problemas

- Parte dos commits não citou a issue na mensagem, e alguns PRs não usaram `Closes #N`.
- Alguns critérios de aceite dependiam de outras histórias ("nos relatórios") e foram ajustados no fechamento.
- Issue #30 precisou ser inchada e estendida, para cobrir a criação da tabela Gateway que havia sido mapeada, mas não executada anteriormente
- Parte do backlog foi pensada do lado técnico: o ID único do sensor (US04) não agrega valor ao cliente num primeiro momento, como apontado na Sprint Review.
- A integração ficou para o fim: o burndown ficou parado em 31 de 18 a 20/10, e 7 atividades fecharam só em 22/10.
- Problemas de ambiente apareceram tarde: o CORS entre o painel e a API e o simulador que não subia no Windows.
- O código só foi comparado com o contrato da API no fechamento, e apareceram 6 desvios ([#87](https://github.com/ES2-UFPI/TermoLOG/issues/87) a [#92](https://github.com/ES2-UFPI/TermoLOG/issues/92)).
- A primeira estimativa (71 pontos) passou da capacidade, e o planejamento teve que ser refeito.
- A escolha do nó central (Raspberry Pi ou ESP32) ficou em aberto e trava a [#32](https://github.com/ES2-UFPI/TermoLOG/issues/32) e a [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33).

### Ações para a Sprint II

- O CI passa a falhar quando um commit do PR não tem `#N` ([#83](https://github.com/ES2-UFPI/TermoLOG/issues/83)), e a regra entrou na Definition of Done.
- Escrever os critérios de aceite só com o que a própria história entrega.
- Decidir o nó central na 1ª reunião da Sprint II.
- Priorizar as histórias pelo valor visível ao cliente; habilitador técnico entra como tarefa de uma história.
- Integrar painel e API a cada história, sem acumular para o fim da sprint.
- Rodar o sistema integrado, também no Windows, desde o primeiro PR de cada história.
- Conferir o contrato da API na revisão de cada PR, como item da Definition of Done.
- Usar a velocidade da Sprint I (55 pontos) como teto no planejamento.

## Avaliação de Desempenho

O time tem 4 pontos, um por integrante. Todos concluíram as atividades atribuídas e revisaram PRs dos colegas, então a distribuição ficou igual.

| Integrante | Atividades na Sprint I | Pontuação |
|---|---|:---:|
| [Victor Kauan da Silva Miranda](https://github.com/victor-kauan-coder) (líder e PO) | Planejamento da sprint e estimativas; Definition of Done ([#52](https://github.com/ES2-UFPI/TermoLOG/issues/52)); projeto do frontend ([#53](https://github.com/ES2-UFPI/TermoLOG/issues/53)); faixas na sala ([#40](https://github.com/ES2-UFPI/TermoLOG/issues/40)); endpoint de status das salas ([#45](https://github.com/ES2-UFPI/TermoLOG/issues/45)); tela do painel, destaque e atualização automática ([#46](https://github.com/ES2-UFPI/TermoLOG/issues/46), [#47](https://github.com/ES2-UFPI/TermoLOG/issues/47), [#48](https://github.com/ES2-UFPI/TermoLOG/issues/48)); rota `/health` e CORS ([#68](https://github.com/ES2-UFPI/TermoLOG/pull/68)); páginas de arquitetura da wiki; aceite das histórias e release v0.1.0. 15 pontos | 1,0 |
| [João Pedro Saleh de Sousa](https://github.com/AthomicalGD) | Docker Compose ([#27](https://github.com/ES2-UFPI/TermoLOG/issues/27)); estrutura do repositório e padrão de branches ([#50](https://github.com/ES2-UFPI/TermoLOG/issues/50)); ingestão de leituras em lote ([#30](https://github.com/ES2-UFPI/TermoLOG/issues/30)); endpoints de faixa, verificação da leitura, alerta pendente e faixa no card ([#41](https://github.com/ES2-UFPI/TermoLOG/issues/41), [#42](https://github.com/ES2-UFPI/TermoLOG/issues/42), [#43](https://github.com/ES2-UFPI/TermoLOG/issues/43), [#44](https://github.com/ES2-UFPI/TermoLOG/issues/44)); bloqueio de alteração e exclusão ([#54](https://github.com/ES2-UFPI/TermoLOG/issues/54)). 18 pontos | 1,0 |
| [Luanderson Oliveira de Carvalho](https://github.com/luan-crvlh) | Modelos e migrations de sala, sensor e leituras ([#35](https://github.com/ES2-UFPI/TermoLOG/issues/35), [#29](https://github.com/ES2-UFPI/TermoLOG/issues/29)); ID único do sensor ([#36](https://github.com/ES2-UFPI/TermoLOG/issues/36)); endpoints de salas e sensores ([#37](https://github.com/ES2-UFPI/TermoLOG/issues/37)); recusa de sensor inválido ([#38](https://github.com/ES2-UFPI/TermoLOG/issues/38)); histórico por sensor ([#39](https://github.com/ES2-UFPI/TermoLOG/issues/39)); revisão de 10 PRs. 11 pontos | 1,0 |
| [Davi Sousa Soares](https://github.com/SoaresDavidson) | Stack ([#49](https://github.com/ES2-UFPI/TermoLOG/issues/49)); CI ([#51](https://github.com/ES2-UFPI/TermoLOG/issues/51)) e revisão automática ([#58](https://github.com/ES2-UFPI/TermoLOG/pull/58)); contrato de envio de leituras ([#28](https://github.com/ES2-UFPI/TermoLOG/issues/28)) e página Contrato de API; leitura do DHT22 com deep sleep no ESP32 ([#31](https://github.com/ES2-UFPI/TermoLOG/issues/31)); simulador de gateways ([#34](https://github.com/ES2-UFPI/TermoLOG/issues/34)); organização do Project. 11 pontos | 1,0 |
| **Total** | | **4,0** |

# Sprint - 2a Iteração

## Informações da Sprint

| Descrição | Valor |
|---|---|
| Data de início | 05/11/2026 |
| Data de término | 17/11/2026 |
| Duração (prevista) | 13 dias |
| Líder da Sprint | [Davi Sousa](https://github.com/SoaresDavidson) |
| Total de pontos planejados | 115 |

**Meta:** login e perfis de acesso, coleta pela placa real via LoRa, tratamento e notificação de alertas, relatórios para a vigilância sanitária, controle do ar-condicionado por infravermelho pelo painel, gráfico histórico por sala e acesso ao painel pelo celular.

## Papéis

| Papel | Nome |
|---|---|
| Product Owner | [Victor Kauan](https://github.com/victor-kauan-coder) |
| Scrum Master / Líder da Sprint | [Davi Sousa](https://github.com/SoaresDavidson) |
| Desenvolvedor/Revisor | [Davi Sousa](https://github.com/SoaresDavidson) |
| Desenvolvedor/Revisor | [João Pedro](https://github.com/AthomicalGD) |
| Desenvolvedor/Revisor | [Luanderson Carvalho](https://github.com/luan-crvlh) |
| Desenvolvedor/Revisor | [Victor Kauan](https://github.com/victor-kauan-coder) |

### Planejamento da Sprint II

A Sprint II é a última iteração da disciplina. As linhas estão na ordem de execução. As histórias e atividades que voltaram para o Product Backlog no replanejamento estão listadas depois da tabela.

| História de Usuário | Atividades planejadas na Sprint | Issue(s) | Pontos | Finalizada? |
|---|---|---|---:|:---:|
| Login e autenticação no painel [#55](https://github.com/ES2-UFPI/TermoLOG/issues/55) | Criar usuários, login, logout e sessão com expiração; exigir login nas rotas do painel; criar a tela de login. | [#110](https://github.com/ES2-UFPI/TermoLOG/issues/110) (5), [#111](https://github.com/ES2-UFPI/TermoLOG/issues/111) (3), [#112](https://github.com/ES2-UFPI/TermoLOG/issues/112) (3) | 11 |✅ |
| Coleta automática de temperatura e umidade por sala [#1](https://github.com/ES2-UFPI/TermoLOG/issues/1) | Enviar as leituras do nó de borda ao nó central via LoRa; encaminhar do nó central para a API; recusar só o item com `data_hora` inválida; conferir a chave do gateway antes de ler o lote. | [#32](https://github.com/ES2-UFPI/TermoLOG/issues/32) (8), [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33) (5), [#89](https://github.com/ES2-UFPI/TermoLOG/issues/89) (1), [#90](https://github.com/ES2-UFPI/TermoLOG/issues/90) (2) | 16 |✅ |
| Reconhecimento de alertas com trilha de auditoria [#12](https://github.com/ES2-UFPI/TermoLOG/issues/12) | Alinhar o modelo de alertas ao contrato; criar `GET /alertas`; reconhecer o alerta com o usuário da sessão; registrar a ação e encerrar o alerta; criar a tela de alertas. | [#92](https://github.com/ES2-UFPI/TermoLOG/issues/92) (5), [#100](https://github.com/ES2-UFPI/TermoLOG/issues/100) (2), [#101](https://github.com/ES2-UFPI/TermoLOG/issues/101) (2), [#102](https://github.com/ES2-UFPI/TermoLOG/issues/102) (2), [#103](https://github.com/ES2-UFPI/TermoLOG/issues/103) (3) | 14 |✅ |
| Faixas mínima e máxima de temperatura e umidade por sala [#11](https://github.com/ES2-UFPI/TermoLOG/issues/11) ² | Cadastrar sala e editar a faixa pelo painel. | [#94](https://github.com/ES2-UFPI/TermoLOG/issues/94) (3) | 3 |✅ |
| Identificador único de sensor por sala [#4](https://github.com/ES2-UFPI/TermoLOG/issues/4) ² | Corrigir o histórico com fusos diferentes; devolver `intervalo_leitura_s` nas rotas de salas; cadastrar e desativar sensores pelo painel. | [#87](https://github.com/ES2-UFPI/TermoLOG/issues/87) (1), [#91](https://github.com/ES2-UFPI/TermoLOG/issues/91) (1), [#95](https://github.com/ES2-UFPI/TermoLOG/issues/95) (2) | 4 |✅ |
| Registros históricos somente leitura [#25](https://github.com/ES2-UFPI/TermoLOG/issues/25) ² | Impedir que alerta encerrado mude de situação no banco. | [#88](https://github.com/ES2-UFPI/TermoLOG/issues/88) (1) | 1 |✅ |
| Perfis de acesso: administrador e visualizador [#24](https://github.com/ES2-UFPI/TermoLOG/issues/24) | Adicionar perfil ao usuário e exigir administrador nas rotas Admin; registrar acessos negados; esconder do visualizador as ações de administrador. | [#97](https://github.com/ES2-UFPI/TermoLOG/issues/97) (3), [#98](https://github.com/ES2-UFPI/TermoLOG/issues/98) (2), [#99](https://github.com/ES2-UFPI/TermoLOG/issues/99) (2) | 7 |✅ |
| Notificação de desvios por e-mail, push ou Telegram [#17](https://github.com/ES2-UFPI/TermoLOG/issues/17) | Mover a abertura de alertas para o `AlertaService` com observadores; guardar os canais de cada usuário; enviar por e-mail e Telegram; criar a tela de canais no perfil. | [#113](https://github.com/ES2-UFPI/TermoLOG/issues/113) (3), [#114](https://github.com/ES2-UFPI/TermoLOG/issues/114) (3), [#115](https://github.com/ES2-UFPI/TermoLOG/issues/115) (5), [#116](https://github.com/ES2-UFPI/TermoLOG/issues/116) (3), [#118](https://github.com/ES2-UFPI/TermoLOG/issues/118) (2) | 16 |✅ |
| Relatório de leituras para a vigilância sanitária (PDF, Excel ou CSV) [#10](https://github.com/ES2-UFPI/TermoLOG/issues/10) | Criar `GET /relatorios/leituras` com exportação em CSV; gerar em PDF; criar a tela de relatórios. | [#106](https://github.com/ES2-UFPI/TermoLOG/issues/106) (5), [#107](https://github.com/ES2-UFPI/TermoLOG/issues/107) (3), [#109](https://github.com/ES2-UFPI/TermoLOG/issues/109) (3) | 11 |✅ |
| Relatório de ações corretivas após alertas [#26](https://github.com/ES2-UFPI/TermoLOG/issues/26) | Gerar o relatório de alertas e ações corretivas; incluir a opção na tela de relatórios. | [#119](https://github.com/ES2-UFPI/TermoLOG/issues/119) (3), [#121](https://github.com/ES2-UFPI/TermoLOG/issues/121) (1) | 4 |✅ |
| Controle da climatização por infravermelho pelo painel [#22](https://github.com/ES2-UFPI/TermoLOG/issues/22) ³ | Criar os comandos de climatização na API e entregá-los ao gateway; emitir o comando infravermelho no nó de borda; controlar o ar-condicionado na tela da sala. | [#160](https://github.com/ES2-UFPI/TermoLOG/issues/160) (5), [#161](https://github.com/ES2-UFPI/TermoLOG/issues/161) (8), [#162](https://github.com/ES2-UFPI/TermoLOG/issues/162) (2) | 15 |✅ ⁵ |
| Gráfico histórico de temperatura e umidade por sala [#16](https://github.com/ES2-UFPI/TermoLOG/issues/16) ⁴ | Criar a rota de série histórica agregada; criar o gráfico com a faixa ideal da sala. | [#104](https://github.com/ES2-UFPI/TermoLOG/issues/104) (3), [#105](https://github.com/ES2-UFPI/TermoLOG/issues/105) (5) | 8 |✅ |
| Acesso ao painel pelo celular [#14](https://github.com/ES2-UFPI/TermoLOG/issues/14) ⁴ | Deixar as telas responsivas. | [#139](https://github.com/ES2-UFPI/TermoLOG/issues/139) (5) | 5 |✅ |

² História aceita na Sprint I. As atividades são correções da revisão do contrato ([#87](https://github.com/ES2-UFPI/TermoLOG/issues/87) a [#92](https://github.com/ES2-UFPI/TermoLOG/issues/92)) e telas para fazer pelo painel o que hoje só existe na API ([#94](https://github.com/ES2-UFPI/TermoLOG/issues/94) e [#95](https://github.com/ES2-UFPI/TermoLOG/issues/95)).

³ A US22 foi reescrita no replanejamento: a versão anterior previa controle automático da climatização com limites de segurança ([#152](https://github.com/ES2-UFPI/TermoLOG/issues/152) a [#155](https://github.com/ES2-UFPI/TermoLOG/issues/155), 16 pontos). A nova versão é o controle manual do ar-condicionado por infravermelho, enviado pelo painel e entregue ao nó pelos comandos do [Contrato de API, 1.3](https://github.com/ES2-UFPI/TermoLOG/wiki/Arquitetura-Contrato-de-API#13-comandos-do-servidor-para-o-n%C3%B3). O sistema nunca aciona o equipamento sozinho.

⁴ A US16 e a US14 tinham voltado para o Product Backlog no replanejamento (versão 2.2) como 1ª e 2ª candidatas. Na versão 2.3 entraram de novo no compromisso, com as mesmas atividades e pontos. A publicação com HTTPS da US14 ([#140](https://github.com/ES2-UFPI/TermoLOG/issues/140)) continua fora.

⁵ As atividades da US22 planejadas para a Sprint II foram concluídas: a [#161](https://github.com/ES2-UFPI/TermoLOG/issues/161) foi entregue pela sub-issue [#221](https://github.com/ES2-UFPI/TermoLOG/issues/221), com os mesmos 8 pontos. A história continua aberta porque o protocolo do ar-condicionado da sala de testes ficou na [#222](https://github.com/ES2-UFPI/TermoLOG/issues/222), no Product Backlog.

### Itens que voltaram para o Product Backlog

O primeiro planejamento da Sprint II tinha 226 pontos, cerca de 4 vezes a velocidade da Sprint I (55 pontos). No replanejamento, saíram da sprint as histórias de menor prioridade ou que dependem de hardware ainda não definido, além de atividades de baixo valor dentro das histórias que ficaram. Depois, para aproximar o compromisso da velocidade, também saíram histórias fora do Must Have das quais nenhuma das histórias restantes depende. As issues continuam abertas, sem o milestone da Sprint II.

Se o time terminar o compromisso antes de 17/11, as primeiras candidatas a voltar para a sprint são, nesta ordem: US05, US03, US19, US18 e US20. A US16 e a US14, que encabeçavam essa lista, já voltaram para a sprint na versão 2.3.

| Item | Atividades | Pontos | Motivo |
|---|---|---:|---|
| Mapeamento térmico da sala antes da instalação [#6](https://github.com/ES2-UFPI/TermoLOG/issues/6) | [#129](https://github.com/ES2-UFPI/TermoLOG/issues/129), [#130](https://github.com/ES2-UFPI/TermoLOG/issues/130), [#131](https://github.com/ES2-UFPI/TermoLOG/issues/131) | 9 | O estudo térmico é um serviço de instalação, não uma funcionalidade do sistema |
| Detecção e alerta de queda de energia [#7](https://github.com/ES2-UFPI/TermoLOG/issues/7) | [#132](https://github.com/ES2-UFPI/TermoLOG/issues/132), [#133](https://github.com/ES2-UFPI/TermoLOG/issues/133), [#134](https://github.com/ES2-UFPI/TermoLOG/issues/134), [#135](https://github.com/ES2-UFPI/TermoLOG/issues/135) | 9 | Depende do gateway real (nó central ainda não decidido) |
| Diagrama do restaurante com status das câmaras frias [#13](https://github.com/ES2-UFPI/TermoLOG/issues/13) | [#136](https://github.com/ES2-UFPI/TermoLOG/issues/136), [#137](https://github.com/ES2-UFPI/TermoLOG/issues/137), [#138](https://github.com/ES2-UFPI/TermoLOG/issues/138) | 11 | O painel de cards já mostra o status por cor; a planta com posicionamento é o que custa |
| Alarme sonoro local em desvios extremos [#21](https://github.com/ES2-UFPI/TermoLOG/issues/21) | [#149](https://github.com/ES2-UFPI/TermoLOG/issues/149), [#150](https://github.com/ES2-UFPI/TermoLOG/issues/150), [#151](https://github.com/ES2-UFPI/TermoLOG/issues/151) | 12 | Depende do envio de configuração pelo LoRa e de eventos no lote |
| Integração com nobreak durante quedas de energia [#23](https://github.com/ES2-UFPI/TermoLOG/issues/23) | [#156](https://github.com/ES2-UFPI/TermoLOG/issues/156), [#157](https://github.com/ES2-UFPI/TermoLOG/issues/157), [#158](https://github.com/ES2-UFPI/TermoLOG/issues/158), [#159](https://github.com/ES2-UFPI/TermoLOG/issues/159) | 12 | Depende do nó central e de um nobreak com interface de comunicação |
| Cadastrar gateway pelo painel (US01) | [#93](https://github.com/ES2-UFPI/TermoLOG/issues/93) | 2 | Cadastro raro, já feito pela API |
| Histórico do sensor no painel (US04) | [#96](https://github.com/ES2-UFPI/TermoLOG/issues/96) | 2 | Baixo valor (feedback da Sprint Review); coberto pelo gráfico da US16 |
| Exportar em Excel (US10) | [#108](https://github.com/ES2-UFPI/TermoLOG/issues/108) | 2 | PDF e CSV atendem; o CSV abre no Excel |
| Push no navegador (US17) | [#117](https://github.com/ES2-UFPI/TermoLOG/issues/117) | 5 | Exige HTTPS e service worker; e-mail e Telegram atendem à US17 |
| Ação corretiva no histórico da sala (US26) | [#120](https://github.com/ES2-UFPI/TermoLOG/issues/120) | 2 | A tela de alertas filtrada por sala já mostra a ação |
| Publicar o painel com HTTPS (US14) | [#140](https://github.com/ES2-UFPI/TermoLOG/issues/140) | 3 | Exige domínio e servidor; na demonstração, rede local ou túnel |
| Sensores redundantes em salas críticas [#5](https://github.com/ES2-UFPI/TermoLOG/issues/5) | [#126](https://github.com/ES2-UFPI/TermoLOG/issues/126), [#127](https://github.com/ES2-UFPI/TermoLOG/issues/127), [#128](https://github.com/ES2-UFPI/TermoLOG/issues/128) | 10 | Fora do compromisso; 1ª candidata se sobrar tempo |
| Frequência de leitura configurável por sala [#3](https://github.com/ES2-UFPI/TermoLOG/issues/3) | [#122](https://github.com/ES2-UFPI/TermoLOG/issues/122), [#123](https://github.com/ES2-UFPI/TermoLOG/issues/123), [#124](https://github.com/ES2-UFPI/TermoLOG/issues/124), [#125](https://github.com/ES2-UFPI/TermoLOG/issues/125) | 12 | Fora do compromisso; depende do firmware (2ª candidata) |
| Indicador de conformidade geral e por sala [#19](https://github.com/ES2-UFPI/TermoLOG/issues/19) | [#144](https://github.com/ES2-UFPI/TermoLOG/issues/144), [#145](https://github.com/ES2-UFPI/TermoLOG/issues/145) | 5 | Fora do compromisso; 3ª candidata se sobrar tempo |
| Aviso de vencimento da calibração dos sensores [#18](https://github.com/ES2-UFPI/TermoLOG/issues/18) | [#141](https://github.com/ES2-UFPI/TermoLOG/issues/141), [#142](https://github.com/ES2-UFPI/TermoLOG/issues/142), [#143](https://github.com/ES2-UFPI/TermoLOG/issues/143) | 7 | Fora do compromisso; 4ª candidata se sobrar tempo |
| Alerta para o plantão fora do horário comercial [#20](https://github.com/ES2-UFPI/TermoLOG/issues/20) | [#146](https://github.com/ES2-UFPI/TermoLOG/issues/146), [#147](https://github.com/ES2-UFPI/TermoLOG/issues/147), [#148](https://github.com/ES2-UFPI/TermoLOG/issues/148) | 7 | Fora do compromisso; depende da US17 (5ª candidata) |

### Ordem e dependências

- O login ([#55](https://github.com/ES2-UFPI/TermoLOG/issues/55)) vem primeiro: a US12, a US24, a US17, a US10 e a US26 precisam do usuário da sessão.
- A [#92](https://github.com/ES2-UFPI/TermoLOG/issues/92) vem antes das demais atividades da US12, porque a lista de alertas segue os nomes que ela define. A US26 depende da US12, e o relatório de ações corretivas usa a tela de relatórios da US10.
- A US17 começa pela [#113](https://github.com/ES2-UFPI/TermoLOG/issues/113), que move a abertura de alertas para o `AlertaService`.
- O nó central é decidido na 1ª reunião da sprint, como combinado na retrospectiva. A [#32](https://github.com/ES2-UFPI/TermoLOG/issues/32) e a [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33) correm em paralelo ao resto, com o simulador ([#34](https://github.com/ES2-UFPI/TermoLOG/issues/34)) cobrindo os testes enquanto a placa não envia. A US22, que depende do firmware, vem depois delas.
- A [#160](https://github.com/ES2-UFPI/TermoLOG/issues/160) da US22 cria os comandos no backend e é testada com o simulador, sem a placa. A [#161](https://github.com/ES2-UFPI/TermoLOG/issues/161) cria a janela de recepção do nó (antes prevista na [#124](https://github.com/ES2-UFPI/TermoLOG/issues/124), da US03, que voltou para o Product Backlog) e vem depois da [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33).
- A US16 e a US14 vêm por último. A [#104](https://github.com/ES2-UFPI/TermoLOG/issues/104) é uma rota logada e depende do login ([#110](https://github.com/ES2-UFPI/TermoLOG/issues/110)); a [#105](https://github.com/ES2-UFPI/TermoLOG/issues/105) usa a rota da [#104](https://github.com/ES2-UFPI/TermoLOG/issues/104). A [#139](https://github.com/ES2-UFPI/TermoLOG/issues/139) revisa todas as telas no celular, então fica melhor depois que as telas da sprint existirem.
- As correções do contrato ([#87](https://github.com/ES2-UFPI/TermoLOG/issues/87) a [#91](https://github.com/ES2-UFPI/TermoLOG/issues/91)) são pequenas e podem ser feitas por quem estiver livre a qualquer momento.

## Sprint Review

**Release:** [v0.2.0](https://github.com/ES2-UFPI/TermoLOG/releases/tag/v0.2.0), com o merge da `dev` na `main` ([#226](https://github.com/ES2-UFPI/TermoLOG/pull/226)). As release notes listam as novidades, melhorias e correções.

**Resultado:** 115 de 115 pontos entregues. Os 8 pontos da emissão do comando infravermelho ([#161](https://github.com/ES2-UFPI/TermoLOG/issues/161)) foram entregues pela sub-issue [#221](https://github.com/ES2-UFPI/TermoLOG/issues/221), fechada em 16/11: o nó de borda emite o comando no protocolo configurado na gravação. A [#161](https://github.com/ES2-UFPI/TermoLOG/issues/161) continua aberta com a [#222](https://github.com/ES2-UFPI/TermoLOG/issues/222) (13 pontos) no Product Backlog, porque o ar-condicionado da sala de testes, um Electrolux, ainda não respondeu a nenhum protocolo. Toda atividade passou por PR para a `dev`, revisado e aprovado por outro integrante, com o CI verde (lint, build, testes do backend, testes do frontend e testes no navegador).

**Velocidade:** 115 pontos em 13 dias, pouco mais que o dobro da Sprint I (55 pontos).

O gráfico da sala mostra a temperatura do dia com a faixa ideal e marca em vermelho o período fora da faixa (US16):

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ES2-UFPI/TermoLOG/images/sprint2-grafico-da-sala.png" width="800" alt="Gráfico de temperatura da câmara fria com a faixa ideal e o período fora da faixa em vermelho">
</p>

Os canais de alerta no perfil de cada usuário (US17) e o painel no celular com a sala fora da faixa em destaque (US14):

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ES2-UFPI/TermoLOG/images/sprint2-canais-de-alerta.png" width="560" alt="Tela de canais de alerta no perfil, com e-mail e Telegram">
  <img src="https://raw.githubusercontent.com/wiki/ES2-UFPI/TermoLOG/images/sprint2-painel-celular.png" width="230" alt="Painel no celular com a câmara fria fora da faixa em destaque">
</p>

### O que foi planejado?

A meta da sprint e as 12 linhas da tabela [Planejamento da Sprint II](#planejamento-da-sprint-ii), somando 115 pontos em 36 atividades. As histórias que voltaram para o Product Backlog no replanejamento estão em [Itens que voltaram para o Product Backlog](#itens-que-voltaram-para-o-product-backlog).

### O que foi implementado?

As linhas estão na ordem da demonstração, da história de maior valor para o cliente à de menor.

| História | Planejado | Implementado | Situação |
|---|---|---|:---:|
| US27 [#55](https://github.com/ES2-UFPI/TermoLOG/issues/55) | Usuários, login, logout e sessão; login em todas as rotas; tela de login | Login com e-mail e senha, sessão que expira sem uso, bloqueio depois de tentativas erradas, todas as rotas e telas do painel exigem login | ✅ |
| US01 [#1](https://github.com/ES2-UFPI/TermoLOG/issues/1) | Envio pela placa via LoRa até a API; correções do contrato | O nó de borda envia as leituras ao nó central por LoRa e o nó central as encaminha à API por HTTPS ([#32](https://github.com/ES2-UFPI/TermoLOG/issues/32), [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)). Data inválida recusa só o item, e a chave do gateway é conferida antes de ler o lote | ✅ |
| US12 [#12](https://github.com/ES2-UFPI/TermoLOG/issues/12) | Modelo de alertas, `GET /alertas`, reconhecer, registrar a ação e encerrar, tela de alertas | Tela de alertas com pendentes, reconhecidos e encerrados separados. O reconhecimento guarda o usuário e a hora da sessão, e o encerramento exige a ação corretiva | ✅ |
| US17 [#17](https://github.com/ES2-UFPI/TermoLOG/issues/17) | `AlertaService` com observadores, canais de cada usuário, e-mail e Telegram, tela de canais | Cada usuário escolhe no perfil um ou mais canais (e-mail e Telegram, com vínculo do chat por link). O alerta novo é enviado por todos os canais ativos, e a falha de um canal fica registrada sem impedir os outros | ✅ |
| US10 [#10](https://github.com/ES2-UFPI/TermoLOG/issues/10) | `GET /relatorios/leituras` em CSV, PDF, tela de relatórios | Tela de relatórios com sala, período e formato (PDF ou CSV), com prévia do arquivo. O PDF tem cabeçalho fixo com estabelecimento, sala, período, responsável técnico e faixa, e a tabela traz o ID do sensor | ✅ |
| US24 [#24](https://github.com/ES2-UFPI/TermoLOG/issues/24) | Perfil no usuário, rotas Admin, acessos negados, telas do visualizador | Perfis administrador e visualizador. Só o administrador altera salas, faixas, sensores e gateways, e cada acesso negado fica registrado com usuário, rota e hora. O visualizador não vê os botões de administrador | ✅ |
| US26 [#26](https://github.com/ES2-UFPI/TermoLOG/issues/26) | Relatório de alertas e ações corretivas, opção na tela de relatórios | Relatório de alertas da sala com a ação corretiva de cada um, em PDF ou CSV, na mesma tela de relatórios | ✅ |
| US16 [#16](https://github.com/ES2-UFPI/TermoLOG/issues/16) | Série histórica agregada, gráfico com a faixa ideal | Gráfico de temperatura e umidade na tela da sala, com dia, semana ou mês e a faixa ideal marcada | ✅ |
| US14 [#14](https://github.com/ES2-UFPI/TermoLOG/issues/14) | Telas responsivas | Todas as telas funcionam no navegador do celular, com alvos de toque de 44 px | ✅ |
| US22 [#22](https://github.com/ES2-UFPI/TermoLOG/issues/22) | Comandos na API, emissão IR no nó, controle na tela da sala | O administrador envia ligar, desligar e ajustar na tela da sala; cada comando fica registrado com usuário, hora e situação e é entregue ao gateway ([#160](https://github.com/ES2-UFPI/TermoLOG/issues/160), [#162](https://github.com/ES2-UFPI/TermoLOG/issues/162)). O nó de borda recebe o comando pelo LoRa e o emite por infravermelho no protocolo configurado ([#221](https://github.com/ES2-UFPI/TermoLOG/issues/221)). Falta descobrir o protocolo do ar-condicionado da sala ([#222](https://github.com/ES2-UFPI/TermoLOG/issues/222), Product Backlog) | ✅ atividades da sprint, história aberta |
| Correções da US04, US11 e US25 | Correções do contrato, cadastros pelo painel, alerta encerrado imutável | Histórico com fusos diferentes, `intervalo_leitura_s` nas rotas de salas, cadastro de sala e faixa e de sensores pelo painel, alerta encerrado travado no banco | ✅ |

### Burndown

Pontos restantes no início de cada dia, pela data de fechamento de cada issue no GitHub (horário de Brasília). Entram só as 36 atividades da tabela [Planejamento da Sprint II](#planejamento-da-sprint-ii), que somam 115 pontos. A linha ideal vai de 115 em 05/11 a 0 em 17/11. A linha real vai até 17/11.

```mermaid
xychart-beta
    title "Burndown da Sprint II (pontos restantes)"
    x-axis ["05/11", "06/11", "07/11", "08/11", "09/11", "10/11", "11/11", "12/11", "13/11", "14/11", "15/11", "16/11", "17/11"]
    y-axis "Pontos" 0 --> 115
    line [115, 105.4, 95.8, 86.3, 76.7, 67.1, 57.5, 47.9, 38.3, 28.8, 19.2, 9.6, 0]
    line [115, 99, 99, 99, 79, 64, 47, 39, 27, 19, 16, 8, 0]
```

No gráfico, a linha reta é a ideal e a que desce em degraus é a real.

| Dia | 05/11 | 06/11 | 07/11 | 08/11 | 09/11 | 10/11 | 11/11 | 12/11 | 13/11 | 14/11 | 15/11 | 16/11 | 17/11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ideal | 115 | 105,4 | 95,8 | 86,3 | 76,7 | 67,1 | 57,5 | 47,9 | 38,3 | 28,8 | 19,2 | 9,6 | 0 |
| Real | 115 | 99 | 99 | 99 | 79 | 64 | 47 | 39 | 27 | 19 | 16 | 8 | 0 |

No 1º dia fecharam 16 pontos: o login no backend ([#110](https://github.com/ES2-UFPI/TermoLOG/issues/110)), o modelo de alertas ([#92](https://github.com/ES2-UFPI/TermoLOG/issues/92)) e as telas de sala e sensor ([#94](https://github.com/ES2-UFPI/TermoLOG/issues/94) e [#95](https://github.com/ES2-UFPI/TermoLOG/issues/95)). Nada fechou em 06 e 07/11, e o real passou para cima do ideal a partir de 07/11. Em 08/11 fecharam 20 pontos, 13 deles do envio pela placa via LoRa ([#32](https://github.com/ES2-UFPI/TermoLOG/issues/32) e [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)). Em 09/11 fecharam mais 15, com o relatório de leituras ([#106](https://github.com/ES2-UFPI/TermoLOG/issues/106) e [#109](https://github.com/ES2-UFPI/TermoLOG/issues/109)) e o `AlertaService` ([#113](https://github.com/ES2-UFPI/TermoLOG/issues/113)). No início de 10/11 restavam 64 pontos, 3 abaixo do ideal.

Em 10/11 fecharam 17 pontos: o relatório em PDF ([#107](https://github.com/ES2-UFPI/TermoLOG/issues/107)), o perfil de administrador nas rotas Admin ([#97](https://github.com/ES2-UFPI/TermoLOG/issues/97)), a série histórica por sala ([#104](https://github.com/ES2-UFPI/TermoLOG/issues/104)), os canais de notificação de cada usuário ([#114](https://github.com/ES2-UFPI/TermoLOG/issues/114)) e o envio de alertas por e-mail ([#115](https://github.com/ES2-UFPI/TermoLOG/issues/115)). Em 11/11 fecharam mais 8, com a consulta e o reconhecimento de alertas ([#100](https://github.com/ES2-UFPI/TermoLOG/issues/100) e [#101](https://github.com/ES2-UFPI/TermoLOG/issues/101)), o registro dos acessos negados ([#98](https://github.com/ES2-UFPI/TermoLOG/issues/98)) e a ocultação das ações de administrador para o visualizador ([#99](https://github.com/ES2-UFPI/TermoLOG/issues/99)). No início de 12/11 restavam 39 pontos, 8,9 abaixo do ideal, em 11 atividades abertas. Dessas, 15 pontos são da US22, que depende do nó de borda, e o Telegram ([#116](https://github.com/ES2-UFPI/TermoLOG/issues/116)) e o gráfico da sala ([#105](https://github.com/ES2-UFPI/TermoLOG/issues/105)) já têm PR aberto.

Em 12/11 fecharam 12 pontos: o Telegram ([#116](https://github.com/ES2-UFPI/TermoLOG/issues/116)), o gráfico da sala ([#105](https://github.com/ES2-UFPI/TermoLOG/issues/105)), o encerramento do alerta com a ação corretiva ([#102](https://github.com/ES2-UFPI/TermoLOG/issues/102)) e a tela de canais de notificação ([#118](https://github.com/ES2-UFPI/TermoLOG/issues/118)). Em 13/11 fecharam 8, com a tela de alertas ([#103](https://github.com/ES2-UFPI/TermoLOG/issues/103)) e as telas responsivas no celular ([#139](https://github.com/ES2-UFPI/TermoLOG/issues/139)); em 14/11, o relatório de alertas e ações corretivas ([#119](https://github.com/ES2-UFPI/TermoLOG/issues/119)); e em 15/11, os comandos de climatização na API ([#160](https://github.com/ES2-UFPI/TermoLOG/issues/160)), o controle do ar-condicionado na tela da sala ([#162](https://github.com/ES2-UFPI/TermoLOG/issues/162)) e a opção do relatório de alertas na tela de relatórios ([#121](https://github.com/ES2-UFPI/TermoLOG/issues/121)). No início de 16/11 restavam 8 pontos, 1,6 abaixo do ideal, todos da emissão do comando infravermelho pelo nó de borda ([#161](https://github.com/ES2-UFPI/TermoLOG/issues/161)). Em 16/11 fechou a [#221](https://github.com/ES2-UFPI/TermoLOG/issues/221), sub-issue da [#161](https://github.com/ES2-UFPI/TermoLOG/issues/161) com os mesmos 8 pontos, e o real chegou a 0 no início de 17/11. O que falta para controlar o ar-condicionado da sala ficou na [#222](https://github.com/ES2-UFPI/TermoLOG/issues/222), no Product Backlog.

> [!NOTE]
> **Observação:** a linha real fica parada em 06 e 07/11 porque o quadro da Sprint 2 no GitHub Projects não seguia a tabela de planejamento. O quadro tinha atividades fora da tabela, como os indicadores de conformidade ([#144](https://github.com/ES2-UFPI/TermoLOG/issues/144), fechada em 07/11), e deixava a US16 e a US14 ([#104](https://github.com/ES2-UFPI/TermoLOG/issues/104), [#105](https://github.com/ES2-UFPI/TermoLOG/issues/105) e [#139](https://github.com/ES2-UFPI/TermoLOG/issues/139)) na coluna Backlog. A equipe pegou atividades pelo quadro, e as que estavam fora da tabela não entram no burndown. Em 10/11 o quadro passou a ter só as 36 atividades da tabela.

### Testes e Integração Contínua

Todo PR roda dois workflows do GitHub Actions, e a Definition of Done só permite o merge com os dois verdes:

- **Lint** ([`lint.yml`](https://github.com/ES2-UFPI/TermoLOG/blob/dev/.github/workflows/lint.yml)): ruff no backend, biome no frontend e a conferência de que todo commit cita a issue (`#N`).
- **CI** ([`ci.yml`](https://github.com/ES2-UFPI/TermoLOG/blob/dev/.github/workflows/ci.yml)): no backend, `pytest` com PostgreSQL e o build da imagem Docker; no frontend, o build, os testes de unidade (`node --test`) e os testes no navegador (Playwright).

Ao fim da sprint, a `dev` tem 34 arquivos de teste no backend (541 testes, de unidade e de integração com a API e o banco), 14 no frontend (159 testes de unidade) e 11 de testes no navegador (127 testes). A Definition of Done exige testes no código novo com regra de negócio, endpoint ou mudança no banco.

### Indícios de teste

Um teste automatizado de cada integrante, escrito numa atividade da Sprint II, com o commit que o adicionou ao repositório.

| Dev | Indício de teste | Commit com o teste |
|---|---|---|
| SoaresDavidson | `test_alerta_encerrado_nao_muda_mais_de_situacao` (`backend/tests/test_imutabilidade.py`): o banco recusa a volta de um alerta encerrado para pendente ([#88](https://github.com/ES2-UFPI/TermoLOG/issues/88)) | [`814c1d7`](https://github.com/ES2-UFPI/TermoLOG/commit/814c1d7d7228758176f0f76e2d185092c44036ec) fix(backend): restringe as transições de situação do alerta e trava o alerta encerrado #88 |
| victor-kauan-coder | `test_canal_que_falha_nao_impede_os_outros_e_fica_registrado` (`backend/tests/test_notificacoes.py`): a falha no envio por um canal não impede os outros ([#115](https://github.com/ES2-UFPI/TermoLOG/issues/115)) | [`08b2122`](https://github.com/ES2-UFPI/TermoLOG/commit/08b21221ca1ed2eba76d951d464169d0c57ce259) feat(backend): NotificacaoService envia os alertas por e-mail como observador #115 |
| Luanderson Carvalho | `test_cada_403_gera_um_registro_de_quem_o_que_e_quando` (`backend/tests/test_acessos_negados.py`): cada acesso negado a uma rota Admin fica registrado ([#98](https://github.com/ES2-UFPI/TermoLOG/issues/98)) | [`1f7fe1c`](https://github.com/ES2-UFPI/TermoLOG/commit/1f7fe1c137023701816fa8c404d1fd71b5d97082) feat(backend): registra os acessos negados às rotas Admin #98 |
| AthomicalGD (João Pedro Saleh de Sousa) | `test_data_hora_que_nao_e_data_recusa_so_o_item` (`backend/tests/test_ingestao_api.py`): uma data inválida recusa só o item, e o resto do lote é gravado ([#89](https://github.com/ES2-UFPI/TermoLOG/issues/89)) | [`0ec7dff`](https://github.com/ES2-UFPI/TermoLOG/commit/0ec7dff599382de592f99de719a568a880a123f0) fix(backend): data_hora que não é data recusa só o item, conforme #89 |

## Avaliação de Desempenho

O time tem 4 pontos, um por integrante. Todos concluíram as atividades atribuídas e revisaram PRs dos colegas, então a distribuição ficou igual. As revisões contam os 52 PRs mesclados na `dev` entre 05/11 e 16/11.

| Integrante | Atividades na Sprint II | Pontuação |
|---|---|:---:|
| [Davi Sousa Soares](https://github.com/SoaresDavidson) (líder) | Planejamento da sprint, burndown e indícios de teste; modelo de alertas ([#92](https://github.com/ES2-UFPI/TermoLOG/issues/92)); registro da ação e encerramento do alerta ([#102](https://github.com/ES2-UFPI/TermoLOG/issues/102)); tela de alertas ([#103](https://github.com/ES2-UFPI/TermoLOG/issues/103)); correções do contrato ([#87](https://github.com/ES2-UFPI/TermoLOG/issues/87), [#91](https://github.com/ES2-UFPI/TermoLOG/issues/91)); alerta encerrado travado no banco ([#88](https://github.com/ES2-UFPI/TermoLOG/issues/88)); `AlertaService` com observadores ([#113](https://github.com/ES2-UFPI/TermoLOG/issues/113)); relatório de alertas e ações corretivas e opção na tela de relatórios ([#119](https://github.com/ES2-UFPI/TermoLOG/issues/119), [#121](https://github.com/ES2-UFPI/TermoLOG/issues/121)); controle do ar-condicionado na tela da sala ([#162](https://github.com/ES2-UFPI/TermoLOG/issues/162)); revisão de 10 PRs. 22 pontos | 1,0 |
| [Victor Kauan da Silva Miranda](https://github.com/victor-kauan-coder) (PO) | Cadastro de sala, faixa e sensores pelo painel ([#94](https://github.com/ES2-UFPI/TermoLOG/issues/94), [#95](https://github.com/ES2-UFPI/TermoLOG/issues/95)); tela de login ([#112](https://github.com/ES2-UFPI/TermoLOG/issues/112)); ações de administrador escondidas do visualizador ([#99](https://github.com/ES2-UFPI/TermoLOG/issues/99)); `NotificacaoService` e envio por e-mail ([#115](https://github.com/ES2-UFPI/TermoLOG/issues/115)); tela de canais no perfil ([#118](https://github.com/ES2-UFPI/TermoLOG/issues/118)); relatório de leituras em CSV e tela de relatórios ([#106](https://github.com/ES2-UFPI/TermoLOG/issues/106), [#109](https://github.com/ES2-UFPI/TermoLOG/issues/109)); gráfico da sala ([#105](https://github.com/ES2-UFPI/TermoLOG/issues/105)); telas responsivas ([#139](https://github.com/ES2-UFPI/TermoLOG/issues/139)); aceite das histórias, Sprint Review e release v0.2.0; revisão de 18 PRs. 33 pontos | 1,0 |
| [João Pedro Saleh de Sousa](https://github.com/AthomicalGD) | Envio das leituras via LoRa do nó de borda ao nó central e do nó central à API ([#32](https://github.com/ES2-UFPI/TermoLOG/issues/32), [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33)); correções da ingestão ([#89](https://github.com/ES2-UFPI/TermoLOG/issues/89), [#90](https://github.com/ES2-UFPI/TermoLOG/issues/90)); `GET /alertas` e reconhecimento do alerta ([#100](https://github.com/ES2-UFPI/TermoLOG/issues/100), [#101](https://github.com/ES2-UFPI/TermoLOG/issues/101)); canais de notificação de cada usuário ([#114](https://github.com/ES2-UFPI/TermoLOG/issues/114)); comandos de climatização na API ([#160](https://github.com/ES2-UFPI/TermoLOG/issues/160)); emissão infravermelho no nó de borda ([#221](https://github.com/ES2-UFPI/TermoLOG/issues/221)); revisão de 13 PRs. 36 pontos | 1,0 |
| [Luanderson Oliveira de Carvalho](https://github.com/luan-crvlh) | Replanejamento da sprint (versões 2.2 e 2.3); usuários, login e sessão ([#110](https://github.com/ES2-UFPI/TermoLOG/issues/110)); login em todas as rotas ([#111](https://github.com/ES2-UFPI/TermoLOG/issues/111)); perfil de administrador nas rotas Admin ([#97](https://github.com/ES2-UFPI/TermoLOG/issues/97)); registro dos acessos negados ([#98](https://github.com/ES2-UFPI/TermoLOG/issues/98)); envio pelo Telegram ([#116](https://github.com/ES2-UFPI/TermoLOG/issues/116)); relatório em PDF ([#107](https://github.com/ES2-UFPI/TermoLOG/issues/107)); série histórica por sala ([#104](https://github.com/ES2-UFPI/TermoLOG/issues/104)); revisão de 24 PRs. 24 pontos | 1,0 |
| **Total** | | **4,0** |
