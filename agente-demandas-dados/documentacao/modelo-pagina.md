# Modelo da página no OneNote

Copie o bloco abaixo para o campo "Conteúdo" da ação **Criar página em uma seção**, no Fluxo 1, e troque cada `[campo]` pelo conteúdo dinâmico.

```html
<html>
<head>
<title>DEM-[ID] | [Título]</title>
</head>
<body>
<p><b>Card:</b> <a href="[Link do card]">abrir no Planner</a> | <b>Registro:</b> [Data do registro]</p>
<table border="1">
<tr><td><b>Solicitante</b></td><td>[Solicitante], [E-mail do solicitante]</td></tr>
<tr><td><b>Responsável</b></td><td>[Responsável], [Cargo do responsável], [E-mail do responsável]</td></tr>
<tr><td><b>Área e produto</b></td><td>[Área] | [Produto]</td></tr>
<tr><td><b>Natureza</b></td><td>[Natureza] | <b>Demanda de origem:</b> [Demanda de origem]</td></tr>
<tr><td><b>Solução sugerida</b></td><td>[Solução sugerida]. O time de dados define a solução no Discovery.</td></tr>
<tr><td><b>Prazo desejado</b></td><td>[Prazo desejado] | [Motivo do prazo]</td></tr>
</table>

<h1>1. Briefing</h1>
<h2>Problema</h2>
<p>[Problema]</p>
<h2>Decisão que o dado apoia</h2>
<p>[Decisão]</p>
<h2>Uso</h2>
<p><b>Quem vai usar:</b> [Quem vai usar]</p>
<p><b>Métricas:</b> [Métricas]</p>
<p><b>Período:</b> [Período]</p>

<h2>Processo atual</h2>
<p><b>Mapeamento:</b> [Mapeamento do processo]</p>
<p>[Processo atual]</p>
<h2>Ponto da melhoria</h2>
<p>[Ponto da melhoria]</p>
<h2>Processo proposto</h2>
<p>[Processo proposto]</p>

<h2>Valoração</h2>
<table border="1">
<tr><td></td><td><b>Hoje</b></td><td><b>Depois</b></td><td><b>Economia</b></td></tr>
<tr><td>Horas manuais por mês</td><td>[Horas manuais hoje]</td><td>[Horas manuais depois]</td><td>[Horas economizadas] ([Redução %]%)</td></tr>
<tr><td>Custo por mês</td><td>[Custo hoje]</td><td>[Custo depois]</td><td>[Economia por mês]</td></tr>
</table>
<p><b>Economia por ano:</b> [Economia por ano] | <b>FTE liberado:</b> [FTE liberado]</p>
<p><b>Outros ganhos por mês:</b> [Ganho em R$ por mês] | <b>Casos afetados por mês:</b> [Casos afetados por mês]</p>
<p><b>Tipo de ganho:</b> [Tipo de ganho] | <b>Confiança:</b> [Confiança] | <b>Foco 2027:</b> [Foco 2027]</p>
<p><b>Como foi calculado:</b> [Como foi calculado]</p>

<h2>MVP</h2>
<p><b>Entra:</b> [MVP proposto]</p>
<p><b>Fica fora:</b> [Fora do MVP]</p>
<p><b>Critério de aceite:</b> [Critério de aceite]</p>
<p><i>Briefing confirmado por quem registrou a demanda, em [Data do registro].</i></p>
</body>
</html>
```
