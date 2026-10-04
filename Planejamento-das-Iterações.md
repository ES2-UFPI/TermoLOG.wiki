# Planejamento das Iterações

## Histórico de revisões deste documento

| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 04/10/2026 | 1.0 | Criação do planejamento da Sprint I | Victor Kauan |

## Visão geral

As histórias do [backlog](https://github.com/orgs/ES2-UFPI/projects/118) foram distribuídas em quatro sprints de duas semanas. A primeira monta o fluxo básico (sensor, nó central, API, banco e painel), e as seguintes vão adicionando alertas, relatórios e o restante das funcionalidades. As datas são uma previsão e podem mudar conforme o calendário da disciplina.

| Sprint | Período previsto | Histórias |
|---|---|---|
| I | 07/10 a 20/10 | US01, US04, US09, US11 |
| II | 21/10 a 03/11 | US03, US12, US16, US17, US21, US26 |
| III | 04/11 a 17/11 | US10, US14, US15, US19, US24, US25 |
| IV | 18/11 a 01/12 | US02, US05, US07, US08, US13, US18, US20 |

As histórias US06, US22 e US23 ficaram fora deste semestre.

# Sprint - 1ª Iteração

## Informações da Sprint

| Descrição | Valor |
|---|---|
| Data de início | 07/10/2026 |
| Data de término | 20/10/2026 |
| Duração (prevista) | 14 dias |
| Líder da Sprint | Victor Kauan |
| Total de pontos planejados | 29 |

## Papéis

| Papel | Nome |
|---|---|
| Scrum Master / Líder da Sprint | Victor Kauan |
| Desenvolvedor | Davi Sousa |
| Desenvolvedor | João Pedro |
| Desenvolvedor | Luanderson Carvalho |
| Desenvolvedor | Victor Kauan |

## Planejamento da Sprint I

| História de Usuário | Atividades planejadas na Sprint | Pontos | Responsável(is) |
|---|---|---:|---|
| Registro automático de leituras [#1](https://github.com/ES2-UFPI/TermoLOG/issues/1) | Ler o DHT22 e enviar a leitura por LoRa/LoRaWAN no nó de borda; receber por LoRa/LoRaWAN e enviar por HTTPS no nó central; criar o endpoint que recebe as leituras; criar a tabela de leituras; subir a API e o banco com Docker Compose. | 13 | Davi Sousa, João Pedro, Luanderson Carvalho |
| ID único por sensor [#4](https://github.com/ES2-UFPI/TermoLOG/issues/4) | Criar o cadastro de sensores com ID único e vinculado à sala; recusar leituras de sensores não cadastrados. | 3 | Luanderson Carvalho |
| Faixas de referência [#11](https://github.com/ES2-UFPI/TermoLOG/issues/11) | Cadastrar a faixa mínima e máxima de temperatura e umidade por sala; verificar se cada leitura está dentro da faixa. | 5 | João Pedro |
| Painel central [#9](https://github.com/ES2-UFPI/TermoLOG/issues/9) | Criar a tela do painel com todas as salas; destacar as salas fora da faixa; atualizar os dados sem recarregar a página. | 8 | Victor Kauan |

## Sprint Review

A preencher no fechamento da sprint.

## Retrospectiva da Sprint

A preencher no fechamento da sprint.
