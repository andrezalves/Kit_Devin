# Lista `Demandas de Dados`

O número da demanda é `DEM-` seguido do ID que o SharePoint gera para cada item.

## Colunas preenchidas pelo agente

| Grupo | Coluna | Tipo | Obrigatória na lista |
|---|---|---|---|
| Briefing | Título | Texto | Sim |
| Briefing | Solicitante | Texto | Sim |
| Briefing | E-mail do solicitante | Texto | Sim |
| Briefing | Responsável | Texto | Sim |
| Briefing | Cargo do responsável | Texto | Sim |
| Briefing | E-mail do responsável | Texto | Sim |
| Briefing | Área | Escolha | Sim |
| Briefing | Produto | Escolha: [liste os produtos], iguais aos das instruções do agente | Sim |
| Briefing | Natureza | Escolha: Nova, Melhoria, Correção | Sim |
| Briefing | Demanda de origem | Texto: número da DEM original | Sim ("Não se aplica" em demanda nova) |
| Briefing | Solução sugerida | Texto | Sim ("Sem sugestão" quando não houver) |
| Briefing | Problema | Várias linhas | Sim |
| Briefing | Decisão | Várias linhas | Sim |
| Briefing | Quem vai usar | Texto | Sim |
| Briefing | Métricas | Várias linhas | Sim |
| Briefing | Período | Texto | Sim |
| Briefing | Prazo desejado | Data | Não |
| Briefing | Motivo do prazo | Texto | Sim ("Sem prazo" quando não houver) |
| Processo | Existe processo hoje | Escolha única: Sim, Não | Sim |
| Processo | Mapeamento do processo | Escolha: Ponta a ponta, Parcial, Não existe | Sim |
| Processo | Processo atual | Várias linhas | Sim ("Não existe" quando não houver) |
| Processo | Ponto da melhoria | Várias linhas | Sim ("Não existe" quando não houver) |
| Processo | Processo proposto | Várias linhas | Sim ("Não existe" quando não houver) |
| Foco 2027 | Horas manuais hoje | Número (por mês) | Pela validação |
| Foco 2027 | Horas manuais depois | Número (por mês) | Pela validação |
| Valoração | Tipo de ganho | Escolha: Receita, Redução de custo, Horas economizadas, Risco/Regulatório, Experiência do cliente | Sim |
| Valoração | Volume por mês | Número | Não |
| Valoração | Custo por hora | Número | Pela validação |
| Valoração | Horas do FTE por mês | Número | Não |
| Valoração | Custo por caso | Número | Pela validação |
| Valoração | Ganho em R$ por mês | Número | Pela validação |
| Valoração | Casos afetados por mês | Número | Pela validação |
| Valoração | Como foi calculado | Várias linhas | Sim |
| Valoração | Confiança | Escolha: Alta, Média, Baixa | Sim |
| MVP | MVP proposto | Várias linhas | Sim ("Não se aplica" em Correção) |
| MVP | Fora do MVP | Várias linhas | Sim ("Não se aplica" em Correção) |
| MVP | Critério de aceite | Várias linhas | Sim |
| Complexidade | Pontos de complexidade | Número (5 a 15) | Sim |
| Complexidade | Motivo da complexidade | Várias linhas | Sim |

Use texto sem formatação nas colunas de várias linhas.

## Coluna de controle

| Coluna | Tipo | Valor inicial |
|---|---|---|
| Etapa | Escolha: Para decidir, Discovery, Priorizada, Definição, Desenvolvimento, Validação, Implantação, Acompanhamento, Concluída, Suspensa, Renúncia | Para decidir |
| Discovery feito | Escolha: Não, Sim | Não |
| Data da mudança de etapa | Data | Data de hoje |
| Aguardando aceite | Escolha: Não, Sim | Não |
| Com quem está desde | Data | Data de hoje |
| Situação informada | Várias linhas | |
| Situação informada em | Data | |

Coluna calculada **Com quem está**:

- Site em português: `=SE(OU([Etapa]="Concluída";[Etapa]="Renúncia");"Encerrada";SE([Aguardando aceite]="Sim";"Solicitante";SE([Etapa]="Validação";"Time que pediu";SE(OU([Etapa]="Para decidir";[Etapa]="Suspensa");"Coordenadores";"Time de dados"))))`
- Site em inglês: `=IF(OR([Etapa]="Concluída",[Etapa]="Renúncia"),"Encerrada",IF([Aguardando aceite]="Sim","Solicitante",IF([Etapa]="Validação","Time que pediu",IF(OR([Etapa]="Para decidir",[Etapa]="Suspensa"),"Coordenadores","Time de dados"))))`

## Colunas calculadas pela lista

Crie nesta ordem. Se o site estiver em inglês, use a versão da direita.

| Coluna | Site em português | Site em inglês |
|---|---|---|
| Data do registro | `=[Criado]` | `=[Created]` |
| Horas economizadas | `=[Horas manuais hoje]-[Horas manuais depois]` | igual |
| Redução % | `=SE([Horas manuais hoje]>0;[Horas economizadas]/[Horas manuais hoje]*100;0)` | `=IF([Horas manuais hoje]>0,[Horas economizadas]/[Horas manuais hoje]*100,0)` |
| Foco 2027 | `=SE([Horas manuais hoje]>0;SE([Redução %]>=50;"Alta";SE([Redução %]>=20;"Média";"Baixa"));"Não se aplica")` | `=IF([Horas manuais hoje]>0,IF([Redução %]>=50,"Alta",IF([Redução %]>=20,"Média","Baixa")),"Não se aplica")` |
| Custo hoje | `=SE([Horas manuais hoje]>0;SE(E([Custo por caso]>0;[Volume por mês]>0);[Volume por mês]*[Custo por caso];[Horas manuais hoje]*[Custo por hora]);0)` | `=IF([Horas manuais hoje]>0,IF(AND([Custo por caso]>0,[Volume por mês]>0),[Volume por mês]*[Custo por caso],[Horas manuais hoje]*[Custo por hora]),0)` |
| Custo depois | `=SE([Horas manuais hoje]>0;[Custo hoje]*[Horas manuais depois]/[Horas manuais hoje];0)` | `=IF([Horas manuais hoje]>0,[Custo hoje]*[Horas manuais depois]/[Horas manuais hoje],0)` |
| Economia por mês | `=[Custo hoje]-[Custo depois]` | igual |
| Economia por ano | `=[Economia por mês]*12` | igual |
| Total por mês | `=[Economia por mês]+[Ganho em R$ por mês]` | igual |
| FTE liberado | `=SE([Horas do FTE por mês]>0;[Horas economizadas]/[Horas do FTE por mês];0)` | `=IF([Horas do FTE por mês]>0,[Horas economizadas]/[Horas do FTE por mês],0)` |
| Complexidade | `=SE([Pontos de complexidade]>=12;"Alta";SE([Pontos de complexidade]>=8;"Média";"Baixa"))` | `=IF([Pontos de complexidade]>=12,"Alta",IF([Pontos de complexidade]>=8,"Média","Baixa"))` |

O agente mostra a conta na conversa, mas o valor oficial é o que a lista calcula.

## Colunas preenchidas pelos fluxos

| Coluna | Tipo |
|---|---|
| ID do card | Texto |
| Link do card | Texto |
| ID da página | Texto |
| Link da página | Texto |
| Economia anual (soma) | Moeda, cópia da coluna calculada |
| Horas por mês (soma) | Número, cópia da coluna calculada |

As duas últimas existem porque o SharePoint não soma colunas calculadas nos totais da exibição.

## Colunas do Discovery

Preenchidas a partir do arquivo do Discovery. Não as inclua na ferramenta do agente.

| Coluna | Tipo |
|---|---|
| Solução definida | Escolha com várias seleções: Report, QA, Trigger, Preventivo, Painel, ETL, Produto de IA, Automação |
| Cobertura da solução | Número (% das etapas manuais que a solução elimina ou executa) |
| Cobertura possível | Número (% se for ponta a ponta) |
| O que impede ponta a ponta | Várias linhas |
| Próxima fase | Várias linhas |
| Recursos necessários | Várias linhas (base, API, acesso, agente) |
| Recomendação | Escolha: Fazer, Fazer com escopo ajustado, Renunciar |
| Esforço | Número (dias úteis) |
| Justificativa do Discovery | Várias linhas |
| Custo de criação | Moeda |
| Custo mensal | Moeda |
| Premissas do custo | Várias linhas |

Colunas calculadas do retorno, nesta ordem:

| Coluna | Site em português | Site em inglês |
|---|---|---|
| Ganho líquido por mês | `=[Total por mês]-[Custo mensal]` | igual |
| Resultado em 12 meses | `=[Ganho líquido por mês]*12-[Custo de criação]` | igual |
| Meses para pagar (texto) | `=SE([Custo de criação]=0;"Não calculado";SE([Ganho líquido por mês]<=0;"Não se paga";TEXTO([Custo de criação]/[Ganho líquido por mês];"0,0")))` | `=IF([Custo de criação]=0,"Não calculado",IF([Ganho líquido por mês]<=0,"Não se paga",TEXT([Custo de criação]/[Ganho líquido por mês],"0.0")))` |

O custo e o retorno são do time de dados e dos coordenadores. Se os solicitantes tiverem leitura na lista, guarde estas colunas em uma lista restrita.

## Colunas do escopo

| Coluna | Tipo |
|---|---|
| Versão do escopo | Número |
| Escopo validado por | Texto (quem conduz) |
| Escopo aceito por | Texto |
| Escopo aceito em | Data |
| Comentário do aceite | Várias linhas |
| Confirmações do aceite | Várias linhas |
| Data prevista | Data (entrega em produção) |
| Homologador | Texto |
| E-mail do homologador | Texto |
| Início da homologação | Data |
| Fim da homologação | Data |

## Colunas da decisão

Descritas em [fluxo-2-decisao.md](../fluxos/fluxo-2-decisao.md): Decisão, Release, Responsável técnico, Motivo da decisão, Aceite do risco, Urgente, Aplicar decisão e Data da decisão. Não as inclua na ferramenta do agente.

Quem tem leitura na lista vê os custos e os valores em R$, porque o SharePoint não restringe acesso por coluna. Para limitar, configure a lista para que cada pessoa leia só os itens que criou.

## Validação da lista

Em **Configurações da lista > Configurações de validação**. A regra exige pelo menos um número de valoração e, quando existe processo, as horas de antes e depois e o custo.

Site em português:

```
=E(OU([Horas manuais hoje]>0;[Ganho em R$ por mês]>0;[Casos afetados por mês]>0);SE([Existe processo hoje]="Sim";E([Horas manuais hoje]>0;NÃO(ÉCÉL.VAZIA([Horas manuais depois]));[Horas manuais depois]<=[Horas manuais hoje];OU([Custo por hora]>0;E([Custo por caso]>0;[Volume por mês]>0)));VERDADEIRO))
```

Site em inglês:

```
=AND(OR([Horas manuais hoje]>0,[Ganho em R$ por mês]>0,[Casos afetados por mês]>0),IF([Existe processo hoje]="Sim",AND([Horas manuais hoje]>0,NOT(ISBLANK([Horas manuais depois])),[Horas manuais depois]<=[Horas manuais hoje],OR([Custo por hora]>0,AND([Custo por caso]>0,[Volume por mês]>0))),TRUE))
```

Mensagem ao usuário: `Preencha a valoração. Se já existe processo, informe as horas manuais de hoje, as que sobram depois e o custo.`

A validação não lê colunas de várias linhas. Por isso, os textos do processo são obrigatórios e recebem "Não existe" quando não há processo.
