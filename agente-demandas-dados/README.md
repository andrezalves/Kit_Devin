# Agente de Demandas de Dados

Agente do Copilot Studio que registra os pedidos feitos ao time de dados. Ele entrevista o solicitante, mapeia o processo atual, calcula a valoração, define o MVP e só registra a demanda quando a especificação está completa.

## Como funciona

1. O solicitante conversa com o agente no Teams.
2. O agente confere se tudo foi respondido e pede confirmação.
3. A demanda é gravada na lista `Demandas de Dados` do SharePoint e recebe o número `DEM-[ID]`.
4. A lista calcula a valoração em R$ com o custo informado pelo agente.
5. O Power Automate cria o card e a página de documentação (ainda não construído).

## Situação

| Passo do Briefing | Situação |
|---|---|
| 1. Campos que o agente coleta | Definido |
| 2. Conversa e regras do agente | Em teste |
| 3. Card no Planner | Definido |
| 4. Página de documentação | Definido, falta testar o OneNote |
| 5. Priorização por release | Definido, falta testar |

| Etapa | Situação |
|---|---|
| 2. [Discovery](docs/discovery.md) | Em validação |
| 3. [Definição e aceite do escopo](docs/escopo.md) | Em validação |
| 4 a 7. [Desenvolvimento a Resultado](docs/etapas-4-a-7.md) | Proposta, a validar |

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [agente/instrucoes.md](agente/instrucoes.md) | Texto para colar nas instruções do agente |
| [agente/configuracao.md](agente/configuracao.md) | Nome, descrição, ferramenta e sugestões de início |
| [sharepoint/demandas-de-dados.md](sharepoint/demandas-de-dados.md) | Colunas, fórmulas e validação da lista |
| [fluxos/fluxo-1-registrar.md](fluxos/fluxo-1-registrar.md) | Criação do card, da página e avisos |
| [fluxos/fluxo-2-decisao.md](fluxos/fluxo-2-decisao.md) | Aplica a decisão: Discovery, Release, Aguardar ou Renúncia |
| [sharepoint/releases.md](sharepoint/releases.md) | Lista com as datas das releases |
| [docs/catalogo-produtos.md](docs/catalogo-produtos.md) | QA, Trigger, Preventivo, Painel, ETL, Produto de IA e Automação |
| [docs/discovery.md](docs/discovery.md) | O que levantar, quem faz e como usar o Devin |
| [.agents/skills/discovery-dados/SKILL.md](.agents/skills/discovery-dados/SKILL.md) | Skill do Devin que verifica os dados, faz as perguntas e gera o arquivo |
| [docs/escopo.md](docs/escopo.md) | Como definir o escopo e pedir o aceite |
| [.agents/skills/definir-escopo/SKILL.md](.agents/skills/definir-escopo/SKILL.md) | Skill do Devin que escreve o escopo |
| [fluxos/fluxo-4-documentar.md](fluxos/fluxo-4-documentar.md) | Lê os arquivos do Devin, registra e pede o aceite |
| [exemplos/exemplo-aceite-do-escopo.md](exemplos/exemplo-aceite-do-escopo.md) | Exemplo do material que o solicitante aprova |
| [fluxos/guia-aceite-do-escopo.md](fluxos/guia-aceite-do-escopo.md) | Passo a passo para criar, enviar e registrar o aceite |
| [fluxos/cartao-aceite.md](fluxos/cartao-aceite.md) | Mensagem do Teams com as 6 confirmações |
| [fluxos/fluxo-3-acompanhar.md](fluxos/fluxo-3-acompanhar.md) | Iguala a lista ao Planner e pergunta sobre o que parou |
| [fluxos/fluxo-5-resumo-semanal.md](fluxos/fluxo-5-resumo-semanal.md) | Resumo no canal e painel sem atualização manual |
| [docs/custo-e-retorno.md](docs/custo-e-retorno.md) | Custo de criar e manter, e em quanto tempo se paga |
| [docs/homologacao.md](docs/homologacao.md) | Prazos, atraso e suspensão |
| [docs/priorizacao.md](docs/priorizacao.md) | Regras e roteiro da reunião |
| [documentacao/pagina-da-demanda.md](documentacao/pagina-da-demanda.md) | Regras e seções da página de cada demanda |
| [documentacao/modelo-pagina.md](documentacao/modelo-pagina.md) | Modelo da página com o Briefing |
| [docs/valoracao.md](docs/valoracao.md) | Regras de cálculo e exemplo |
| [docs/fluxo-completo.md](docs/fluxo-completo.md) | **Comece aqui:** o desenho do processo inteiro |
| [docs/ferramentas.md](docs/ferramentas.md) | Qual ferramenta usar em cada passo e a ordem para montar |
| [docs/etapas-4-a-7.md](docs/etapas-4-a-7.md) | Desenvolvimento, validação, implantação e resultado |
| [docs/complexidade.md](docs/complexidade.md) | Critérios e classificação da complexidade |
| [docs/acompanhamento.md](docs/acompanhamento.md) | Onde cada público acompanha a evolução |
| [docs/decisoes.md](docs/decisoes.md) | Decisões tomadas e pontos em aberto |
| [testes/roteiro-de-testes.md](testes/roteiro-de-testes.md) | Testes da conversa e da trava de registro |

## Como instalar

1. Crie a lista `Demandas de Dados` conforme `sharepoint/demandas-de-dados.md`.
2. No Copilot Studio, crie o agente conforme `agente/configuracao.md`.
3. Cole `agente/instrucoes.md` nas instruções e preencha a tabela de custos direto no Copilot Studio.
4. Monte os fluxos conforme `fluxos/fluxo-1-registrar.md` e `fluxos/fluxo-2-decisao.md`.
5. Execute os testes antes de publicar no Teams.

## Como copiar os textos

Todos os arquivos são `.md` e podem ser lidos no navegador, sem baixar nada.

- **Instruções do agente e modelo da página:** use o botão de copiar no canto do bloco de código.
- **Skills do Devin:** abra cada arquivo, clique em **Raw** e copie tudo.

## O que não deve entrar neste repositório

- Custos reais por área, por FTE ou por hora do time de dados. O arquivo `agente/instrucoes.md` deve ficar só com os campos em branco
- Nomes, e-mails ou demandas reais
- Dados de clientes
- Senhas, chaves ou links de webhook
