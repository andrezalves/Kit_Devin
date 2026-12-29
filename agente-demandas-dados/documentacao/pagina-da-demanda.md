# Página de documentação da demanda

Uma página por demanda, criada pelo Fluxo 1 com o Briefing pronto. As próximas seções são acrescentadas no fim, uma a cada etapa concluída.

## Onde fica

- **Ferramenta:** OneNote, no caderno do time de dados
- **Seção do caderno:** Demandas 2027
- **Nome da página:** `DEM-[ID] | [Título]`

O Loop foi descartado para esta etapa porque não há API documentada para criar ou atualizar páginas. O OneNote tem as duas ações no Power Automate.

## Regras

- **Só acrescenta, não apaga.** O que foi aprovado em uma etapa não é reescrito. Se algo mudar, a seção nova registra a mudança e o motivo.
- **A situação atual fica no card**, não na página, para não haver duas informações diferentes.
- **Toda seção termina com quem confirmou e quando.**

## Seções

| Seção | Quando entra | O que contém |
|---|---|---|
| 1. Briefing | No registro | Dados do agente: problema, processo, valoração e MVP |
| 2. Discovery | Ao concluir o discovery | A detalhar |
| 3. Definição e aceite do escopo | Após o aceite | A detalhar |
| 4. Desenvolvimento | Ao concluir o desenvolvimento | A detalhar |
| 5. Validação | Após o aceite | A detalhar |
| 6. Implantação e sustentação | Na entrada em produção | A detalhar |
| 7. Resultado | 30 dias depois | A detalhar |

## Teste antes de construir o resto

1. Crie um fluxo manual com a ação **Criar página em uma seção**, apontando para o caderno do time.
2. Em seguida, use **Atualizar conteúdo da página** com destino `body`, ação `append` e o conteúdo `<h1>2. Discovery</h1><p>Teste</p>`.
3. Abra a página e confirme se o texto entrou no fim, sem apagar o Briefing.

A documentação do conector não lista os valores aceitos para destino e ação. `body` e `append` são os usados pela API do OneNote.
