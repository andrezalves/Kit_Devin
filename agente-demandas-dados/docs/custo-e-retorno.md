# Custo e retorno

Responde se **o ganho é maior do que o custo de criar e manter o produto**. O Devin estima no Discovery, para cada opção de solução, e a reunião de priorização usa o resultado.

## O que entra na conta

| Custo | Como estimar |
|---|---|
| **Criação** (uma vez) | Esforço em dias úteis x 8 horas x custo por hora do time de dados |
| **Athena** (por mês) | Custo por volume lido na conta x volume previsto |
| **Glue** (por mês) | Custo por execução de um job parecido x execuções por mês |
| **IA, painel e outros serviços** (por mês) | Uso esperado x preço, ou licenças x usuários |
| **Sustentação** (por mês) | Horas por mês para manter x custo por hora do time de dados |

## As contas

- Ganho líquido por mês = total por mês - custo mensal
- Resultado em 12 meses = ganho líquido x 12 - custo de criação
- Meses para pagar = custo de criação / ganho líquido

## Como ler (cortes a confirmar)

| Meses para pagar | Leitura |
|---|---|
| Até 6 | Compensa |
| De 6 a 12 | Compensa, com atenção à confiança da estimativa |
| Mais de 12 | Só se houver outro motivo, ou com uma opção menor |
| Não se paga | O custo mensal é igual ou maior que o ganho |

Demandas de **risco ou regulatórias** podem ser feitas mesmo sem se pagar. Registre o motivo.

## Exemplo fictício

Time de dados a R$ 100 por hora:

| | QA por e-mail | Painel e QA |
|---|---|---|
| Esforço | 5 dias úteis | 15 dias úteis |
| Custo de criação | R$ 4.000 | R$ 12.000 |
| Athena e Glue por mês | R$ 100 | R$ 300 |
| Sustentação por mês | R$ 100 (1 h) | R$ 200 (2 h) |
| Ganho por mês | R$ 600 | R$ 1.200 |
| **Ganho líquido por mês** | **R$ 400** | **R$ 700** |
| **Meses para pagar** | **10** | **17,1** |
| **Resultado em 12 meses** | **R$ 800** | **- R$ 3.600** |

A opção maior economiza mais por mês, mas não se paga no primeiro ano. A decisão pode ser começar pela menor, reduzir o esforço ou aumentar o número de áreas atendidas.

## De onde vêm os valores

- **AWS:** o Devin calcula na própria conta, pelo volume lido no Athena, pelas execuções de jobs no Glue e pelo custo por serviço. Assim, o valor já segue o contrato da empresa. Se ele não tiver acesso a alguma dessas informações, pergunta a quem conduz e marca o que é suposto.
- **Custo por hora do time de dados e câmbio:** preenchidos na skill, só no Devin.

## Quem vê

O custo de criação e o retorno são para o time de dados e os coordenadores. O material do solicitante mostra só o ganho.
