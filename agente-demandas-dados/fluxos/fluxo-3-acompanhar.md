# Fluxo 3: acompanhar as etapas

**Ferramenta:** Power Automate, fluxo de nuvem agendado.
**Situação:** proposta, ainda não construída nem testada no ambiente da empresa.

Mantém a lista igual ao Planner e pergunta só sobre os cards que ficaram parados. Assim, ninguém precisa pedir para o time atualizar.

## Parte A: igualar a lista ao quadro

**Gatilho:** Recorrência a cada 15 minutos, das 7h às 20h, em dias úteis.

1. Planner: **Listar buckets** e **Listar tarefas** do plano.
2. SharePoint: **Obter itens** de `Demandas de Dados`, com Etapa diferente de Concluída e Renúncia.
3. Para cada demanda, encontre a tarefa pelo **ID do card** e o nome do bucket pelo `bucketId`.
4. Se o nome do bucket for diferente da Etapa:
   - **Atualizar item:** Etapa = nome do bucket, Data da mudança de etapa = agora e Com quem está desde = agora
   - Teams, para o solicitante: `A DEM-[ID] entrou em [etapa].` Não envie em Discovery, Priorizada, Desenvolvimento, Suspensa e Renúncia, porque outro fluxo já avisa.
5. Se a tarefa não existir mais, avise no canal: `O card da DEM-[ID] foi apagado.`

Os nomes dos buckets precisam ser iguais às opções da coluna Etapa.

## Parte B: perguntar sobre o que parou

**Gatilho:** Recorrência toda quinta-feira, às 10h, para o resumo de segunda já sair certo.

1. **Obter itens** com o time de dados e sem mudança além do limite:

   | Etapa | Limite em dias corridos (a confirmar) |
   |---|---|
   | Discovery, complexidade Baixa, Média e Alta | 2, 5 e 7 |
   | Priorizada | 7 |
   | Definição, antes de enviar o aceite | 7 |
   | Desenvolvimento | Data de "pronto para homologar" vencida |

2. Teams: **Postar cartão adaptável e aguardar uma resposta**, para quem conduz:

   > A DEM-[ID] está em [etapa] há [dias] dias. Como está?
   > **[Segue no prazo] [Vai atrasar] [Está travada]**

   Em "Vai atrasar", peça a nova data. Em "Está travada", peça o motivo e de quem depende.
3. Grave a resposta em **Situação informada** e **Situação informada em**. Uma linha também vai para o OneNote.
4. Sem resposta até sexta, às 18h, o resumo mostra "sem retorno de [nome]".

Só recebe a pergunta quem tem demanda parada. Quem está em dia não recebe nada.
