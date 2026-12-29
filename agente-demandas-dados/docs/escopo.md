# Definição e aceite do escopo

Transforma o Discovery em um acordo com quem pediu: **o que foi pedido, o que será entregue, quanto vale, como será e quando fica pronto.** O desenvolvimento só começa depois do aceite.

## Quem faz

| Quem | Papel |
|---|---|
| Analista de dados que conduz | Escreve o escopo com o Devin e **valida antes do envio** |
| Solicitante | Aprova ou pede ajuste, porque sabe se o escopo resolve o problema |
| Responsável da área | Recebe uma cópia do pedido e do resultado |
| Tech lead ou coordenador | Entra só se a data passar da release ou se o solicitante não responder |

## Passo a passo

1. A demanda está em **Priorizada**. Quem conduz move o card para **Definição**.
2. No Devin, chama a skill [definir-escopo](../.agents/skills/definir-escopo/SKILL.md) e envia o `DEM-[ID]-discovery.md`.
3. Responde às perguntas e confirma a lista de validação.
4. Salva o `DEM-[ID]-escopo.pdf` e depois o `DEM-[ID]-escopo.md` na pasta **Documentação de demandas** do SharePoint.
5. Recebe no Teams a **prévia do que o solicitante vai ver** e confirma o envio. O [Fluxo 4](../fluxos/fluxo-4-documentar.md) só envia depois disso.
6. O solicitante decide:
   - **Aprovar:** o aceite é registrado com nome e data, e o card vai para **Desenvolvimento**.
   - **Rejeitar:** quem conduz recebe o comentário, ajusta e salva uma nova versão.

Para montar o envio e o registro, veja o [guia do aceite](../fluxos/guia-aceite-do-escopo.md).

## O que o pedido de aceite sempre mostra

1. O que foi pedido
2. O que vamos entregar, item por item: atende, atende em parte, próxima fase ou não será feito
3. Como será o produto final: layout do painel, colunas e envio do QA, ficha do ETL ou report no padrão do time
4. O que não está incluído
5. Valoração em R$, horas e redução
6. Datas: homologação e entrega em produção
7. **O que o time solicitante vai homologar**, quem homologa e até quando
8. O que precisamos do solicitante
9. A regra de mudança de escopo

Veja o [exemplo completo](../exemplos/exemplo-aceite-do-escopo.md).

## Homologação combinada antes

A maior dificuldade do time é receber pedidos de alteração na homologação e descobrir que a área não sabe o que conferir. Por isso:

- A **lista de homologação** é escrita e aprovada junto com o escopo, antes do desenvolvimento.
- Quem homologa é o **time que pediu**, com nome e substituto definidos.
- Cada item só aceita **Passou** ou **Não passou**.
- O que está como combinado, mas a área quer diferente, é **Melhoria**, com novo registro.

Os prazos e o que fazer em caso de atraso estão em [homologacao.md](homologacao.md).

## Mudança de escopo

| Quando | O que fazer |
|---|---|
| Antes do aceite | O solicitante rejeita com o comentário e recebe uma nova versão |
| Depois do aceite, alteração ou item novo | O solicitante registra outra vez no agente como **Melhoria**, com o número da demanda original, porque não foi mapeado na primeira entrega. Passa pela priorização |
| Erro no que foi aceito, até a validação | O time corrige, sem novo registro |
| Erro depois da implantação | Registro no agente como **Correção** |

## Escopo mais simples

Para complexidade **Baixa** ou **Correção**, o Devin faz menos perguntas, mas o pedido de aceite mostra os mesmos 9 itens.

## Testes

| ID | Situação | Resultado esperado |
|---|---|---|
| E01 | Escopo completo | O analista recebe a prévia; o solicitante recebe só depois da validação |
| E02 | Item pedido que não será feito | Aparece na comparação, com o motivo |
| E03 | Item de homologação "funcionar bem" | O Devin pede algo que se possa conferir |
| E07 | Homologador não indicado | O Devin não gera o arquivo |
| E04 | Data depois da entrega da release | Aviso no canal; o aceite segue |
| E05 | Item novo depois do aceite | Novo registro no agente como Melhoria, ligado à demanda original |
| E06 | Solicitante não responde em 5 dias úteis | Um lembrete e, depois, aviso no canal para rever a data |

Os testes do fluxo estão em [fluxo-4-documentar.md](../fluxos/fluxo-4-documentar.md).
