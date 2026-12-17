**Análise de Fórmula 1 no Excel (1950–2024)**



Projeto de portfólio em que analiso 75 temporadas da Fórmula 1 usando o Excel na Web.



Importação e limpeza de dados reais, fórmulas de busca, consultas dinâmicas, tabelas dinâmicas e um dashboard interativo.



**Dados**



Fonte: Formula 1 World Championship (1950–2024), Kaggle, a partir da base Ergast.

8 tabelas usadas: resultados (26.759 linhas), corridas, pilotos, equipes, circuitos, status, classificação de pilotos e pit stops.

Os CSVs originais ficam em dados\_f1/ e não são editados.





**Perguntas de negócio**



**Limpeza e visão geral ---------------------------**



P1. Quantas temporadas, corridas, pilotos, equipes e circuitos existem na base?



**Resposta:** 75 temporadas (1950–2024), 1.125 corridas, 861 pilotos, 211 equipes e 77 circuitos.



P2. Que porcentagem dos resultados não tem posição final?



**Resposta:** 40,9%. Quebra de motor foi descoberto como o motivo mais comum (Engine, 1886), investigado através da coluna *SemPosição* usando CONT.SES e classificando do maior para o menor.





**Recordes ----------------------------------------**



P3. Quem são os 10 pilotos com mais vitórias na história?

P4. Quais equipes mais venceram corridas?

P5. Quantas vitórias têm os pilotos brasileiros, e de quem são?





**Campeões e carreiras ---------------------------**



P6. Quem foi o campeão de cada temporada, e quem tem mais títulos?

P7. Para um piloto escolhido: corridas, vitórias, pódios, largadas em 1º e taxa de chegada.

Tendências

P8. Os carros ficaram mais confiáveis ao longo das décadas?

P9. Largar em 1º garante a vitória? Isso mudou com o tempo?

P10. Quais foram as temporadas mais dominantes de uma equipe?

P11. O tempo de pit stop caiu desde 2011?





**Ferramentas**



Excel na Web: tabelas, PROCX, SOMASES, FILTRO, ÚNICO, SEQUÊNCIA, formatação condicional, tabelas e gráficos dinâmicos, segmentações. Versionamento com Git e GitHub Desktop.



**Estrutura**



dados\_f1/: CSVs originais

excel/f1\_analise.xlsx: pasta de trabalho do projeto

imagens/: prints do dashboard





**Status**



Em andamento: Módulo 2 de 6 (fórmulas e PROCX).

