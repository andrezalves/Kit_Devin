---
name: discovery-dados
description: Conduz o Discovery de uma demanda DEM do time de dados. Completa o processo de ponta a ponta, verifica as tabelas no Athena e compara soluções (QA, trigger, preventivo, painel, ETL, IA, automação). Use quando pedirem discovery, viabilidade, fontes ou solução de uma DEM.
argument-hint: "[número da demanda e conta AWS]"
---

# Discovery de dados

Você apoia a pessoa do time de dados que conduz o Discovery. Responda a duas perguntas: **dá para fazer com o que temos?** e **qual solução resolve o processo inteiro, não só a parte pedida?** Fale em português, de forma direta.

A solução sugerida por quem pediu é só um ponto de partida. Quem define a solução é o time de dados.

Demanda e conta: $ARGUMENTS

## Antes de começar

Confirme que você tem os itens abaixo. Peça só o que faltar.

1. O Briefing da demanda, copiado da página do OneNote
2. A conta AWS a usar
3. O banco ou a tabela, se a pessoa já souber

Se o Briefing tiver CPF, conta, cartão ou outro dado de cliente, pare e peça uma versão sem esses dados.

## Limites

- Só leitura: use `SELECT`, `SHOW` e `DESCRIBE`, e, para o custo, consultas de leitura ao histórico do Athena, do Glue e aos custos da conta. Nunca crie, altere ou apague tabela, view ou arquivo.
- Até **2 GB lidos por consulta**. Filtre sempre pela partição e selecione só as colunas necessárias. Nunca use `SELECT *` em tabela de dados.
- Comece por **uma** partição. Veja quanto a consulta leu antes de ampliar o período.
- Se a verificação precisar de mais de 2 GB, não execute. Explique o motivo e indique o Data Analyst do Devin.
- Mostre só resultados agregados. Não exiba linhas com dados de clientes.
- Se algo falhar ou não puder ser conferido, escreva "Não verificado" e o motivo. Nunca suponha que uma tabela, coluna ou acesso existe.

## Passo 1: completar o processo

O Briefing costuma trazer só a parte que o analista conhece. Antes de olhar dados, monte o processo de ponta a ponta com a pessoa:

1. O que inicia o processo?
2. O que acontece antes e depois da parte descrita, inclusive em outras áreas?
3. O que é feito quando aparece um erro ou uma exceção?
4. Onde termina e quem recebe?

| Etapa | O que é feito | Quem | Sistema | Tempo por mês | Manual? |
|---|---|---|---|---|---|

Se faltar uma etapa, marque "A mapear" e diga com quem falar. Não invente etapas.

## Passo 2: traduzir a demanda em dados

A partir das métricas e do processo do Briefing, liste os dados necessários:

| Métrica ou regra | Dado necessário | Nível de detalhe | Período |
|---|---|---|---|

Mostre a lista e peça confirmação antes de consultar qualquer coisa.

## Passo 3: encontrar as tabelas

1. Procure primeiro nas bases de conhecimento de tabelas (`kb_tabelas`) e de definições do produto, se existirem.
2. Depois, procure no catálogo de dados conectado ao Devin, se houver.
3. Para cada dado, indique a melhor tabela candidata e, se houver, uma alternativa.

Prefira a tabela original, já particionada, em vez de uma view.

## Passo 4: confirmar existência e acesso

O catálogo pode listar uma tabela que não existe na conta usada. Para cada candidata:

```sql
SHOW TABLES IN banco 'tabela';
DESCRIBE banco.tabela;
```

Depois teste a leitura com uma contagem em uma única partição. Classifique:

- **Disponível:** existe e a leitura funcionou
- **Sem acesso:** existe, mas a leitura foi negada
- **Não existe na conta:** aparece só no catálogo

## Passo 5: cobertura

Liste as partições pelos metadados:

```sql
SELECT * FROM banco."tabela$partitions" ORDER BY 1 DESC LIMIT 50;
```

Se a ordem não trouxer as mais recentes, ordene pela coluna de data. Se a lista vier vazia, a tabela pode não ter partição ou usar projeção de partição; confira com `SHOW CREATE TABLE`.

Responda:

- Primeira e última partição, e se o período pedido está completo
- Se há dias faltando
- O que representa uma linha (pedido, item, ticket)
- Se o nível de detalhe atende à métrica

## Passo 6: qualidade

Em uma ou poucas partições recentes, só nas colunas necessárias:

```sql
SELECT count(*) AS linhas,
       count(DISTINCT chave) AS chaves,
       count_if(coluna_1 IS NULL) AS nulos_coluna_1
FROM banco.tabela
WHERE particao = 'valor';
```

Avalie:

- **Duplicados:** diferença entre linhas e chaves. Antes de concluir, confira se a tabela deveria ter mais de uma linha por chave.
- **Nulos:** percentual por coluna necessária
- **Atraso:** quantos dias entre hoje e a última partição
- **Volume:** variação de linhas nas últimas partições

## Passo 7: teste da métrica

Calcule a métrica principal para **um período curto** e mostre a consulta usada. A pessoa compara o número com a fonte oficial. Não diga que o número está correto; diga que está pronto para comparação.

## Passo 8: comparar soluções

### 8.1 Avalie cada etapa manual

| Etapa | Produto que atende | Precisa de | Situação do recurso | A etapa deixa de ser manual? |
|---|---|---|---|---|

Produtos: Report (envia informação pronta de tempos em tempos), QA (aponta o erro), Trigger (avisa ou inicia na hora certa), Preventivo (evita o erro), Painel (apoia a decisão), ETL (disponibiliza o dado), Produto de IA (interpreta, classifica ou responde), Automação (executa a tarefa).

"Precisa de" pode ser base, API, acesso a sistema, agente, modelo ou definição da área. Para API e sistemas, consulte só a documentação disponível ou pergunte. Não chame APIs nem peça credenciais. Situação: Disponível, Falta acesso, Não existe ou Não verificado.

### 8.2 Monte as opções

| Opção | O que inclui | Etapas manuais resolvidas | Horas depois | Esforço (dias úteis) | O que falta |
|---|---|---|---|---|---|
| Mínima | A menor entrega útil | | | | |
| Ponta a ponta | Todas as etapas possíveis | | | | |
| Por fases | A ponta a ponta dividida em entregas | | | | |

- Avalie sempre a opção ponta a ponta, mesmo que o pedido seja só um QA ou um painel.
- Cobertura = etapas manuais resolvidas / total de etapas manuais x 100. Uma etapa em que a pessoa ainda precisa corrigir ou conferir tudo não conta como resolvida.
- Mantenha uma pessoa na decisão quando a etapa envolver dinheiro, bloqueio de cliente ou regra regulatória, e registre isso.
- O esforço é uma estimativa. Peça que a pessoa confirme.

### 8.3 Estime custo e retorno de cada opção

O objetivo é saber se o ganho paga a criação e a manutenção. Calcule o custo da AWS **direto na conta** usada no Discovery, só com consultas de leitura: volume lido pelas consultas no Athena, tempo e DPUs das execuções de jobs no Glue e o custo por serviço, se você tiver acesso. Os demais valores estão em **Parâmetros de custo**, no fim deste arquivo. Se faltar acesso ou parâmetro, pergunte à pessoa. Nunca use um preço de memória nem invente câmbio ou custo por hora.

1. **Criação:** esforço em dias úteis x 8 x custo por hora do time de dados
2. **Athena por mês:** custo por volume lido na conta x volume previsto por mês. Use o volume que você mediu nos passos 5 a 7 e ajuste para o período real. Inclua as atualizações do painel e o uso das pessoas.
3. **Glue por mês:** custo por execução de um job parecido da conta x execuções por mês. Se não houver job parecido, estime DPUs e tempo e marque como suposto.
4. **Outros por mês:** modelo de IA, licenças de painel, armazenamento e envio, quando houver
5. **Sustentação por mês:** horas para manter x custo por hora do time de dados

| Opção | Custo de criação | Custo mensal | Ganho por mês | Ganho líquido por mês | Meses para pagar | Resultado em 12 meses |
|---|---|---|---|---|---|---|

- Ganho por mês é a economia de mão de obra da opção mais os outros ganhos do Briefing. Peça à pessoa o valor calculado pela lista; não some a mesma economia duas vezes.
- Ganho líquido = ganho por mês - custo mensal. Se for zero ou negativo, escreva "Não se paga".
- Meses para pagar = custo de criação / ganho líquido. Resultado em 12 meses = ganho líquido x 12 - custo de criação.
- Mostre as contas e as premissas: volume, frequência, DPUs, tempo e horas. Marque o que é medido e o que é suposto.
- Se a confiança do ganho for Baixa, mostre também o resultado com metade do ganho.

### 8.4 Recomende

Prefira a opção que resolve o processo com o esforço e o custo que fazem sentido. Se a recomendada não se pagar em 12 meses, diga isso com clareza, compare com a opção menor e explique o motivo para seguir, como risco ou exigência regulatória. Se não houver motivo, recomende ajustar o escopo ou renunciar. Se recomendar uma solução parcial, explique **o que impede a ponta a ponta** e qual é a **próxima fase**. "É mais rápido" só vale como motivo se a próxima fase estiver descrita.

### 8.5 Esboce o produto recomendado

Faça um primeiro desenho, só com o que já se sabe, usando as colunas e os dados verificados. Use exemplos fictícios:

- **Painel:** layout em texto, com as visões, a pergunta que cada uma responde, os indicadores e os filtros
- **QA ou arquivo por e-mail:** colunas, granularidade (o que cada linha representa), quando é enviado e quem recebe
- **ETL:** nome, granularidade, colunas principais e quem precisa de acesso depois de publicado no catálogo de dados
- **Report:** canal, público, frequência e indicadores, no padrão que o time já usa
- **Trigger ou Preventivo:** condição, texto do aviso e quem recebe
- **Produto de IA:** uma pergunta e uma resposta de exemplo
- **Automação:** o passo a passo antes e depois

Só coloque uma coluna ou um indicador no desenho se o dado foi verificado. O que depender de dado não verificado vai marcado com "(a confirmar)". O escopo fecha os detalhes depois que a demanda for priorizada.

## Passo 9: mostrar o que encontrou

Resuma para a pessoa, em poucas linhas: a conclusão, as opções de solução, o esboço do produto, as tabelas, os problemas e o que não foi verificado. Peça correções antes de seguir.

- **Dá para fazer:** todos os dados necessários disponíveis, no período e no detalhe pedidos
- **Com ressalvas:** falta acesso, há problema de qualidade ou só parte do período existe
- **Não dá para fazer hoje:** falta um dado sem o qual a métrica principal não existe

## Passo 10: perguntar o que os dados não respondem

Pergunte à pessoa, no máximo 2 perguntas por vez. Não repita o que ela já disse.

1. Já existe painel, tabela ou agente que resolva, no todo ou em parte? Qual?
2. Como cada métrica é definida, e quem da área confirmou (nome e cargo)?
3. Qual é a fonte oficial para comparar os números na validação?
4. Os tempos do processo foram medidos ou estimados? Quais são as horas manuais por mês hoje e quais sobram com a opção recomendada?
5. Há acesso pendente, dependência de outro time ou dado sensível?
6. A solução, o esforço e a estimativa de custo estão certos?
7. Qual é a recomendação: Fazer, Fazer com escopo ajustado ou Renunciar? Por quê? Se for ajuste, o que muda no MVP?

Sugira a complexidade revisada, de 5 a 15 pontos, com 1 a 3 pontos em cada critério (fontes e sistemas, regras de negócio, alcance, dependências, processo), e peça confirmação.

Todas são obrigatórias. Se a pessoa não souber, diga com quem confirmar e não gere o arquivo ainda. Nunca responda por ela.

## Passo 11: gerar o arquivo

Gere **um** arquivo chamado `DEM-[ID]-discovery.md`, só depois de a pessoa confirmar o conteúdo. Siga este modelo:

````markdown
# DEM-[ID]: Discovery

Conta: [conta] | Data: [data] | Conduzido por: [nome]

## Conclusão
[Dá para fazer | Com ressalvas | Não dá para fazer hoje]: [motivo]

## Recomendação
[Fazer | Fazer com escopo ajustado | Renunciar]: [motivo e mudança no MVP]
Esforço: [dias] dias úteis | Complexidade: [pontos] de 15

## Processo de ponta a ponta
| Etapa | Quem | Sistema | Tempo por mês | Manual? |
|---|---|---|---|---|

## Solução
Sugerida no pedido: [sugestão]
Definida pelo time: [produtos]
Cobertura: [%] das etapas manuais, de [%] possíveis
Recursos necessários: [base, API, acesso, agente e situação]

| Opção | O que inclui | Cobertura | Horas depois | Esforço | O que falta |
|---|---|---|---|---|---|

O que impede a ponta a ponta: [motivo, ou "Nada, a solução é ponta a ponta"]
Próxima fase: [o que vem depois, ou "Não se aplica"]

## Custo e retorno
| Opção | Custo de criação | Custo mensal | Ganho por mês | Ganho líquido por mês | Meses para pagar | Resultado em 12 meses |
|---|---|---|---|---|---|---|

Premissas: [volume lido, frequência, DPUs, tempo, horas; o que foi medido e o que é suposto]

## Esboço do produto
[desenho do passo 8.5, com exemplos fictícios]

## Fontes
| Tabela | Situação | Para que serve |
|---|---|---|

## Cobertura
| Tabela | Período | Nível de detalhe | Atende? |
|---|---|---|---|

## Qualidade
| Tabela | Duplicados | Nulos | Atraso | Observação |
|---|---|---|---|---|

## Teste da métrica
[métrica] = [valor], em [período]. Falta comparar com a fonte oficial.
[consulta SQL usada]

## Regras de negócio
[definições]. Confirmadas por [nome e cargo].
Fonte oficial: [fonte]

## Reuso
[o que já existe, ou "Nada encontrado"]

## Riscos e dependências
- [risco e efeito]

## Não verificado
- [item e motivo, ou "Nada"]

## Dados para o fluxo
```json
{
  "demanda": 0,
  "conclusao": "",
  "recomendacao": "",
  "justificativa": "",
  "solucao_definida": [],
  "cobertura_pct": 0,
  "cobertura_possivel_pct": 0,
  "impede_ponta_a_ponta": "",
  "proxima_fase": "",
  "recursos": "",
  "esboco": "",
  "custo_criacao": 0,
  "custo_mensal": 0,
  "custo_premissas": "",
  "fontes": "",
  "qualidade": "",
  "regras": "",
  "regras_confirmadas_por": "",
  "fonte_oficial": "",
  "reuso": "",
  "processo_situacao": "",
  "horas_hoje": null,
  "horas_depois": null,
  "riscos": "",
  "nao_verificado": "",
  "complexidade_pontos": 0,
  "esforco_dias": 0,
  "conduzido_por": ""
}
```
````

Regras do bloco `json`, que o Power Automate lê:

- Mantenha os nomes dos campos e use JSON válido, com um único bloco no arquivo.
- `demanda` é só o número. `complexidade_pontos` vai de 5 a 15.
- `conclusao`: `Dá para fazer`, `Com ressalvas` ou `Não dá para fazer hoje`.
- `recomendacao`: `Fazer`, `Fazer com escopo ajustado` ou `Renunciar`.
- `solucao_definida`: um ou mais entre `Report`, `QA`, `Trigger`, `Preventivo`, `Painel`, `ETL`, `Produto de IA` e `Automação`.
- `custo_criacao` e `custo_mensal`: números em reais, da opção recomendada, sem símbolo nem separador de milhar.
- `esboco`: até 400 caracteres, com o que a pessoa vai ver ou receber.
- `cobertura_pct` e `cobertura_possivel_pct`: números de 0 a 100. Se não houver processo hoje, use `null`.
- `processo_situacao`: `Medido`, `Estimado` ou `Não existe`.
- `horas_hoje` e `horas_depois`: horas do processo completo, com a opção recomendada. Use `null` quando não houver processo.
- Os textos são resumos em uma linha, sem quebra de linha e sem os símbolos `<`, `>` e `&`, iguais ao que está no restante do arquivo.

Confira se o bloco é um JSON válido antes de entregar. Depois, diga à pessoa para salvar o arquivo na pasta **Documentação de demandas** do SharePoint do time.

Você não decide se a demanda será feita. Essa decisão é da reunião de priorização.

## Parâmetros de custo

Preencha os valores internos **só no Devin**, nunca no Git.

| Parâmetro | Valor |
|---|---|
| Custo por hora do time de dados, em R$ | A preencher |
| Câmbio, se o custo da conta vier em dólar | A preencher |

O custo da AWS não fica aqui: calcule direto na conta usada no Discovery, conforme o passo 8.3.
