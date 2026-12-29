# Acompanhamento da demanda

A etapa oficial é o **bucket do card no Planner**. A lista e o painel são atualizados a partir dele pelo [Fluxo 3](../fluxos/fluxo-3-acompanhar.md) e pelo [Fluxo 5](../fluxos/fluxo-5-resumo-semanal.md).

| Quem | Onde acompanha | O que vê |
|---|---|---|
| Time de dados | Planner, em uma aba do canal no Teams | Quadro com uma coluna por etapa |
| Solicitante e responsável | Mensagem no Teams a cada mudança de etapa | Número, etapa nova e próximo passo |
| Gestão | Exibições da lista `Demandas de Dados` | Totais por etapa, horas e R$ |

## Buckets e etapas

Para decidir > Priorizada > Definição > Desenvolvimento > Validação > Implantação > Acompanhamento > Concluída

O Discovery é um desvio: a demanda sai de Para decidir, é investigada e volta. Renúncia encerra a demanda. A release aparece como etiqueta no card.

## O card anda com o trabalho

Hoje, o painel HTML é atualizado na mão uma vez por semana e diverge, porque alguém precisa pedir ao time para atualizar os cards. Neste desenho, o próprio trabalho move o card:

| Passagem | O que move o card |
|---|---|
| Registro > Para decidir | O agente registra a demanda |
| Para decidir > Discovery, Priorizada ou Renúncia | A decisão da reunião |
| Discovery > Para decidir | O arquivo do Discovery é salvo |
| **Priorizada > Definição** | **Quem conduz move na mão, quando começa** |
| Definição > Desenvolvimento | O solicitante aceita o escopo |
| Desenvolvimento > Validação | O arquivo do desenvolvimento é salvo |
| Validação > Implantação ou de volta a Desenvolvimento | O resultado da homologação |
| Implantação > Acompanhamento > Concluída | Os arquivos de implantação e de resultado são salvos |

Só uma passagem depende de alguém lembrar. As das etapas 4 a 7 valem quando os fluxos delas estiverem montados.

## Com quem está

| Situação | Com quem está |
|---|---|
| Para decidir, Suspensa | Coordenadores |
| Discovery, Priorizada, Definição, Desenvolvimento, Implantação, Acompanhamento | Time de dados |
| Definição, esperando o aceite do escopo | Solicitante |
| Validação | Time que pediu |

Mostra se a demanda está parada no time de dados ou esperando a área.

## Dentro de cada etapa

O checklist do card mostra o que falta para avançar. Os itens de cada etapa serão definidos quando ela for detalhada.

## Colunas de controle na lista

| Coluna | Tipo | Quem preenche |
|---|---|---|
| Etapa | Escolha | Fluxo 3, a partir do bucket |
| Discovery feito | Escolha | Fluxo 4, ao ler o arquivo do Discovery |
| Data da mudança de etapa | Data | Fluxo 3 |
| Aguardando aceite | Escolha: Não, Sim | Fluxo 4: Sim ao enviar o escopo, Não ao receber a resposta |
| Com quem está | Calculada | A lista |
| Com quem está desde | Data | Fluxos 3 e 4 |
| Situação informada e Situação informada em | Várias linhas e Data | Fluxo 3, com a resposta de quem conduz |

Com a data, a lista mostra há quantos dias a demanda está parada na mesma etapa.

## Exibições sugeridas na lista

- **Para decidir:** usada na reunião, conforme [priorizacao.md](priorizacao.md)
- **Por release:** agrupada por release e etapa
- **Renúncias:** com motivo e soma da economia anual
- **Paradas:** sem mudança de etapa há mais de 10 dias (prazo a confirmar), sem contar Para decidir
- **Entregas de 2027:** etapa Concluída, com os totais de Horas por mês (soma) e Economia anual (soma)
