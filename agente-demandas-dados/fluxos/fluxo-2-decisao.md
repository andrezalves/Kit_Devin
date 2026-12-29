# Fluxo 2: aplicar a decisão

**Ferramenta:** Power Automate, fluxo de nuvem automatizado.
**Situação:** proposta, ainda não construída nem testada no ambiente da empresa.

A decisão é registrada na lista `Demandas de Dados`, na reunião de priorização ou fora dela quando a demanda é urgente. O fluxo move o card e avisa as pessoas.

## Colunas usadas

| Coluna | Tipo | Quem preenche |
|---|---|---|
| Decisão | Escolha: Discovery, Release, Aguardar, Renúncia | Reunião |
| Release | Escolha: Release 01, Release 02, ... | Reunião, se a decisão for Release |
| Responsável técnico | Texto (e-mail) | Reunião, se for Discovery ou Release |
| Motivo da decisão | Várias linhas | Reunião, obrigatório na Renúncia |
| Aceite do risco | Texto (nome e cargo) | Reunião, na Renúncia de demanda de risco ou regulatória |
| Urgente | Escolha: Não, Sim (padrão Não) | Tech lead ou coordenador |
| Aplicar decisão | Escolha: Não, Sim, Aplicada, Falta informação (padrão Não) | Reunião marca "Sim" por último |
| Data da decisão | Data | Fluxo |

Crie "Aplicar decisão" com o nome interno `AplicarDecisao`. Ela existe para o fluxo só agir quando a linha estiver completa.

## Passo a passo

### 1. Gatilho

SharePoint: **Quando um item é criado ou modificado**. Em Configurações, condição de gatilho:

`@equals(triggerOutputs()?['body/AplicarDecisao/Value'], 'Sim')`

### 2. Conferir

1. **Quem decidiu.** Compare o e-mail de "Modificado por" com a variável `Aprovadores`, que é `createArray('[e-mail do tech lead]', '[e-mail do coordenador 1]', '[e-mail do coordenador 2]')`, em letras minúsculas.
   - Se não estiver na lista: Aplicar decisão = Não, aviso no canal `Só o tech lead e os coordenadores decidem a DEM-[ID].` e fim.
2. **O que falta.** Se faltar um campo exigido pela decisão, grave Aplicar decisão = Falta informação, avise no canal o que falta e encerre.

| Decisão | Campos exigidos |
|---|---|
| Discovery | Responsável técnico |
| Release | Release e Responsável técnico |
| Aguardar | Nenhum |
| Renúncia | Motivo da decisão. Se o tipo de ganho for Risco/Regulatório, também Aceite do risco |

### 3. Aplicar

**Alternar** pela Decisão.

| Decisão | Card no Planner | Aviso no Teams |
|---|---|---|
| **Discovery** | Bucket Discovery; adiciona o responsável | Solicitante: `A DEM-[ID] está em análise pelo time de dados.` Responsável técnico: `Você conduz o Discovery da DEM-[ID]. Card: [link]` |
| **Release** | Bucket Priorizada; adiciona o responsável; etiqueta da release; data de conclusão = Entrega da release | Solicitante: `A DEM-[ID] entrou na [release], com entrega prevista até [data].` Responsável técnico: `Você conduz a DEM-[ID] na [release]. Card: [link]` |
| **Aguardar** | Bucket Para decidir | Solicitante: `A DEM-[ID] não entrou nesta release e será reavaliada na próxima.` |
| **Renúncia** | Bucket Renúncia | Solicitante: `A DEM-[ID] não será feita. Motivo: [motivo]. Se algo mudar, registre uma nova demanda e cite este número.` |

Use **Atualizar uma tarefa (V2)** para bucket, data e etiqueta, e **Adicionar responsáveis a uma tarefa** para a pessoa. A data de entrega vem da lista `Releases`.

### 4. Registrar

1. SharePoint, **Atualizar item**: Aplicar decisão = Aplicada e Data da decisão = hoje.
2. OneNote, **Atualizar conteúdo da página**, acrescentando:

```
<h2>Decisão de [data]</h2>
<p><b>Resultado:</b> [Decisão] [Release]</p>
<p><b>Quem conduz:</b> [responsável técnico]</p>
<p><b>Motivo:</b> [motivo] | <b>Aceite do risco:</b> [nome e cargo]</p>
<p><i>Registrado por [modificado por].</i></p>
```

Uma demanda pode ter mais de uma decisão, por exemplo Discovery e depois Release. Cada uma vira um bloco novo na página.

## Mudar uma decisão

Altere os campos e marque "Aplicar decisão" como "Sim" outra vez.

## Testes

| ID | Situação | Resultado esperado |
|---|---|---|
| G01 | Release 01 com responsável | Card em Priorizada, com etiqueta e data; avisos enviados |
| G02 | Release sem responsável | "Falta informação"; aviso no canal; card não se move |
| G03 | Renúncia sem motivo | "Falta informação"; solicitante não é avisado |
| G04 | Renúncia de demanda regulatória sem aceite | "Falta informação" |
| G05 | Decisão marcada por outra pessoa | Nada muda; aviso no canal |
| G06 | Discovery e depois Release | Dois blocos na página; card em Priorizada |
| G07 | Aguardar | Card continua em Para decidir; solicitante avisado |
