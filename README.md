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



**Resposta:** 



Lewis Hamilton		105

Michael Schumacher	91

Max Verstappen		63

Sebastian Vettel	53

Alain Prost		51

Ayrton Senna		41

Fernando Alonso		32

Nigel Mansell		31

Jackie Stewart		27

Niki Lauda		25

Jim Clark		25





P4. Quais equipes mais venceram corridas?



**Resposta:** 



Ferrari		249

McLaren		185

Mercedes	129

Red Bull	122

Williams	114

Team Lotus	45

Renault		35

Benetton	27

Tyrrell		23

Brabham		23



P5. Quantas vitórias têm os pilotos brasileiros, e de quem são?





Vitórias de Brasileiros:	101

Brasileiros que correram:	32

Pódios de Brasileiros: 		293





Piloto		      Corridas		Vitórias	Pódios

Ayrton Senna		162		  41		  80

Nelson Piquet		207		  23		  60

Emerson Fittipaldi	149		  14		  35

Felipe Massa		271		  11		  41

Rubens Barrichello	326		  11		  68

Carlos Pace		73		   1		   6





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

