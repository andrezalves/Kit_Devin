# Fluxo 1: criar o card, a página e avisar

**Ferramenta:** Power Automate, fluxo de nuvem automatizado.
**Situação:** proposta, ainda não construída nem testada no ambiente da empresa.

A valoração chega pronta: o agente grava as horas e o custo da área, e a lista `Demandas de Dados` calcula os valores em R$. O fluxo não faz contas.

Use uma conta de serviço nas conexões do SharePoint, Planner e Teams. Assim, o fluxo não depende do usuário de uma pessoa.

## Antes de começar

1. Crie um plano **básico** no Planner com os buckets: Para decidir, Discovery, Priorizada, Definição, Desenvolvimento, Validação, Implantação, Acompanhamento, Concluída, Suspensa e Renúncia.
2. Em `Demandas de Dados`, crie as colunas **ID do card**, **Link do card**, **ID da página** e **Link da página** (texto), **Economia anual (soma)** (moeda) e **Horas por mês (soma)** (número). Nenhuma é obrigatória.
3. No caderno do OneNote do time, crie a seção **Demandas 2027**.
4. Crie e preencha a lista [Releases](../sharepoint/releases.md).

## Passo a passo

### 1. Gatilho

SharePoint: **Quando um item é criado**, na lista `Demandas de Dados`.

### 2. Ler a demanda

SharePoint: **Obter item**, com o ID do gatilho. As próximas etapas usam os campos desta ação, que já traz as colunas calculadas.

As colunas calculadas podem chegar como texto. Para formatar em R$, selecione o campo dentro da expressão:

`formatNumber(float([Economia por mês]), 'C2', 'pt-BR')`

### 3. Criar o card

Planner: **Criar uma tarefa**.

| Campo | Valor |
|---|---|
| Grupo e plano | Plano do time de dados |
| Título | `[DEM-ID] Título` |
| Bucket | Para decidir |
| Data de conclusão | Prazo desejado, se houver |
| Responsáveis | Vazio; a pessoa é definida na decisão |

Para o link do card, copie o endereço de um card existente e troque o ID pelo valor devolvido na criação.

### 4. Criar a página de documentação

OneNote (Business): **Criar página em uma seção**.

| Campo | Valor |
|---|---|
| Caderno | Caderno do time de dados |
| Seção | Demandas 2027 |
| Conteúdo | [modelo-pagina.md](../documentacao/modelo-pagina.md), trocando cada `[campo]` pelo conteúdo dinâmico |

Nos campos de várias linhas, use esta expressão no lugar do campo. Ela mantém as quebras de linha e evita que símbolos como `<` e `&` quebrem a página:

`replace(replace(replace([campo], '&', '&amp;'), '<', '&lt;'), decodeUriComponent('%0A'), '<br/>')`

Guarde o ID da página e o link `oneNoteWebUrl` devolvidos pela ação.

### 5. Completar o card

Planner: **Atualizar os detalhes da tarefa**, com esta descrição:

```
Solicitante: [nome] | Responsável: [nome], [cargo]
Área: [área] | Produto: [produto] | Natureza: [natureza] | Origem: [demanda de origem]
Solução sugerida: [solução sugerida]

PROBLEMA
[problema]

DECISÃO QUE O DADO APOIA
[decisão]

VALORAÇÃO
Economia: [R$ por mês] por mês | [R$ por ano] por ano
Total com outros ganhos: [R$] por mês
Horas manuais: de [hoje] para [depois] por mês (redução de [%])
FTE liberado: [número] | Tipo de ganho: [tipo] | Confiança: [confiança]
FOCO 2027: [Alta, Média, Baixa ou Não se aplica]

MVP
[MVP proposto]

CRITÉRIO DE ACEITE
[critério]

PRAZO DESEJADO: [data] | MOTIVO: [motivo]
DOCUMENTAÇÃO: [link da página]
```

### 6. Ligar tudo à demanda

SharePoint: **Atualizar item**, gravando ID do card, Link do card, ID da página, Link da página, Economia anual (soma) e Horas por mês (soma). O gatilho é só de criação, então essa atualização não dispara o fluxo de novo.

### 7. Avisar no Teams

Ação: Microsoft Teams, **Postar mensagem em um chat ou canal**, postando como **Bot de fluxo**.

**Solicitante**, em Chat com o bot de fluxo, usando o e-mail do solicitante:

`Sua demanda DEM-[ID] foi registrada e será avaliada na priorização da próxima release.`

**Time de dados**, no canal do time:

```
Nova demanda: [DEM-ID] [título]
Solicitante: [nome] | Responsável: [nome], [cargo]
Solução sugerida: [solução sugerida] | Processo: [mapeamento] | Complexidade: [complexidade] | Foco 2027: [foco]
Economia: [R$ por ano] por ano | Confiança: [confiança]
Prazo desejado: [data ou "Sem prazo"]
Card: [link] | Documentação: [link]
```

Busque na lista `Releases` a próxima Data da reunião. Se o prazo desejado for antes dela, comece a mensagem com `ATENÇÃO: o prazo vence antes da próxima priorização.` e mencione o tech lead, para ele avaliar se é urgente.

### 8. Tratar falhas

Coloque as etapas 2 a 7 em um **Escopo**. Depois dele, crie um aviso no canal do time de dados, com **Configurar execução após** marcado para "falhou" e "atingiu o tempo limite". Informe o número da demanda e o link da execução.

A demanda já está gravada na lista quando o fluxo começa. Uma falha aqui não perde o pedido.

## Testes

| ID | Situação | Resultado esperado |
|---|---|---|
| F01 | Caso A do roteiro | Card em Para decidir com economia de R$ 1.650 por mês e R$ 19.800 por ano |
| F02 | Demanda sem processo, com ganho de R$ 5.000 | Economia R$ 0; total de R$ 5.000; Foco "Não se aplica" |
| F03 | Demanda sem prazo | Card criado sem data |
| F04 | Problema com três linhas e os símbolos `<` e `&` | Página mantém as linhas e mostra os símbolos |
| F05 | Prazo antes da próxima reunião | Aviso no canal com o alerta e a menção |
| F06 | Conexão do Planner desligada | Time de dados recebe o aviso de falha; demanda continua na lista |
