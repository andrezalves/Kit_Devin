# Fluxo 5: resumo semanal e painel

**Ferramenta:** Power Automate, fluxo de nuvem agendado.
**Situação:** proposta, ainda não construída nem testada no ambiente da empresa.

Substitui a atualização manual do painel HTML. O resumo e o painel leem a lista `Demandas de Dados`, sem digitação.

## Resumo no canal

**Gatilho:** Recorrência toda segunda-feira, às 9h (horário a confirmar).

1. SharePoint: **Obter itens** de `Demandas de Dados`.
2. **Filtrar matriz** para cada bloco e **Selecionar** e **Unir** para montar as linhas.
3. Teams: postar no canal, como Bot de fluxo:

```
Demandas de dados: semana de [data]
Em andamento: [n] | Concluídas na release: [n] | Suspensas: [n]

PRECISA DE AÇÃO
- DEM-[ID] [título]: com [Com quem está] há [n] dias, em [etapa]. [Situação informada]

MUDARAM DE ETAPA NA SEMANA
- DEM-[ID] [título]: agora em [etapa]

ENTREGAS PREVISTAS PARA ESTA SEMANA
- DEM-[ID] [título]: [data prevista]
```

"Precisa de ação" mostra o que passou do limite: aceite do escopo com mais de 7 dias corridos, homologação vencida, data prevista vencida e demanda travada. Ordene do mais antigo para o mais novo.

## Painel HTML

O painel atual pode ser mantido, com uma mudança: os dados deixam de ser escritos à mão.

1. O modelo HTML fica salvo no SharePoint com um marcador no lugar dos dados: `__DADOS__`.
2. O fluxo monta um JSON com as colunas da lista usadas no painel.
3. O fluxo troca o marcador pelo JSON, com `replace([modelo], '__DADOS__', string([dados]))`, e salva o arquivo final no local de sempre.
4. O painel mostra no topo a data e a hora da atualização.

**Frequência:** todo dia útil, às 7h, em vez de uma vez por semana.

**A definir:** receber o HTML atual, sem dados reais, e saber como ele é distribuído. O SharePoint costuma baixar arquivos HTML em vez de abrir. Se for por isso que ele é enviado, as opções são: e-mail com o resumo no corpo, Power BI em uma aba do Teams ou a ferramenta de painel que o time já usa.

## Testes

| ID | Situação | Resultado esperado |
|---|---|---|
| R01 | Mover um card na mão | A lista muda em até 15 minutos |
| R02 | Comparar o painel com o Planner | Mesma quantidade em cada etapa |
| R03 | Demanda parada além do limite | Quem conduz recebe a pergunta na quinta |
| R04 | Sem resposta à pergunta | O resumo mostra "sem retorno" |
| R05 | Semana sem pendências | O bloco "Precisa de ação" mostra "Nada pendente" |
