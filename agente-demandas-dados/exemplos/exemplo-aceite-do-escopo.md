# Aceite do escopo: DEM-15, Painel de cancelamento por seller

> **Exemplo com dados fictícios.** Este é o material que o solicitante recebe para aprovar antes de o desenvolvimento começar.

| | |
|---|---|
| **Quem pediu** | Ana Souza, Operações |
| **Responsável da área** | Carlos Lima, Gerente de Operações |
| **Quem conduz no time de dados** | Bruna Reis, analista de dados |
| **Versão** | 1, validada por Bruna Reis em 18/01/2027 |
| **Release** | Release 01 |

**Responda até 25/01/2027 (5 dias úteis).** Sem resposta, a data de entrega é revista ou a demanda dá lugar a outra na release.

**Leia antes de aprovar.** Ao aprovar, você confirma três coisas: o que será entregue, **o que o seu time vai homologar** e as datas.

---

## 1. O que você pediu

Um painel para saber, toda semana, quais sellers têm mais cancelamentos e precisam ser acionados. Hoje, três analistas baixam a base, juntam planilhas e calculam a taxa na mão.

## 2. O que vamos entregar

| O que você pediu | O que vamos entregar | Situação |
|---|---|---|
| Taxa de cancelamento por seller | Painel com a taxa por seller, atualizado todo dia | **Atende** |
| Motivo do cancelamento | Motivo principal de cada seller | **Atende** |
| Saber quais pedidos estão com erro | Excel diário por e-mail, com os pedidos divergentes | **Atende** |
| Avisar o seller automaticamente | Não entra agora, porque depende de acesso ao sistema de mensagens | **Próxima fase** |
| Histórico de 12 meses | Histórico de 3 meses, porque é o período que a decisão usa | **Atende em parte** |

## 3. Como será o produto final

### Painel

```
+------------------------------------------------------+
| Filtros:  Semana  |  Categoria  |  Seller            |
+------------------+------------------+----------------+
| Taxa de          | Pedidos          | Sellers acima  |
| cancelamento     | cancelados       | do limite      |
+------------------+------------------+----------------+
| Gráfico: taxa de cancelamento por semana             |
+------------------------------------------------------+
| Tabela: 10 sellers mais críticos                     |
| Seller | Pedidos | Cancelados | Taxa | Motivo        |
+------------------------------------------------------+
```

- **Atualização:** todo dia, até as 7h
- **Quem acessa:** Ana e mais dois analistas

### Excel enviado por e-mail

| Coluna | O que mostra | Exemplo |
|---|---|---|
| Data | Dia do pedido | 05/02/2027 |
| Seller | Nome da loja | Loja A |
| Pedido | Número do pedido | 1001 |
| Regra | O que está errado | Cancelado sem estorno |
| Situação esperada | Como deveria estar | Estornado |
| Situação encontrada | Como está | Pendente |

- **Cada linha é** um pedido com erro
- **Envio:** dias úteis, às 8h
- **Para:** Ana e os dois analistas. **Em cópia:** Carlos
- **Dia sem erro:** o e-mail chega com o texto "sem ocorrências"

## 4. O que não está incluído

- Aviso automático ao seller: próxima fase
- Histórico maior que 3 meses
- Correção dos pedidos com erro: continua com o time de Operações

## 5. Quanto vale

| | Hoje | Depois | Ganho |
|---|---|---|---|
| Horas manuais por mês | 24 | 8 | **16 horas (67%)** |
| Custo por mês | R$ 1.800 | R$ 600 | **R$ 1.200** |

**Por ano:** R$ 14.400 | **Confiança da estimativa:** Média

## 6. Datas

| Etapa | Data | Quem |
|---|---|---|
| Início do desenvolvimento | 26/01/2027 | Time de dados |
| Pronto para homologar | 19/02/2027 | Time de dados |
| **Homologação** | **22 a 26/02/2027** | **Seu time** |
| Entrega em produção | 05/03/2027 | Time de dados |

Se a homologação atrasar, a entrega em produção atrasa junto.

---

## 7. O que precisamos de você

| O quê | Até quando |
|---|---|
| Liberar o acesso à tabela de motivos | 29/01/2027 |
| Enviar o relatório oficial usado na comparação | 29/01/2027 |
| Reservar a agenda de Ana e Pedro para homologar | 12/02/2027 |

## 8. O que o seu time vai homologar

> **A homologação é responsabilidade do time que pediu a demanda.** O time de dados testa antes e entrega funcionando, mas só quem usa pode confirmar que o resultado atende.

**Quem homologa:** Ana Souza. **Substituto:** Pedro Alves.
**Prazo:** 5 dias úteis, de 22 a 26/02/2027.

Esta é a lista completa. Na homologação, vocês marcam **Passou** ou **Não passou** em cada item:

| Nº | O que conferir | Como fazer | Está certo se |
|---|---|---|---|
| 1 | Taxa de cancelamento | Escolha 5 sellers na semana de 08 a 14/02 e compare com o relatório oficial | A diferença é de no máximo 0,5 ponto |
| 2 | Total de pedidos | Compare o total da mesma semana com o relatório oficial | Os números são iguais |
| 3 | 10 sellers mais críticos | Veja a tabela da mesma semana | Estão da maior para a menor taxa |
| 4 | Filtros | Troque semana, categoria e seller | Os números mudam conforme o filtro |
| 5 | Acesso | As 3 pessoas abrem o painel | Todas conseguem entrar |
| 6 | Envio do e-mail | Acompanhe por 3 dias úteis | Chega até as 8h para as pessoas certas |
| 7 | Conteúdo do Excel | Confira 5 pedidos no sistema de origem | Os 5 têm mesmo o erro indicado |
| 8 | Dia sem erro | O time de dados simula um dia sem erro | Chega o e-mail "sem ocorrências" |

### Prazo

- **5 dias úteis** para homologar. Fazemos uma sessão de 1 hora juntos no primeiro dia.
- Sem resposta em **10 dias úteis**, a demanda é **suspensa**, sai da release e o time de dados segue para outra. Para voltar, precisa ser priorizada de novo.
- O silêncio não vale como aprovação. **Nada vai para produção sem homologação.**

### O que acontece com cada resposta

| Situação | Exemplo | O que fazer |
|---|---|---|
| **Passou** | A taxa bate com o relatório | Marcar "Passou" |
| **Não passou** | O e-mail não chegou | Marcar "Não passou" e dizer o que aconteceu. O time corrige, sem novo pedido |
| **Está como combinado, mas quero diferente** | "Queria mais uma coluna", "queria outro gráfico" | **Não é homologação.** Registrar no agente de demandas como Melhoria |

## 9. Se algo mudar depois do aceite

Este aceite vale para o que está escrito aqui. Depois dele, **qualquer alteração ou item novo precisa ser registrado outra vez no agente de demandas, como Melhoria, com o número DEM-15**, porque não foi mapeado nesta entrega. O novo registro passa pela priorização e pode entrar em outra release.

---

## Sua resposta

Antes de aprovar, confirme:

- [ ] A tabela da seção 2 mostra tudo o que eu pedi
- [ ] Vi o desenho do painel e as colunas do Excel, e é isso que preciso
- [ ] Sei o que não está incluído
- [ ] Concordo com a lista de homologação e com quem vai homologar
- [ ] Concordo com as datas
- [ ] Sei que mudanças depois do aceite são um novo registro

**Aprovar:** o desenvolvimento começa.
**Rejeitar:** escreva o que precisa mudar. Esta é a hora de ajustar.
