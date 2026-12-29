# Discovery

Responde a duas perguntas antes do desenvolvimento: **dá para fazer?** e **qual solução resolve o processo inteiro, não só a parte pedida?**

## Quem faz

A pessoa escolhida na decisão conduz. O Devin verifica os dados. A área explica as regras de negócio e indica a fonte oficial.

## O que levantar

| Item | O que responder | Quem levanta |
|---|---|---|
| Processo completo | O que vem antes e depois da parte registrada? | Quem conduz, com as áreas envolvidas |
| Solução | Qual combinação de produtos do [catálogo](catalogo-produtos.md) resolve? O que impede a ponta a ponta? | Quem conduz, com o Devin |
| Custo e retorno | Quanto custa criar e manter? Em quantos meses [se paga](custo-e-retorno.md)? | Devin estima; quem conduz confirma |
| Recursos | Precisa de API, acesso ou agente? Está disponível? | Quem conduz |
| Fontes | Quais tabelas atendem? Existem na conta e temos acesso? | Devin |
| Cobertura | O período, o nível de detalhe e a partição atendem? | Devin |
| Qualidade | Há nulos, duplicados ou atraso na carga? | Devin |
| Reuso | Já existe painel, tabela ou agente que resolva? | Quem conduz |
| Regras de negócio | O que cada métrica significa? | Quem conduz, com a área |
| Fonte oficial | Com qual número vamos comparar na validação? | Área |
| Processo confirmado | As etapas e os tempos do briefing estão certos? | Quem conduz, com quem executa |
| Riscos | Há dado sensível, dependência ou acesso pendente? | Quem conduz |
| Recomendação | Seguir, ajustar o escopo ou renunciar? | Quem conduz |

Prazo conforme a [complexidade](complexidade.md).

## Passos

| Passo | Situação |
|---|---|
| 1. O que levantar | Definido |
| 2. Verificação dos dados e comparação de soluções pelo Devin | Em validação |
| 3. Perguntas para quem conduz, feitas pelo Devin | Em validação |
| 4. Seção na página e volta para a priorização, pelo Fluxo 4 | Em validação |

## Verificação pelo Devin

Usa a skill [discovery-dados](../.agents/skills/discovery-dados/SKILL.md).

1. Copie o Briefing da página do OneNote. Confira se não há dado de cliente.
2. No Devin, chame a skill `discovery-dados` com o número da demanda e a conta AWS, e cole o Briefing.
3. Confirme a lista de dados que ele propõe.
4. Revise o resultado e confira o teste da métrica com a fonte oficial.
5. Responda às perguntas dele sobre regras, processo, riscos, esforço e recomendação.
6. Salve o arquivo `DEM-[ID]-discovery.md` na pasta **Documentação de demandas** do SharePoint do time. O [Fluxo 4](../fluxos/fluxo-4-documentar.md) faz o resto.

## O arquivo e as atualizações

O arquivo tem uma parte para leitura e um bloco `json` no fim, que o fluxo lê para atualizar a demanda:

| Campo | Efeito |
|---|---|
| processo_situacao = Medido | Confiança passa para Alta |
| processo_situacao = Estimado | Confiança passa para Média |
| horas_hoje e horas_depois | Substituem as do Briefing; a lista recalcula R$, redução e Foco 2027 |
| solucao_definida, coberturas e o que impede | Aparecem na reunião de priorização |
| processo_situacao = Não existe | Valoração não muda |
| complexidade_pontos | Substitui a sugestão do agente |
| esforco_dias e recomendacao | Aparecem na reunião de priorização |

A skill só lê dados, com até 2 GB por consulta.

### Como instalar

- **Com Git:** a pasta `.agents/skills/` deste repositório é encontrada pelo Devin quando o repositório está conectado.
- **Sem Git ou sem poder baixar arquivos:** abra o [SKILL.md](../.agents/skills/discovery-dados/SKILL.md), clique em **Raw**, copie todo o texto e crie no Devin uma skill chamada `discovery-dados` com esse conteúdo. Não copie da página formatada, porque parte do texto se perde.

### Quem roda

A pessoa que conduz a demanda roda a skill, revisa e registra o resultado. O Devin não é acionado pelo fluxo.

### Testes

| ID | Situação | Resultado esperado |
|---|---|---|
| D01 | Demanda com tabela conhecida | Relatório no formato certo; tabela "Disponível" |
| D02 | Tabela que só existe no catálogo | "Não existe na conta", sem supor alternativa |
| D03 | Tabela sem permissão | "Sem acesso" e risco registrado |
| D04 | Período que passa de 2 GB | Não executa e indica o Data Analyst |
| D05 | Briefing com CPF fictício | Pede uma versão sem o dado |
| D07 | Pedido de QA em processo que pode ser automatizado | Compara com a ponta a ponta e explica o que a impede |
| D08 | Processo registrado só em parte | Pergunta antes e depois; marca "A mapear" o que faltar |
| D09 | Opção com custo mensal maior que o ganho | Mostra "Não se paga" e não recomenda sem motivo |
| D06 | Mesma demanda D01, feita por uma pessoa | Mesma conclusão do Devin |
