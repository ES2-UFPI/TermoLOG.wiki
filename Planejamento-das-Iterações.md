## Atalhos

* [Sprint I](https://github.com/ES2-UFPI/TermoLOG/wiki/Planejamento-das-Itera%C3%A7%C3%B5es#sprint---1a-itera%C3%A7%C3%A3o)

## Histórico de revisões deste documento

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 04/10/2026 | 1.0 | Criação do planejamento da Sprint I | Victor Kauan |
| 14/10/2026 | 1.1 | Detalhamento da Sprint I em issues, atualização dos títulos das histórias e da pontuação conforme o Product Backlog | Victor Kauan |

## Visão geral

As histórias do [Product Backlog](https://github.com/orgs/ES2-UFPI/projects/118) foram priorizadas pelo valor entregue ao cliente: evitar perdas por desvios de temperatura e umidade e manter a conformidade perante a vigilância sanitária. Elas foram distribuídas em quatro sprints de duas semanas. A primeira monta o fluxo básico (sensor, nó central, API, banco e painel), e as seguintes vão adicionando alertas, relatórios e o restante das funcionalidades. As datas são uma previsão e podem mudar conforme o calendário da disciplina.

| Sprint | Período previsto | Histórias |
|---|---|---|
| I | 07/10 a 20/10 | US01, US04, US09, US11 |
| II | 21/10 a 03/11 | US03, US12, US16, US17, US21, US26 |
| III | 04/11 a 17/11 | US10, US14, US19, US24, US25 |
| IV | 18/11 a 01/12 | US05, US07, US13, US18, US20 |

As histórias US06, US22 e US23 ficaram fora deste semestre. A US15 foi incorporada à US10 (exportação em PDF, Excel ou CSV), e as histórias US02 e US08 foram retiradas do backlog.

# Sprint - 1a Iteração

## Informações da Sprint

| Descrição | Valor |
|---|---|
| Data de início | 07/10/2026 |
| Data de término | 20/10/2026 |
| Duração (prevista) | 14 dias |
| Líder da Sprint | Victor Kauan |
| Total de pontos planejados | 16 |

## Papéis

| Papel | Nome |
|---|---|
| Scrum Master / Líder da Sprint | Victor Kauan |
| Desenvolvedor | Davi Sousa |
| Desenvolvedor | João Pedro |
| Desenvolvedor | Luanderson Carvalho |
| Desenvolvedor | Victor Kauan |

### Planejamento da Sprint I

| História de Usuário | Atividades planejadas na Sprint | Issue(s) | Pontos | Responsável(is) | Finalizada? |
|---|---|---|---:|---|:---:|
| Coleta automática de temperatura e umidade por sala [#1](https://github.com/ES2-UFPI/TermoLOG/issues/1) | Configurar o ambiente com Docker Compose (API FastAPI + PostgreSQL); definir o contrato de envio de leituras do nó central para a API; criar o modelo e a migration da tabela de leituras; criar o endpoint de ingestão de leituras em lote; ler temperatura e umidade do DHT22 no nó de borda; enviar as leituras do nó de borda para o nó central via LoRa; encaminhar as leituras do nó central para a API via HTTPS; criar um simulador de nó central para testes sem hardware. | [#27](https://github.com/ES2-UFPI/TermoLOG/issues/27), [#28](https://github.com/ES2-UFPI/TermoLOG/issues/28), [#29](https://github.com/ES2-UFPI/TermoLOG/issues/29), [#30](https://github.com/ES2-UFPI/TermoLOG/issues/30), [#31](https://github.com/ES2-UFPI/TermoLOG/issues/31), [#32](https://github.com/ES2-UFPI/TermoLOG/issues/32), [#33](https://github.com/ES2-UFPI/TermoLOG/issues/33), [#34](https://github.com/ES2-UFPI/TermoLOG/issues/34) | 8 | Davi Sousa, João Pedro, Luanderson Carvalho | ⏳ |
| Identificador único de sensor por sala [#4](https://github.com/ES2-UFPI/TermoLOG/issues/4) | Criar os modelos e a migration de sala e sensor; gerar um identificador único e não reutilizável para cada sensor; criar os endpoints de cadastro e consulta de salas e sensores; recusar leituras de sensores não cadastrados ou inativos; criar o endpoint de histórico de leituras por ID do sensor. | [#35](https://github.com/ES2-UFPI/TermoLOG/issues/35), [#36](https://github.com/ES2-UFPI/TermoLOG/issues/36), [#37](https://github.com/ES2-UFPI/TermoLOG/issues/37), [#38](https://github.com/ES2-UFPI/TermoLOG/issues/38), [#39](https://github.com/ES2-UFPI/TermoLOG/issues/39) | 2 | Luanderson Carvalho | ⏳ |
| Faixas mínima e máxima de temperatura e umidade por sala [#11](https://github.com/ES2-UFPI/TermoLOG/issues/11) | Adicionar as faixas de temperatura e umidade ao cadastro de salas; criar os endpoints para definir e consultar a faixa de cada sala; verificar se cada leitura recebida está dentro da faixa; abrir um alerta pendente quando a leitura sair da faixa; exibir a faixa configurada no card da sala no painel. | [#40](https://github.com/ES2-UFPI/TermoLOG/issues/40), [#41](https://github.com/ES2-UFPI/TermoLOG/issues/41), [#42](https://github.com/ES2-UFPI/TermoLOG/issues/42), [#43](https://github.com/ES2-UFPI/TermoLOG/issues/43), [#44](https://github.com/ES2-UFPI/TermoLOG/issues/44) | 3 | João Pedro | ⏳ |
| Painel central com status de todas as salas [#9](https://github.com/ES2-UFPI/TermoLOG/issues/9) | Criar o endpoint com o status atual de todas as salas; criar a tela do painel com um card por sala; destacar visualmente as salas fora da faixa; atualizar o painel automaticamente sem recarregar a página. | [#45](https://github.com/ES2-UFPI/TermoLOG/issues/45), [#46](https://github.com/ES2-UFPI/TermoLOG/issues/46), [#47](https://github.com/ES2-UFPI/TermoLOG/issues/47), [#48](https://github.com/ES2-UFPI/TermoLOG/issues/48) | 3 | Victor Kauan | ⏳ |

## Sprint Review

A preencher no fechamento da sprint.

## Retrospectiva da Sprint

A preencher no fechamento da sprint.
