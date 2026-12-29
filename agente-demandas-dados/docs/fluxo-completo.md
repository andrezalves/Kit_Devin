# Fluxo completo: do pedido ao resultado

```mermaid
flowchart TD
    A[Etapa 1: Briefing: solicitante registra no agente] --> B{Valoração e especificação completas?}
    B -- Não --> A
    B -- Sim --> C[Para decidir]
    C --> D{Reunião no início da release}
    D -- Falta investigar --> E[Etapa 2: Discovery: analista e Devin]
    E --> C
    D -- Agora não --> C
    D -- Não será feita --> R[Renúncia]
    D -- Entra na release --> F[Etapa 3: Definição do escopo]
    F --> G{Analista valida}
    G -- Ajustar --> F
    G -- Sim --> H{Solicitante aceita o escopo e a lista de homologação}
    H -- Pede ajuste --> F
    H -- Sim --> I[Etapa 4: Desenvolvimento e teste interno]
    I --> J{Etapa 5: Time que pediu homologa}
    J -- Não passou --> I
    J -- Sem resposta em 10 dias úteis --> S[Suspensa]
    S --> C
    J -- Passou --> K[Etapa 6: Implantação e sustentação]
    K --> L[Etapa 7: Resultado em 30 dias]
    L --> M[Concluída]
    H -. Mudança depois do aceite .-> N[Novo registro como Melhoria]
    J -. Quero diferente .-> N
    N --> A
```

## Etapas

| Etapa | Quem conduz | O que sai | Só avança quando | Detalhe |
|---|---|---|---|---|
| 1. Briefing | Solicitante, com o agente | Demanda registrada | Valoração e especificação completas | [valoracao.md](valoracao.md) |
| Priorização | Tech lead e coordenadores | Decisão e release | A reunião decide | [priorizacao.md](priorizacao.md) |
| 2. Discovery | Analista, com o Devin | Solução, custo e retorno | A demanda volta para a reunião | [discovery.md](discovery.md) |
| 3. Definição | Analista, com o Devin | Escopo e lista de homologação | O solicitante aceita | [escopo.md](escopo.md) |
| 4. Desenvolvimento | Analista, com o Devin | Produto testado | Todos os itens passam no teste interno | [etapas-4-a-7.md](etapas-4-a-7.md) |
| 5. Validação | **Time que pediu** | Resultado de cada item | Todos os itens passam | [homologacao.md](homologacao.md) |
| 6. Implantação | Analista | Produto em produção | 5 dias úteis sem falha grave | [etapas-4-a-7.md](etapas-4-a-7.md) |
| 7. Resultado | Solicitante e analista | Ganho previsto e real | A decisão foi registrada | [etapas-4-a-7.md](etapas-4-a-7.md) |

## Restrições conhecidas

- O Planner não tem gatilho para card movido de bucket. O fluxo 3 precisa consultar os cards em intervalos.
- Mover o card por fluxo depende da ação "Update a task (V2)", em prévia.
- O conector do Planner atende só planos básicos.
- Não há API documentada para criar ou editar páginas do Loop. A alternativa proposta é o OneNote.
- Um fluxo de aprovação falha depois de 28 dias sem resposta.
- Colunas calculadas do SharePoint não podem ser somadas nos totais.

Verificado em 29/12/2026 na documentação e no fórum da Microsoft. Confirme antes de construir.
