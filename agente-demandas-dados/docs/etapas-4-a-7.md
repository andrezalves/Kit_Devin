# Etapas 4 a 7: do desenvolvimento ao resultado

> **Proposta, a validar pelo time.** Os detalhes de cada fluxo e as skills do Devin destas etapas ainda serão montados.

## 4. Desenvolvimento

**Começa** com o aceite do escopo. **Quem conduz:** a pessoa escolhida na priorização, com o Devin.

1. Constrói só o que está no escopo aceito. Pedido novo vira Melhoria.
2. Guarda o código no Git da empresa, ligado ao número da demanda.
3. **Testa com a mesma lista que o time solicitante vai homologar** e anota o resultado de cada item.
4. Outra pessoa do time revisa o código e o resultado dos testes.
5. Se houver impedimento ou risco para a data, marca no card e avisa o canal no mesmo dia.

**Sai com:** `DEM-[ID]-desenvolvimento.md`, gerado pelo Devin: o que foi construído, tabelas, decisões técnicas, link do código e testes internos.

**Só avança quando** todos os itens da lista passam no teste interno e a revisão foi feita.

## 5. Validação (homologação)

**Começa** quando o time de dados avisa que está pronto. **Quem faz:** o time que pediu a demanda, pelo homologador indicado no escopo.

1. O homologador recebe no Teams a lista aprovada no aceite e o acesso ao produto.
2. No primeiro dia, faz uma sessão de 1 hora com quem conduz.
3. Marca **Passou** ou **Não passou** em cada item. Em "Não passou", escreve o que aconteceu.
4. O time corrige o que não passou, e o homologador confere só esses itens e os que a correção afetou.
5. Pedido diferente do escopo não entra na lista: é Melhoria.

Prazos e atraso: [homologacao.md](homologacao.md).

**Sai com:** `DEM-[ID]-homologacao.md`, com o resultado de cada item, quem conferiu e quando.

**Só avança quando** todos os itens passaram e o homologador deu o aceite final. O silêncio não vale como aprovação.

## 6. Implantação e sustentação

**Começa** com o aceite final. **Quem conduz:** a mesma pessoa do desenvolvimento.

| Item | O que precisa estar pronto |
|---|---|
| Autorização | Aprovação de mudança, conforme a regra da empresa |
| Agendamento | Horário e dependências |
| Acessos | Só quem está no escopo. ETL publicado no catálogo de dados |
| Monitoramento | Aviso no canal quando falhar ou atrasar |
| Como voltar atrás | O que fazer se der errado |
| Dono e sustentação | Quem cuida e o que fazer em caso de falha |
| Guia de uso | Uma página para quem vai usar |

Depois da entrada em produção, o time acompanha de perto por 5 dias úteis.

**Sai com:** `DEM-[ID]-implantacao.md`, com a lista acima preenchida.

**Só avança quando** o produto roda 5 dias úteis sem falha grave e os usuários foram avisados.

Erro depois disso é registrado no agente como **Correção**.

## 7. Resultado

**Começa** 30 dias depois da entrada em produção. **Quem faz:** o solicitante responde, e quem conduziu fecha.

O solicitante responde a 3 perguntas no Teams:

1. Quantas horas por mês o processo leva agora?
2. Você usa o resultado para decidir o que estava no pedido? Dê um exemplo.
3. O que ainda é feito na mão?

O time compara:

| | Previsto | Real |
|---|---|---|
| Horas economizadas por mês | Do escopo | Da resposta |
| Economia em R$ por mês | Da lista | Recalculada |
| Custo mensal | Do Discovery | Da conta da AWS |

**Decisão:** manter, melhorar (novo registro como Melhoria) ou desligar, se ninguém usa.

**Sai com:** `DEM-[ID]-resultado.md`. O card vai para **Concluída**, e as horas reais entram no total do foco de 2027.

## O que falta montar

| Item | Etapa |
|---|---|
| Skill do Devin para documentar o desenvolvimento e os testes internos | 4 |
| Mensagem do Teams com Passou e Não passou, e lembretes de prazo | 5 |
| Skill do Devin para a lista de implantação e o guia de uso | 6 |
| Mensagem do Teams com as 3 perguntas, 30 dias depois | 7 |
