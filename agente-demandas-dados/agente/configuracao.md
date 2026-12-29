# Configuração do agente no Copilot Studio

## Identificação

- **Nome:** Demandas de Dados
- **Descrição:** Registra pedidos para o time de dados, como painéis, extrações, análises, modelos, correções e automações.

## Instruções

Cole o conteúdo de [instrucoes.md](instrucoes.md) e preencha a TABELA DE CUSTOS direto no Copilot Studio, com uma linha por área. Não salve os valores reais neste repositório. Os nomes precisam ser iguais às opções da coluna Área no SharePoint. O limite do campo é de 8.000 caracteres.

## Ferramenta "Registrar demanda"

Em **Ferramentas > Adicionar ferramenta**, escolha **SharePoint > Criar item**.

| Configuração | Valor |
|---|---|
| Nome | Registrar demanda |
| Descrição | Grava a demanda na lista, somente depois que o solicitante confirmar o resumo |
| Autenticação | Usuário final |
| Perguntar antes de executar | Não (as instruções já pedem o "sim") |
| Site e Lista | Valor personalizado: lista `Demandas de Dados` |
| Etapa | Valor personalizado: `Para decidir` |
| Demais colunas preenchidas pelo agente | Preencher dinamicamente com IA |
| Após executar | Escrever a resposta com IA generativa |

Quem vai registrar demandas precisa de permissão para adicionar itens na lista.

Não inclua na ferramenta as colunas calculadas nem as preenchidas pelo fluxo.

## Sugestões de início

- Preciso de um painel
- Preciso de uma extração de dados
- Quero uma análise
- Um dado está errado

## Outras configurações

Desative a busca na web e o uso de conhecimento geral, se essas opções aparecerem. O agente só registra demandas.
