# Ferramentas: o que usar em cada passo

## Desenho

```mermaid
flowchart TD
    A[Teams: solicitante abre a conversa] --> B[Copilot Studio: agente entrevista e confere]
    B --> C[SharePoint: lista grava a demanda e calcula R$]
    C --> D[Power Automate: Fluxo 1]
    D --> E[Planner: card em Para decidir]
    D --> F[OneNote: página da demanda]
    D --> G[Teams: aviso no canal e ao solicitante]
    E --> H[SharePoint: reunião registra a decisão na lista]
    H --> I[Power Automate: Fluxo 2 move o card e avisa]
    I --> J[Devin e AWS: Discovery]
    J --> K[SharePoint: arquivo .md salvo na pasta]
    I --> L[Devin: escopo em PDF e .md]
    L --> K
    K --> M[Power Automate: Fluxo 4 lê o arquivo]
    M --> N[Teams: solicitante aceita o escopo]
    N --> O[Git e AWS: desenvolvimento]
    O --> P[Teams: time que pediu homologa]
    P --> Q[AWS: produção]
    Q --> R[Teams: resultado em 30 dias]
    S[Power Automate: Fluxos 3 e 5] --> T[Teams: resumo semanal]
    S --> U[Painel atualizado]
```

## O que criar em cada ferramenta

| Ferramenta | O que criar | Quantos | Onde está o passo a passo |
|---|---|---|---|
| **SharePoint** | Lista Demandas de Dados | 1 | [demandas-de-dados.md](../sharepoint/demandas-de-dados.md) |
| **SharePoint** | Lista Releases | 1 | [releases.md](../sharepoint/releases.md) |
| **SharePoint** | Pastas Documentação de demandas e Escopos aceitos | 2 | [guia-aceite-do-escopo.md](../fluxos/guia-aceite-do-escopo.md) |
| **Copilot Studio** | Agente Demandas de Dados | 1 | [configuracao.md](../agente/configuracao.md) e [instrucoes.md](../agente/instrucoes.md) |
| **Planner** | Plano básico com 11 colunas | 1 | [fluxo-1-registrar.md](../fluxos/fluxo-1-registrar.md) |
| **OneNote** | Seção Demandas 2027 | 1 | [pagina-da-demanda.md](../documentacao/pagina-da-demanda.md) |
| **Power Automate** | Fluxos 1 a 5 | 5 | Pasta [fluxos](../fluxos) |
| **Devin** | Skills discovery-dados e definir-escopo | 2 | [discovery.md](discovery.md) e [escopo.md](escopo.md) |
| **Teams** | Canal do time, com uma aba do Planner | 1 | [acompanhamento.md](acompanhamento.md) |
| **AWS** | Acesso de leitura ao Athena, ao Glue e aos custos, para o Devin | | [custo-e-retorno.md](custo-e-retorno.md) |

O painel depende do modelo HTML atual. As skills e as mensagens das etapas 4 a 7 ainda serão montadas.

## Quem abre qual ferramenta

| Pessoa | Usa |
|---|---|
| Solicitante | Só o Teams |
| Analista de dados | Devin, SharePoint (salvar os arquivos), Planner e Teams |
| Tech lead e coordenadores | SharePoint (lista, na reunião), Planner e Teams |
| Quem monta e mantém | Copilot Studio e Power Automate |

## Ordem para montar

| Ordem | Monte | Já dá para usar |
|---|---|---|
| 1 | Lista Demandas de Dados e agente no Copilot Studio | Registro de demandas com valoração |
| 2 | Planner, OneNote, lista Releases e Fluxo 1 | Card, página e avisos automáticos |
| 3 | Skills no Devin | Discovery e escopo |
| 4 | Aceite manual, pelo aplicativo Aprovações do Teams | Acordo com o solicitante |
| 5 | Fluxo 2 | Decisão da reunião aplicada sozinha |
| 6 | Fluxo 4 | Documentação e aceite automáticos |
| 7 | Fluxos 3 e 5 | Acompanhamento e resumo automáticos |

## Confirme antes de começar

- **Copilot Studio:** licença e permissão para publicar o agente no Teams
- **Power Automate:** conectores de SharePoint, Planner, OneNote, Teams e Aprovações liberados
- **Conta de serviço:** uma só, para as conexões dos fluxos não dependerem de uma pessoa
- **Planner:** plano básico, porque o conector não atende os planos premium
- **Devin:** acesso de leitura à conta da AWS
