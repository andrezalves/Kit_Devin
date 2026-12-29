# Fluxo 4: documentar as etapas

Para montar só o aceite do escopo, passo a passo, veja o [guia do aceite](guia-aceite-do-escopo.md).

**Ferramenta:** Power Automate, fluxo de nuvem automatizado.
**Situação:** proposta, ainda não construída nem testada no ambiente da empresa.

Lê os arquivos .md gerados pelo Devin, atualiza a lista e o OneNote e avança o card. O nome do arquivo define a etapa:

| Arquivo | Etapa | O que o fluxo faz no fim |
|---|---|---|
| `DEM-[ID]-discovery.md` | Discovery | Devolve o card para Para decidir |
| `DEM-[ID]-escopo.md` | Definição | Pede o aceite; se aprovado, move para Desenvolvimento |

As próximas etapas entram no mesmo fluxo, com um novo nome de arquivo.

## Antes de começar

1. Crie a pasta **Documentação de demandas** na biblioteca do SharePoint do time. Só o time de dados deve ter escrita.
2. Crie em `Demandas de Dados` as colunas do Discovery e estas: **Versão do escopo** (número), **Escopo aceito por** (texto), **Escopo aceito em** (data), **Data prevista** (data).

## Passo a passo

### 1. Gatilho

SharePoint: **Quando um arquivo é criado ou modificado (somente propriedades)**, na pasta Documentação de demandas. Condição de gatilho, com o nome do arquivo:

`@startsWith(triggerOutputs()?['body/{FilenameWithExtension}'], 'DEM-')`

### 2. Ler o arquivo

1. SharePoint: **Obter conteúdo do arquivo**. Renomeie para `Obter_conteudo`.
2. **Compor**, com o nome `Texto`: `base64ToString(outputs('Obter_conteudo')?['body/$content'])`

   Se essa expressão falhar, use `string(outputs('Obter_conteudo')?['body'])`. O formato pode variar conforme o tipo do arquivo.
3. **Compor**, com o nome `Dados`:

   ```
   json(trim(first(split(last(split(outputs('Texto'), '```json')), '```'))))
   ```

4. SharePoint: **Obter item**, com o ID `outputs('Dados')?['demanda']`.
5. **Condição:** o nome do arquivo começa com `DEM-` seguido desse ID e de um hífen. Se não, avise e encerre.

Se a leitura falhar, avise quem salvou o arquivo: `Não consegui ler o [arquivo]. Peça ao Devin para gerar de novo com o bloco json válido.` Nada muda na demanda.

### 3. Alternar pela etapa

Use `if(endsWith([nome do arquivo], '-discovery.md'), 'discovery', if(endsWith([nome do arquivo], '-escopo.md'), 'escopo', 'outro'))`.

## Caso Discovery

1. **Atualizar item:**

   | Coluna | Campo do arquivo |
   |---|---|
   | Solução definida | solucao_definida |
   | Cobertura da solução e Cobertura possível | cobertura_pct e cobertura_possivel_pct |
   | O que impede ponta a ponta | impede_ponta_a_ponta |
   | Próxima fase | proxima_fase |
   | Recursos necessários | recursos |
   | Recomendação e Justificativa do Discovery | recomendacao e justificativa |
   | Esforço | esforco_dias |
   | Custo de criação, Custo mensal e Premissas do custo | custo_criacao, custo_mensal e custo_premissas |
   | Pontos de complexidade | complexidade_pontos |
   | Horas manuais hoje e depois | horas_hoje e horas_depois, só quando não forem `null` |
   | Confiança | Alta se processo_situacao for Medido; Média se for Estimado; sem mudança se for Não existe |
   | Discovery feito | Sim |
   | Aplicar decisão | Não |

2. **Obter item** outra vez, para ler os valores recalculados, e atualizar Economia anual (soma) e Horas por mês (soma).
3. OneNote: acrescentar a seção 2.

   ```
   <h1>2. Discovery</h1>
   <p><b>Conclusão:</b> [conclusao] | <b>Recomendação:</b> [recomendacao]</p>
   <p><b>Por quê:</b> [justificativa]</p>
   <p><b>Solução:</b> [solucao_definida] | <b>Cobertura:</b> [cobertura_pct]% de [cobertura_possivel_pct]% possíveis</p>
   <p><b>Esboço do produto:</b> [esboco]</p>
   <p><b>O que impede a ponta a ponta:</b> [impede_ponta_a_ponta] | <b>Próxima fase:</b> [proxima_fase]</p>
   <p><b>Fontes:</b> [fontes]<br/><b>Qualidade:</b> [qualidade]<br/><b>Recursos:</b> [recursos]</p>
   <p><b>Reuso:</b> [reuso]<br/><b>Regras:</b> [regras], confirmadas por [regras_confirmadas_por]. <b>Fonte oficial:</b> [fonte_oficial]</p>
   <p><b>Riscos:</b> [riscos]<br/><b>Não verificado:</b> [nao_verificado]</p>
   <p><b>Custo de criação:</b> [custo_criacao] | <b>Custo mensal:</b> [custo_mensal] | <b>Meses para pagar:</b> [Meses para pagar] | <b>Resultado em 12 meses:</b> [Resultado em 12 meses]</p>
   <p><b>Esforço:</b> [esforco_dias] dias úteis | <b>Complexidade:</b> [complexidade_pontos] de 15</p>
   <p><a href="[link do arquivo]">Documento completo</a> | <i>Conduzido por [conduzido_por], em [data].</i></p>
   ```

4. Planner: mover o card para **Para decidir**.
5. Teams, no canal: `Discovery da DEM-[ID] concluído. Recomendação: [recomendacao]. Solução: [solucao_definida].` Se Urgente for Sim, mencionar o tech lead e os coordenadores para decidir já.
6. Teams, para o solicitante: `A análise da DEM-[ID] foi concluída e será avaliada na próxima priorização.`

## Caso Escopo

### 1. Preparar

1. **Conferir a situação.** Se Escopo aceito em já estiver preenchido, avise quem salvou e encerre: `O escopo da DEM-[ID] já foi aceito. Mudanças precisam ser registradas no agente como Melhoria.`
2. **Conferir a validação.** Se `validado_por` estiver vazio, avise quem salvou e encerre.
3. **Atualizar item:** Versão do escopo, Data prevista, Esforço, Homologador, E-mail do homologador, Início e Fim da homologação. Se `horas_depois` não for `null`, atualizar Horas manuais depois.
4. **Obter item** outra vez, para ler a valoração recalculada, e atualizar Economia anual (soma) e Horas por mês (soma).
5. Se `data_entrega` for depois da Entrega da release, avisar no canal: `A data da DEM-[ID] passa da [release]. Avaliar com quem conduz.` O fluxo continua.

### 2. Montar o texto do aceite

Use uma ação **Compor**, com o nome `Texto_aceite`. O mesmo texto vai para o analista e para o solicitante:

```
**O QUE VOCÊ PEDIU**
[pedido]

**O QUE VAMOS ENTREGAR**
[pedido_x_entrega, um por linha]

**COMO SERÁ O PRODUTO FINAL**
[produto_final, um por linha]
O desenho completo está no documento anexo.

**O QUE NÃO ESTÁ INCLUÍDO**
[nao_incluido, um por linha]
Próxima fase: [proxima_fase]

**VALORAÇÃO**
Economia: [Economia por mês] por mês, [Economia por ano] por ano
Horas manuais: de [Horas manuais hoje] para [Horas manuais depois] por mês (redução de [Redução %]%)
Outros ganhos: [Ganho em R$ por mês] por mês | Confiança: [Confiança]

**DATAS**
Homologação pelo seu time: de [homologacao_inicio] a [homologacao_fim]
Entrega em produção: [data_entrega]
Se a homologação atrasar, a entrega atrasa junto.

**O QUE O SEU TIME VAI HOMOLOGAR**
A homologação é responsabilidade do time que pediu a demanda.
Quem homologa: [homologador] | Substituto: [homologador_substituto]
[homologacao, um por linha]
Só estes itens serão homologados. Pedido diferente do que está aqui é registrado como Melhoria.
Prazo: 5 dias úteis. Sem resposta em 10 dias úteis, a demanda é suspensa, sai da release e precisa ser priorizada de novo. Nada vai para produção sem homologação.

**O QUE PRECISAMOS DE VOCÊ**
[precisamos_de_voce, um por linha]

**IMPORTANTE: SE ALGO MUDAR DEPOIS DO ACEITE**
Ao aprovar, você confirma que este escopo atende ao seu pedido. Depois disso, qualquer alteração ou item novo precisa ser registrado outra vez no agente de demandas, como Melhoria, com o número DEM-[ID], porque não foi mapeado nesta entrega. O novo registro passa pela priorização e pode entrar em outra release.
Um erro no que está descrito aqui, encontrado até a validação, é corrigido pelo time sem novo registro.
```

Para as listas, uma por linha: `concat('- ', join(outputs('Dados')?['homologacao'], concat(decodeUriComponent('%0A'), '- ')))`

Se não existir processo hoje, troque as duas primeiras linhas da valoração por `Tipo de ganho: [Tipo de ganho]. [Como foi calculado]`.

### 3. Validação do analista

Aprovações: **Iniciar e aguardar uma aprovação**, tipo **Aprovar/Rejeitar, primeiro a responder**.

| Campo | Valor |
|---|---|
| Título | `Valide antes de enviar: escopo da DEM-[ID], versão [versao]` |
| Atribuída a | E-mail do Responsável técnico |
| Detalhes | `Texto_aceite`, com a frase no início: `Este é o texto que [solicitante] vai receber. Aprovar envia o pedido de aceite.` |

- **Aprovar:** gravar Escopo validado por e seguir.
- **Rejeitar:** encerrar e responder: `Nada foi enviado. Ajuste com o Devin e salve o arquivo de novo.`

O solicitante só recebe o pedido depois deste passo.

### 4. Registrar no OneNote

```
<h1>3. Escopo, versão [versao]</h1>
<p><b>Mudança:</b> [mudancas]</p>
[Texto_aceite, em HTML]
<p><a href="[link do arquivo]">Documento completo</a> | <i>Validado por [analista], em [data]. Aguardando aceite.</i></p>
```

Para as listas em HTML: `concat('<ul><li>', join(outputs('Dados')?['homologacao'], '</li><li>'), '</li></ul>')`

### 5. Aceite do solicitante

Avise o responsável da área, se for outra pessoa: `O escopo da DEM-[ID] foi enviado para aceite de [solicitante]. Se discordar, fale com ele ou com [conduzido_por].`

Na lista, grave Aguardando aceite = Sim e Com quem está desde = agora. Quando a resposta chegar, volte Aguardando aceite para Não e atualize a data.

Envie a [mensagem de aceite](cartao-aceite.md) no chat do solicitante, com **Postar cartão adaptável e aguardar uma resposta**. Ele só consegue aprovar depois de marcar as 6 confirmações.

O solicitante não tem acesso ao caderno nem à pasta do time. Conceda a ele leitura só no `DEM-[ID]-escopo.pdf`, que traz o desenho do produto final. Se o PDF não existir, avise quem salvou e não envie.

**Sem resposta:** o prazo é de 5 dias úteis. Use um **Fazer até** com no máximo 2 repetições: a primeira com tempo limite `P3D` e a segunda, como lembrete, com `P4D`. Depois, avisar no canal: `A DEM-[ID] está sem aceite há 5 dias úteis. Rever a data ou dar lugar a outra demanda na release.` Sem aceite, o card fica em Definição.

**Se aprovado:**

- Lista: Escopo aceito por, Escopo aceito em, Comentário do aceite e Confirmações do aceite
- SharePoint: copiar o PDF para a pasta **Escopos aceitos**, com o nome `DEM-[ID]-escopo-v[versao]-aceito.pdf`
- OneNote: `<p><b>Escopo versão [versao] aceito por [nome], em [data].</b> Comentário: [comentário]</p>`
- Planner: mover o card para **Desenvolvimento** e atualizar a data de conclusão com a data de entrega
- Teams, para quem conduz: `O escopo da DEM-[ID] foi aceito. Pode começar o desenvolvimento.`
- Teams, para o solicitante e o responsável da área: `Escopo da DEM-[ID] aceito. Entrega prevista: [data]. Mudanças a partir de agora: registre no agente de demandas como Melhoria e cite a DEM-[ID].`
- Teams, para o homologador: `Você vai homologar a DEM-[ID] de [início] a [fim]. Reserve a agenda. A lista do que conferir está no escopo aprovado.`, com o arquivo anexo

**Se pedir ajuste:**

- OneNote: `<p>Versão [versao] devolvida por [nome], em [data]: [comentário]</p>`
- Teams, para quem conduz: `O solicitante pediu ajuste no escopo da DEM-[ID]: [comentário]. Gere uma nova versão com o Devin.`

Antes do aceite, o escopo pode ter quantas versões forem necessárias, sem novo registro.

## Cuidados

- Uma mensagem de aceite da versão anterior pode continuar aberta. Antes de gravar o aceite, confira se a versão respondida é a Versão do escopo atual da lista; se não for, ignore a resposta.
- Uma aprovação expira em 28 dias.
- Teste o texto no Teams do celular. Se os Detalhes ficarem cortados, deixe o resumo no texto e anexe o arquivo.

## Testes

| ID | Situação | Resultado esperado |
|---|---|---|
| H01 | Discovery válido | Lista e OneNote atualizados; card em Para decidir |
| H02 | Bloco json inválido | Aviso a quem salvou; nada muda |
| H03 | Número no nome diferente do bloco | Aviso; nada muda |
| H04 | Analista rejeita na validação | O solicitante não recebe nada |
| H05 | Analista aprova | O solicitante recebe o mesmo texto que o analista viu |
| H06 | Solicitante aprova | Aceite registrado; card em Desenvolvimento; aviso sobre mudanças enviado |
| H07 | Solicitante rejeita | Comentário chega a quem conduz |
| H08 | Aprovar a versão 1 depois de salvar a 2 | Aceite ignorado |
| H09 | Salvar um escopo novo depois do aceite | Nada é enviado; aviso para registrar como Melhoria |
