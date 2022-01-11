# Business Case - Project Simple

Para que se pudesse propor o início do Gerenciamento do Projeto, houve uma pesquisa sobre o mercado em que o software se enquadra e foi simulado com base nesses dados as tabelas a serem apresentadas. A respeito do valor do produto foram consultados 3 concorrentes, onde o concorrente A possui um preço de 6 euros por pessoa (aproximadamente 39 reais), o concorrente B com um preço entre 5 a 10 dólares p.p. (29 a 58 reais) e o concorrente C a 8 dolares p.p. (em torno de 45 reais). Dessa forma estipulamos um preço de R$30,00 por pessoa. para as informações de Churn Rate e CAC não foi possível obter nenhuma informação a respeito e portanto esses números foram simulados.


Despesas fixas por 3 meses (tempo de execução do projeto):

* [Salario médio de um Gerente de Projetos](https://www.glassdoor.com.br/Sal%C3%A1rios/gerente-de-projetos-sal%C3%A1rio-SRCH_KO0,19.htm) é de R$10.000,00. É indicado pelo PMI que cada Gerente administre no máximo 3 projetos, portanto 10.000/3 ≈ 3.333. Tendo isso em mente consideraremos o salário de 3500 para cada um dos 3 Gerentes de Projetos que temos administrando, totalizando como despesa fixa **R$10.500,00**
* [Salario médio de um Desenvolvedor de Software](https://www.glassdoor.com.br/Sal%C3%A1rios/desenvolvedor-de-software-sal%C3%A1rio-SRCH_KO0,25.htm) é de R$4.700,00. Tendo em vista que os desenvolvedores trabalharão no projeto part-time, ou seja, durante menos que 8 horas diária e também a faixa salarial de um estagiário (de R$1.000,00 à R$1.800,00), consideraremos para cada desenvolvedor o salário de R$1.500,00. Dado que possuímos 3 desenvolvedores para esse projeto, teremos de despesa fixa **R$4.500,00**.

Com isso totalizaremos **R$15.000,00** por mês durante um período de 3 meses.

A estratégia de Marketing nesse período será usar as plataformas do Meta (Facebook, Instagram e Messenger) para as propagandas. Não haverá investimento durante o período de desenvolvimento do projeto (3 primeiros meses), nem clientes e consequentemente não haverá receita. O investimento de Marketing para os meses seguintes os valores irão variar com a expectativa de atrair mais clientes e tentar trazer retorno de forma viável. Nos cinco meses após o desenvolvimento optaremos por subir o orçamento do marketing para R$1500,00 e após esse período haverá um novo aumento, dessa vez para R$2400,00, até o fim do projeto. Iremos sempre considerar que 1% do mínimo de pessoas que clicaram no anúncio optem pela assinatura paga. Com o primeiro investimento esse número mínimo de pessoas clicando no anúncio será de 166 pesoas por dia. Já no segundo investimento, de R$2400,00, o mnimo será 265 pessoas. Todos os cálculos envolvendo cliente são arredondados para não terem casas decimais pois se tratam de pessoas. 

Para o Churn Rate consideraremos que, se tratando de uma startup, [gire em torno de 4 a 5% ao mês.](https://www.zendesk.com.br/blog/churn-rate/) Porém, com os arrendodamentos da quantidade de usuarios novos e cancelamentos esse número pode variar.

Em relação aos meses seguintes, as despesas salariais serão de 1/3 (somente um gerente e um desenvolvedor) do valor da etapa de desenvolvimento para eventuais manutenções no produto.

Para os cálculos de Valor Presente (VP) foi considerada a taxa selic de 4,395% a.a. para o ano de  [2021](https://artigos.toroinvestimentos.com.br/taxa-selic-o-que-e-tabela-acumulada-mensal).



## Valor Presente Líquido (VPL)

### Tabela VPL

| Período | Receita | VP Receita (r = 4.395% a.a.) | Despesa | VP Despesa (r = 4.395% a.a.) | Índice Benefício Custo (IBC) | Despesa  salários | Despesa  Marketing |
| ------- | ------- | ---------------------------- | ------- | ---------------------------- | ---------------------------- | ----------------- | ------------------ |
| 0       | 0       | 0.00                         | 15000   | 15000.00                     | 0.00                         | 15000             | 0                  |
| 1       | 0       | 0.00                         | 15000   | 14470.38                     | 0.00                         | 15000             | 0                  |
| 2       | 0       | 0.00                         | 15000   | 13959.47                     | 0.00                         | 15000             | 0                  |
| 3       | 0       | 0.00                         | 6500    | 5835.52                      | 0.00                         | 5000              | 1500               |
| 4       | 1710    | 1480.99                      | 6500    | 5629.48                      | 0.03                         | 5000              | 1500               |
| 5       | 3420    | 2857.39                      | 6500    | 5430.72                      | 0.08                         | 5000              | 1500               |
| 6       | 5130    | 4134.76                      | 6500    | 5238.97                      | 0.14                         | 5000              | 1500               |
| 7       | 6840    | 5318.36                      | 6500    | 5054.00                      | 0.22                         | 5000              | 1500               |
| 8       | 8550    | 6413.23                      | 6500    | 4875.55                      | 0.31                         | 5000              | 1500               |
| 9       | 11100   | 8031.97                      | 7400    | 5354.65                      | 0.40                         | 5000              | 2400               |
| 10      | 13650   | 9528.41                      | 7400    | 5165.59                      | 0.51                         | 5000              | 2400               |
| 11      | 16200   | 10909.17                     | 7400    | 4983.20                      | 0.63                         | 5000              | 2400               |
| 12      | 18750   | 12180.55                     | 7400    | 4807.26                      | 0.75                         | 5000              | 2400               |
| 13      | 21300   | 13348.55                     | 7400    | 4637.52                      | 0.88                         | 5000              | 2400               |
| 14      | 23850   | 14418.88                     | 7400    | 4473.78                      | 1.02                         | 5000              | 2400               |
| 15      | 26400   | 15396.99                     | 7400    | 4315.82                      | 1.16                         | 5000              | 2400               |
| 16      | 28950   | 16288.06                     | 7400    | 4163.44                      | 1.30                         | 5000              | 2400               |
| 17      | 31500   | 17097.01                     | 7400    | 4016.44                      | 1.44                         | 5000              | 2400               |
| 18      | 34050   | 17828.53                     | 7400    | 3874.63                      | 1.59                         | 5000              | 2400               |
| 19      | 36600   | 18487.07                     | 7400    | 3737.82                      | 1.74                         | 5000              | 2400               |
| 20      | 39150   | 19076.89                     | 7400    | 3605.85                      | 1.89                         | 5000              | 2400               |
| 21      | 41700   | 19602.02                     | 7400    | 3478.54                      | 2.05                         | 5000              | 2400               |
| 22      | 44250   | 20066.28                     | 7400    | 3355.72                      | 2.20                         | 5000              | 2400               |
| 23      | 46800   | 20473.31                     | 7400    | 3237.23                      | 2.36                         | 5000              | 2400               |
| 24      | 49350   | 20826.59                     | 7400    | 3122.93                      | 2.52                         | 5000              | 2400               |
| Média   |         |                              |         |                              | 0.93                         |                   |                    |

### Tabela de Churn Rate

| Período | Cadastros | Cancelamentos | Usuarios ativos | Churn Rate | Pessoas alcançadas |
| ------- | --------- | ------------- | --------------- | ---------- | ------------------ |
| 1       | 0         | 0             | 0               | 0.00       | 0                  |
| 2       | 0         | 0             | 0               | 0.00       | 0                  |
| 3       | 0         | 0             | 0               | 0.00       | 0                  |
| 4       | 60        | 3             | 57              | 5.00       | 166                |
| 5       | 60        | 3             | 114             | 5.00       | 166                |
| 6       | 60        | 3             | 171             | 5.00       | 166                |
| 7       | 60        | 3             | 228             | 5.00       | 166                |
| 8       | 60        | 3             | 285             | 5.00       | 166                |
| 9       | 90        | 5             | 370             | 5.56       | 265                |
| 10      | 90        | 5             | 455             | 5.56       | 265                |
| 11      | 90        | 5             | 540             | 5.56       | 265                |
| 12      | 90        | 5             | 625             | 5.56       | 265                |
| 13      | 90        | 5             | 710             | 5.56       | 265                |
| 14      | 90        | 5             | 795             | 5.56       | 265                |
| 15      | 90        | 5             | 880             | 5.56       | 265                |
| 16      | 90        | 5             | 965             | 5.56       | 265                |
| 17      | 90        | 5             | 1050            | 5.56       | 265                |
| 18      | 90        | 5             | 1135            | 5.56       | 265                |
| 19      | 90        | 5             | 1220            | 5.56       | 265                |
| 20      | 90        | 5             | 1305            | 5.56       | 265                |
| 21      | 90        | 5             | 1390            | 5.56       | 265                |
| 22      | 90        | 5             | 1475            | 5.56       | 265                |
| 23      | 90        | 5             | 1560            | 5.56       | 265                |
| 24      | 90        | 5             | 1645            | 5.56       | 265                |
| Média   |           |               |                 | 4.75       |                    |

### Tabela de Custo de Aquisição de Cliente (CAC)

| Período | Investimento | Novos usuários | CAC   |
| ------- | ------------ | -------------- | ----- |
| 1       | 0            | 0              | 0.00  |
| 2       | 0            | 0              | 0.00  |
| 3       | 0            | 0              | 0.00  |
| 4       | 1500         | 57             | 26.32 |
| 5       | 1500         | 57             | 26.32 |
| 6       | 1500         | 57             | 26.32 |
| 7       | 1500         | 57             | 26.32 |
| 8       | 1500         | 57             | 26.32 |
| 9       | 2400         | 85             | 28.24 |
| 10      | 2400         | 85             | 28.24 |
| 11      | 2400         | 85             | 28.24 |
| 12      | 2400         | 85             | 28.24 |
| 13      | 2400         | 85             | 28.24 |
| 14      | 2400         | 85             | 28.24 |
| 15      | 2400         | 85             | 28.24 |
| 16      | 2400         | 85             | 28.24 |
| 17      | 2400         | 85             | 28.24 |
| 18      | 2400         | 85             | 28.24 |
| 19      | 2400         | 85             | 28.24 |
| 20      | 2400         | 85             | 28.24 |
| 21      | 2400         | 85             | 28.24 |
| 22      | 2400         | 85             | 28.24 |
| 23      | 2400         | 85             | 28.24 |
| 24      | 2400         | 85             | 28.24 |
| Média   |              |                | 24.31 |

### Lifetime Value (LTV)

A partir de um plano mínimo de 12 meses, o LTV se estabelece em R$360,00 por usuário, uma vez que o valor mensal é de R$30,00 por mês. 

## Período de Retorno

O período de retorno é de 14 meses, onde os custos já foram cobertos pelos lucros.

## Índice Benefício-Custo

O IBC médio previsto para o fim dos 24 meses é de 0,93.

## Benefício

* Preço mais baixo e usando moeda nacional

## Riscos

* Concorrentes bem estabelecidos no mercado como Trello, Notion e WorkStreams.
* Difícil migração de possíveis clientes que já utilizam de outras ferramentas

[Acesso ao google sheets com tabela](https://docs.google.com/spreadsheets/d/1HjwlqMgJIX85KQAqKURbBaViVdO8gh6UfqD9XL6KUmQ/edit?usp=sharing)