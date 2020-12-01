
Repositório de dados eleitorais
[https://www.tse.jus.br/eleicoes/estatisticas/repositorio-de-dados-eleitorais-1/repositorio-de-dados-eleitorais](https://www.tse.jus.br/eleicoes/estatisticas/repositorio-de-dados-eleitorais-1/repositorio-de-dados-eleitorais)
Acesso em 30-nov-2020

Fonte bweb_1t_SP_181120201549.csv 
Contém os resultados de votação de cada urna no Estado de São Paulo.

head -n 1 bweb_1t_SP_181120201549.csv > bweb_1t_SP_181120201549_NOVO.csv
awk -F\; '$19 ~ /^\"30\"$/ {print}' bweb_1t_SP_181120201549.csv >> bweb_1t_SP_181120201549_NOVO.csv



