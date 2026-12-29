# Priorização

Registrar uma demanda não garante que ela será feita. A decisão é da reunião com os coordenadores, no **início de cada release**.

## Caminhos

```mermaid
flowchart TD
    A[Demanda registrada] --> B[Para decidir]
    B --> C{Reunião no início da release}
    C -- Release --> D[Priorizada]
    C -- Falta investigar --> E[Discovery]
    C -- Agora não --> B
    C -- Não será feita --> F[Renúncia]
    E --> B
    B -. Urgente .-> G{Tech lead ou coordenador}
    G --> E
    G --> D
    D --> H[Definição até Resultado]
```

## Demanda normal

1. Entra em "Para decidir" e espera a reunião.
2. A reunião decide: Discovery, Release, Aguardar ou Renúncia.
3. Se for para Discovery, volta para "Para decidir" com o resultado e é decidida na reunião da release seguinte.

O Discovery feito durante uma release prepara as candidatas da próxima.

## Demanda urgente

O tech lead ou o coordenador marca **Urgente = Sim** e pode aplicar a decisão sem esperar a reunião:

- **Discovery**, para começar a investigar já
- **Release** atual, se não puder esperar

Quando uma urgente entra na release atual, verifique o que sai para dar lugar. O solicitante não marca a urgência; ele informa o prazo e o motivo.

## Roteiro da reunião

Abra a exibição **Para decidir** da lista `Demandas de Dados`:

- **Filtro:** Etapa igual a Para decidir
- **Ordem:** Economia por ano, da maior para a menor
- **Colunas:** Título, Economia por ano, Tipo de ganho, Confiança, Foco 2027, Complexidade, Discovery feito, Solução definida, Cobertura da solução, Cobertura possível, Esforço, Meses para pagar, Resultado em 12 meses, Recomendação, Prazo desejado, Decisão, Release, Responsável técnico, Motivo da decisão, Aplicar decisão

Para cada demanda, nesta ordem:

1. É de risco ou regulatória? Decida primeiro, sem comparar só pelo valor em R$.
2. Dá para fazer? Se ninguém souber, vai para Discovery.
3. Vale a pena? Veja em quantos meses se paga e o resultado em 12 meses, conforme [custo-e-retorno.md](custo-e-retorno.md). Considere a confiança da estimativa.
4. A solução cobre só parte do processo? Veja o que impede a ponta a ponta e se a próxima fase já entra em uma release.
5. Cabe na release? Se não couber, Aguardar.
6. Preencha os campos e marque **Aplicar decisão = Sim**.

## Demandas suspensas

Comece a reunião por elas: retomar, com nova data de homologação, ou renunciar. A área com demanda suspensa não coloca outra na release. Regra em [homologacao.md](homologacao.md), a confirmar com os coordenadores.

## Renúncia

- O motivo é obrigatório e vai para o solicitante.
- Demanda de risco ou regulatória exige o nome e o cargo de quem aceitou o risco.
- A exibição **Renúncias** soma a economia que deixou de ser ganha.
