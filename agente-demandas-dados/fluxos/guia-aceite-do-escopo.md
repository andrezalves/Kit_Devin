# Como criar, enviar e registrar o aceite do escopo

Dois caminhos. Comece pelo manual para testar o material com uma demanda real e depois monte o fluxo.

## Criar o documento (nos dois caminhos)

1. No Devin, chame a skill `definir-escopo` com o número da demanda e envie o arquivo do Discovery.
2. Responda às perguntas e confirme a validação.
3. O Devin gera dois arquivos com o mesmo conteúdo:
   - `DEM-[ID]-escopo.pdf`, que o solicitante lê
   - `DEM-[ID]-escopo.md`, que o fluxo lê

## Caminho 1: manual, sem fluxo

**Enviar**

1. No Teams, abra o aplicativo **Aprovações** e clique em **Nova solicitação de aprovação**.
2. Preencha:
   - **Nome:** `Aceite do escopo: DEM-[ID] [título], versão [versão]`
   - **Aprovadores:** o solicitante
   - **Detalhes:** o resumo do escopo
   - **Anexo:** o PDF
3. Envie.

**Registrar**

1. Quando a resposta chegar, abra a demanda na lista `Demandas de Dados` e preencha Escopo aceito por, Escopo aceito em, Versão do escopo e Comentário do aceite.
2. Salve o PDF aceito na pasta **Escopos aceitos**.
3. No OneNote, escreva quem aceitou, quando e qual versão.
4. Mova o card para **Desenvolvimento**.

## Caminho 2: automático, no Power Automate

Versão enxuta do caso Escopo do [Fluxo 4](fluxo-4-documentar.md). Pode ser montada sozinha.

### Preparar

1. No SharePoint do time, crie as pastas **Documentação de demandas** e **Escopos aceitos**. Na segunda, só a conta do fluxo deve poder alterar.
2. Na lista, crie as colunas do escopo e **Comentário do aceite** (várias linhas).

### Montar

| Nº | Ação | Como preencher |
|---|---|---|
| 1 | SharePoint: **Quando um arquivo é criado (somente propriedades)** | Pasta Documentação de demandas. Condição de gatilho: o nome termina com `-escopo.md` |
| 2 | SharePoint: **Obter conteúdo do arquivo** | O .md do gatilho |
| 3 | **Compor** `Texto` e `Dados` | Expressões do Fluxo 4, item "Ler o arquivo" |
| 4 | SharePoint: **Obter item** | ID igual ao campo `demanda` |
| 5 | SharePoint: **Obter conteúdo do arquivo usando o caminho** | O PDF de mesmo nome, na mesma pasta |
| 6 | **Compor** `Texto_aceite` | Modelo do Fluxo 4, item "Montar o texto do aceite" |
| 7 | Aprovações: **Iniciar e aguardar uma aprovação** | Para o analista: "Valide antes de enviar" |
| 8 | **Condição** | Resultado é igual a `Approve`. Se não, avisar o analista e encerrar |
| 9 | SharePoint: **Conceder acesso a um item ou pasta** | Leitura só no PDF, só para o solicitante |
| 10 | Teams: **Postar cartão adaptável e aguardar uma resposta** | Para o solicitante, com a [mensagem de aceite](cartao-aceite.md) |
| 11 | **Condição** | `resposta` igual a `aprovar` e as 6 confirmações iguais a `true` |

Na etapa 8, o resultado diferencia maiúsculas: use `Approve`, com A maiúsculo, mesmo que os botões apareçam em português. Salve o PDF na pasta **antes** do .md, porque é o .md que inicia o fluxo.

### Registrar, quando o solicitante aprova

| Onde | O que grava |
|---|---|
| Lista `Demandas de Dados` | Escopo aceito por: nome de quem respondeu. Escopo aceito em: data da resposta. Versão do escopo. Comentário e Confirmações do aceite |
| Pasta Escopos aceitos | Cópia do PDF com o nome `DEM-[ID]-escopo-v[versão]-aceito.pdf` |
| OneNote | `Escopo versão [versão] aceito por [nome], em [data]. Comentário: [comentário]` |
| Planner | Card em Desenvolvimento, com a data de entrega |
| Teams | Confirmação ao solicitante, ao responsável da área, a quem homologa e a quem conduz |

A data da resposta vem no horário UTC. Converta para Brasília:

`convertTimeZone([Data da resposta], 'UTC', 'E. South America Standard Time', 'dd/MM/yyyy HH:mm')`

Se a resposta for `ajustar`, grave o comentário no OneNote, avise quem conduz e mantenha o card em Definição.

## O que prova o aceite

1. O PDF exato que foi aprovado, na pasta Escopos aceitos
2. O nome, a data, a versão e as 6 confirmações na lista
3. No caminho manual, o histórico no aplicativo Aprovações do Teams

Se alguém pedir algo diferente na homologação, abra o PDF aceito: se não está nele, é uma Melhoria.

## Testes

| ID | Situação | Resultado esperado |
|---|---|---|
| A01 | Você no papel de analista e de solicitante | Os dois pedidos chegam, com o PDF legível no segundo |
| A02 | Aprovar | Registro nos cinco lugares |
| A06 | Aprovar com 5 das 6 confirmações | A mensagem não envia e mostra o item que falta |
| A03 | Pedir ajuste com comentário | Card continua em Definição; quem conduz recebe o comentário |
| A04 | .md salvo sem o PDF | O fluxo avisa e não envia |
| A05 | Abrir no celular | Texto e anexo aparecem |
