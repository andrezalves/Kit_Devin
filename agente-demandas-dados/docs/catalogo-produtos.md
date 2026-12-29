# Catálogo de produtos do time de dados

O solicitante pode sugerir uma solução, mas **quem define o que será feito é o time de dados**, no Discovery. Uma demanda pode combinar vários produtos.

As definições abaixo são uma proposta e precisam ser confirmadas pelo time.

| Produto | O que faz | Quando usar | Costuma precisar de |
|---|---|---|---|
| **QA** | Confere se um dado ou processo está correto e aponta erros já ocorridos | É preciso saber o que saiu errado | Base |
| **Trigger** | Avisa ou inicia uma ação quando uma condição acontece | Alguém precisa agir no momento certo | Base, canal de aviso ou API |
| **Preventivo** | Identifica o risco antes de o problema ocorrer | Dá para evitar o erro, não só apontar | Base com histórico, regra ou modelo |
| **Report** | Envia uma informação pronta, de tempos em tempos | As pessoas precisam do resumo sem abrir um painel | Base; padrão de report do time |
| **Painel** | Mostra indicadores para acompanhar e decidir | Uma pessoa precisa analisar e decidir | Base, ETL |
| **ETL** | Coleta, trata e disponibiliza dados | O dado não existe pronto ou está espalhado | Acesso às origens; publicação no catálogo de dados e liberação de acesso |
| **Produto de IA** | Interpreta, classifica, responde ou recomenda; inclui agentes e modelos | A etapa exige leitura de texto, julgamento ou previsão | Base, API, conhecimento do negócio |
| **Automação** | Executa a tarefa no lugar da pessoa | A etapa é repetitiva e tem regra clara | API ou acesso ao sistema |

## O que o Devin desenha

O Discovery traz um esboço, e o escopo fecha os detalhes que o solicitante aprova.

| Produto | O desenho mostra |
|---|---|
| Painel | Layout, visões, indicadores, filtros e granularidade |
| QA por e-mail | Colunas do Excel, granularidade, horário do envio e destinatários |
| ETL | Ficha do catálogo de dados, colunas e quem recebe acesso |
| Report | O padrão que o time já usa, com o que muda na demanda |

## Do parcial à ponta a ponta

| Alcance | O que acontece | Exemplo |
|---|---|---|
| Aponta | Mostra o erro; a pessoa corrige | QA |
| Avisa | Chama a pessoa na hora certa | Trigger, Preventivo |
| Apoia | Entrega a análise ou a recomendação | Report, Painel, Produto de IA |
| Executa | Faz a etapa e a pessoa trata só as exceções | Automação, com ou sem agente |

Um QA que aponta erros continua exigindo trabalho manual para corrigir. Antes de parar nele, o Discovery precisa responder **o que impede executar a correção também**.
