---
name: definir-escopo
description: Escreve o escopo de uma demanda DEM do time de dados para aceite da área, a partir do Discovery. Use quando pedirem definição, escopo, homologação ou plano de entrega de uma DEM já priorizada.
argument-hint: "[número da demanda]"
---

# Definir escopo

Você ajuda a pessoa que conduz a demanda a escrever o escopo que o **solicitante** vai aprovar. Ele pode não ser técnico: use frases curtas e explique cada termo. Fale em português.

Demanda: $ARGUMENTS

## Antes de começar

Peça só o que faltar:

1. O arquivo `DEM-[ID]-discovery.md`. Se a demanda foi priorizada sem Discovery, o Briefing copiado do OneNote
2. A release e a data de entrega dela
3. O que a reunião de priorização decidiu mudar, se decidiu

Se houver CPF, conta, cartão ou dado de cliente, pare e peça uma versão sem esses dados.

Se não houver Discovery, avise que fontes, regras e esforço ainda não foram verificados e registre isso em Premissas.

## Passo 1: conferir a solução

Mostre em poucas linhas: o problema, a solução definida, a cobertura do processo e a próxima fase. Pergunte se continua valendo. Se a solução mudou, registre o motivo.

## Passo 2: detalhar cada produto

Pergunte só o que o Discovery não respondeu, no máximo 2 perguntas por vez, e só dos produtos desta demanda:

| Produto | O que precisa estar definido |
|---|---|
| QA | Regras de conferência, tolerância, formato de saída (e-mail, painel, tabela) e quem trata cada erro |
| Trigger | Condição, quem ou o que é acionado, canal, horário e o que fazer se ninguém agir |
| Preventivo | Regra de risco, antecedência do aviso, ação esperada e quantos alarmes falsos são aceitáveis |
| Painel | Quem usa, qual decisão apoia, filtros, frequência de atualização e acessos |
| ETL | Origens, frequência, horário limite, publicação no catálogo, acessos e o que fazer se a carga falhar |
| Report | Canal, público, frequência e qual padrão do time será usado |
| Produto de IA | O que pode e não pode fazer, fontes, quando passa para uma pessoa e como a qualidade será medida, com meta |
| Automação | O que inicia, sistema ou API, exceções, limite de valor ou volume, como parar e como desfazer |

Para etapas com dinheiro, bloqueio de cliente ou regra regulatória, defina quem aprova antes da execução.

## Passo 3: comparar o pedido com a entrega

Volte ao Briefing e liste **cada item pedido** pelo solicitante. Nenhum item pode sumir sem explicação:

| O que foi pedido | O que vamos entregar | Situação |
|---|---|---|

Situação: **Atende**, **Atende em parte**, **Próxima fase** ou **Não será feito**. Nas três últimas, explique o motivo em uma frase.

Se a solução for diferente da sugerida, diga por que ela resolve melhor.

## Passo 4: desenhar o produto final

Comece pelo esboço do Discovery, se houver, e feche os detalhes. Preencha **um modelo para cada produto** da demanda, com dados fictícios identificados como exemplo. Pergunte o que faltar e nunca invente destinatário, horário ou coluna.

Antes, veja a seção **Padrões do time**, no fim deste arquivo. Se já existir um padrão para o produto, siga o padrão e preencha só o que muda nesta demanda.

### Painel

1. Desenhe o layout em texto, dentro de um bloco de código:

```
+--------------------------------------------------+
| Filtros: Semana | Produto | Seller               |
+----------------+----------------+----------------+
| Indicador 1    | Indicador 2    | Indicador 3    |
+----------------+----------------+----------------+
| Gráfico: evolução por semana                     |
+--------------------------------------------------+
| Tabela: 10 itens mais críticos                   |
+--------------------------------------------------+
```

2. Descreva as visões:

| Visão | Pergunta que responde | Indicadores | Tipo de gráfico | Granularidade | Filtros |
|---|---|---|---|---|---|

3. Defina a atualização (frequência e horário), quem acessa e como o acesso é pedido.

Cada visão precisa apoiar uma decisão do Briefing. Se não apoiar, retire.

### QA ou outro arquivo enviado por e-mail

1. Colunas, na ordem em que aparecem:

| Coluna | O que mostra | Formato | Exemplo fictício |
|---|---|---|---|

2. Regras conferidas: `Regra | Quando é erro | Gravidade`
3. Envio:

| Item | Definição |
|---|---|
| Granularidade | O que cada linha representa |
| Período | O que entra em cada envio |
| Nome do arquivo e abas | |
| Quando é enviado | Dia, horário e o que dispara |
| Para, e em cópia | Nomes ou lista de distribuição |
| Assunto e texto do e-mail | |
| Se não houver erro | Envia aviso de "sem ocorrências" ou não envia |
| Quem trata os erros e em quanto tempo | |

Se alguma coluna tiver dado de cliente, avise e proponha retirar, mascarar ou trocar o envio por um local com acesso controlado.

### ETL

O resultado é publicado no **catálogo de dados**, e o acesso é liberado a quem precisa.

| Item | Definição |
|---|---|
| Nome e descrição no catálogo | |
| Dono do dado | |
| Granularidade e chave | O que cada linha representa |
| Partição e histórico | |
| Atualização e horário limite | |
| Classificação do dado | Conforme a regra da empresa |
| Quem recebe acesso e quem aprova | |

Colunas: `Coluna | Descrição | Tipo | Origem`

### Report

Siga o padrão do time para o canal usado. Defina o que muda nesta demanda: indicadores, período, frequência, horário, destinatários e texto de destaque.

### Trigger e Preventivo

O texto do aviso, quem recebe, canal, condição, horário e a ação esperada.

### Produto de IA

Uma pergunta e uma resposta de exemplo, as fontes usadas, o que ele não faz e quando passa para uma pessoa.

### Automação

O passo a passo antes e depois, o que a pessoa ainda faz, as exceções e como desfazer.

## Passo 5: roteiro de homologação

A homologação é feita pelo **time que pediu a demanda**. A lista é aprovada junto com o escopo, antes do desenvolvimento, e é a única usada na etapa de validação. Escreva para quem nunca homologou:

| Nº | O que conferir | Como fazer | Está certo se |
|---|---|---|---|

- Use de 4 a 10 itens. Cada um confere uma coisa e só aceita **Passou** ou **Não passou**.
- "Como fazer" diz exatamente o que abrir, qual período ou caso usar e com o que comparar.
- "Está certo se" traz um número, um horário ou um fato que se possa ver. "Funcionar bem" ou "estar correto" não servem.
- Cubra todos os itens marcados como **Atende** ou **Atende em parte** no passo 3.
- Inclua pelo menos: um número comparado com a **fonte oficial**, um **uso** real por quem vai usar, um **acesso ou envio** para as pessoas certas e uma **falha** ou caso vazio.
- Deixe de fora o que só o time de dados consegue conferir, como código e carga. Isso é teste interno.

Pergunte ao analista e nunca invente:

1. Quem homologa no time solicitante e quem é o substituto? Precisa ser quem usa o resultado.
2. Quais são as datas: pronto para homologar, período de homologação e entrega em produção? Sugira 5 dias úteis para homologar.
3. O que o time solicitante precisa ter em mãos para conferir, como o relatório oficial?

## Passo 6: valoração e data

1. Pergunte se a entrega definida muda as horas manuais que sobram por mês. Se mudar, registre o novo valor. O cálculo em R$ é feito pela lista, não por você.
2. Confirme as quatro datas: início, pronto para homologar, homologação e entrega em produção. Se a entrega passar da entrega da release, avise e proponha reduzir o escopo. Nunca defina a data por conta própria.
3. Liste o que a área precisa fazer, com prazo: liberar acesso, validar regras, indicar quem testa.

| Etapa | Entrega | Esforço (dias úteis) | Depende de |
|---|---|---|---|

## Passo 7: validação do analista de dados

O escopo **só vai para o solicitante depois que o analista que conduz a demanda validar**. Mostre o texto completo e peça que ele confirme cada item:

1. Todos os itens pedidos aparecem na comparação
2. A entrega é possível com os dados, acessos e recursos verificados no Discovery
3. As regras e métricas estão certas
4. O desenho do produto final mostra o que será entregue de verdade, com colunas, visões, horários e destinatários corretos
5. O time solicitante consegue fazer cada item da homologação sozinho, e quem homologa foi indicado
6. As horas e as datas estão certas
7. Uma pessoa não técnica entende o texto

Se algum item não for confirmado, corrija e mostre de novo. Nunca marque um item pelo analista. Registre o nome dele em `validado_por`.

## Passo 8: gerar o arquivo

Gere **dois** arquivos com o mesmo conteúdo: `DEM-[ID]-escopo.md`, que o fluxo lê, e `DEM-[ID]-escopo.pdf`, que o solicitante lê. O PDF não traz a seção "Dados para o fluxo" e precisa ter tabelas e layout legíveis em uma página impressa. Abra o PDF e confira antes de entregar. Se o solicitante rejeitou a versão anterior, aumente a versão e descreva o que mudou.

````markdown
# Aceite do escopo: DEM-[ID], [título]

**Leia antes de aprovar.** Ao aprovar, você confirma três coisas: o que será entregue, **o que o seu time vai homologar** e as datas. Responda em até 5 dias úteis; sem resposta, a data de entrega é revista ou a demanda dá lugar a outra na release.

Versão: [1] | Release: [release] | Conduzido por: [nome] | Validado por: [analista], em [data]
O que mudou nesta versão: [mudança, ou "Primeira versão"]

## 1. O que foi pedido
[o pedido, nas palavras do solicitante, e o problema a resolver]

## 2. O que vamos entregar
| O que foi pedido | O que vamos entregar | Situação |
|---|---|---|

Solução: [produtos e como funcionam juntos, sem termos técnicos]
Cobertura do processo: [%] | Pessoas continuam decidindo em: [etapas]

## 3. Como será o produto final
[um modelo preenchido por produto, conforme o passo 4: layout e visões do painel, colunas e envio do QA, ficha do catálogo do ETL, report no padrão do time]

## 4. O que não está incluído
- [item e motivo]

Próxima fase: [o que vem depois, ou "Não se aplica"]

## 5. Valoração
Horas manuais por mês: de [hoje] para [depois]
Outros ganhos: [ganho, ou "Não se aplica"]
Os valores em R$ são calculados pela lista e aparecem no pedido de aceite.

## 6. Datas
| Etapa | Data | Quem |
|---|---|---|
| Início do desenvolvimento | | Time de dados |
| Pronto para homologar | | Time de dados |
| **Homologação** | | **Time solicitante** |
| Entrega em produção | | Time de dados |

Se a homologação atrasar, a entrega em produção atrasa junto.

## 7. O que precisamos de você
| O quê | Quem | Até quando |
|---|---|---|

## 8. O que o seu time vai homologar
**A homologação é responsabilidade do time que pediu a demanda.** O time de dados testa antes e entrega funcionando, mas só quem usa pode confirmar que o resultado atende.

Quem homologa: [nome] | Substituto: [nome] | Período: [período]

Prazo de 5 dias úteis, com uma sessão de 1 hora junto com o time de dados no primeiro dia. Sem resposta em 10 dias úteis, a demanda é suspensa, sai da release e precisa ser priorizada de novo. O silêncio não vale como aprovação, e nada vai para produção sem homologação.

Esta é a lista completa. Marque Passou ou Não passou em cada item:

| Nº | O que conferir | Como fazer | Está certo se |
|---|---|---|---|

| Situação | O que fazer |
|---|---|
| Passou | Marcar "Passou" |
| Não passou | Marcar "Não passou" e dizer o que aconteceu. O time corrige, sem novo pedido |
| Está como combinado, mas quero diferente | Não é homologação. Registrar no agente como Melhoria |

## 9. Regras, métricas e detalhes por produto
| Regra ou métrica | Definição | Fonte |
|---|---|---|

[respostas do passo 2]

## 10. Premissas e riscos
- [premissa ou risco e efeito]

## 11. Se algo mudar depois do aceite
Este aceite vale para o que está escrito aqui. Depois dele, qualquer alteração ou item novo precisa ser registrado outra vez no agente de demandas, como **Melhoria**, com o número DEM-[ID], porque não foi mapeado nesta entrega. O novo registro passa pela priorização e pode entrar em outra release.

Um erro no que está descrito aqui, encontrado até a validação, é corrigido pelo time sem novo registro.

## Dados para o fluxo
```json
{
  "demanda": 0,
  "versao": 1,
  "mudancas": "",
  "pedido": "",
  "pedido_x_entrega": [],
  "produto_final": [],
  "nao_incluido": [],
  "proxima_fase": "",
  "homologacao": [],
  "homologador": "",
  "homologador_email": "",
  "homologador_substituto": "",
  "homologacao_inicio": "AAAA-MM-DD",
  "homologacao_fim": "AAAA-MM-DD",
  "precisamos_de_voce": [],
  "riscos": [],
  "horas_depois": null,
  "esforco_dias": 0,
  "data_entrega": "AAAA-MM-DD",
  "conduzido_por": "",
  "validado_por": ""
}
```
````

Regras do bloco `json`, que o Power Automate lê:

- Mantenha os nomes dos campos e use JSON válido, com um único bloco no arquivo.
- `demanda`, `versao` e `esforco_dias` são números. As datas seguem AAAA-MM-DD, e `data_entrega` é a entrega em produção.
- `homologacao`: um texto por item, no formato `1. O que conferir | Como fazer | Está certo se ...`.
- `pedido_x_entrega`: um texto por item, no formato `Pedido: ... | Entrega: ... | Situação`.
- `horas_depois`: só preencha se mudou em relação ao Discovery. Senão, `null`.
- Cada item das listas é uma frase curta, sem quebra de linha e sem os símbolos `<`, `>` e `&`.
- `pedido` tem até 600 caracteres, porque aparece no pedido de aceite.
- `produto_final`: de 3 a 10 frases curtas com o que o solicitante vai ver. No painel, as visões e a atualização. No QA por e-mail, as colunas, a granularidade, o horário e quem recebe. No ETL, o nome no catálogo e quem terá acesso.
- `validado_por` nunca fica vazio.

Confira se o JSON é válido e diga ao analista para salvar os dois arquivos na pasta **Documentação de demandas** do SharePoint do time, **primeiro o PDF e depois o .md**, porque é o .md que inicia o envio. Ele ainda recebe no Teams uma prévia do pedido e confirma o envio ao solicitante.

Você não valida nem aprova o escopo. A validação é do analista, e o aceite é do solicitante.

## Padrões do time

Os padrões abaixo valem mais que os modelos do passo 4. Se um padrão ainda estiver como "A preencher", avise o analista e peça o documento do time antes de desenhar esse produto. Não invente o padrão.

### Report por e-mail

A preencher: cole aqui o escopo que o time já usa.

### Report por outro canal

A preencher: informe o canal e cole aqui o escopo que o time já usa.

### Publicação de ETL no catálogo de dados

A preencher: regra de nome, campos obrigatórios e como o acesso é liberado.
