# Business Case - Project Simple

Para que se pudesse propor o início do Gerenciamento do Projeto, houve uma pesquisa sobre o mercado em que o software se enquadra e foi simulado com base nesses dados as tabelas a serem apresentadas. A respeito do valor do produto foram consultados 3 concorrentes, onde o concorrente A possui um preço de 6 euros por pessoa (aproximadamente 39 reais), o concorrente B com um preço entre 5 a 10 dólares p.p. (29 a 58 reais) e o concorrente C a 8 dolares p.p. (em torno de 45 reais). Dessa forma estipulamos um preço de R$30,00 por pessoa. para as informações de Churn Rate e CAC não foi possível obter nenhuma informação a respeito e portanto esses números foram simulados.

O investimento em marketing considerado para conquistar um novo cliente foi de 40% dos gastos do período

Despesas fixas por 3 meses (tempo de execução do projeto):
* [Salario médio de um Gerente de Projetos](https://www.glassdoor.com.br/Sal%C3%A1rios/gerente-de-projetos-sal%C3%A1rio-SRCH_KO0,19.htm) é de R$10.000,00. É indicado pelo PMI que cada Gerente administre no máximo 3 projetos, portanto 10.000/3 ≈ 3.333. Tendo isso em mente consideraremos o salário de 3500 para cada um dos 3 Gerentes de Projetos que temos administrando, totalizando como despesa fixa **R$10.500,00**
* [Salario médio de um Desenvolvedor de Software](https://www.glassdoor.com.br/Sal%C3%A1rios/desenvolvedor-de-software-sal%C3%A1rio-SRCH_KO0,25.htm) é de R$4.700,00. Tendo em vista que os desenvolvedores trabalharão no projeto part-time, ou seja, durante menos que 8 horas diária e também a faixa salarial de um estagiário (de R$1.000,00 à R$1.800,00), consideraremos para cada desenvolvedor o salário de R$1.500,00. Dado que possuímos 3 desenvolvedores para esse projeto, teremos de despesa fixa **R$4.500,00**.

Com isso totalizaremos **R$15.000,00** por mês durante um período de 3 meses.
 
## Valor Presente Líquido (VPL)

### Tabela VPL

| Período | Receita | VP Receita (r = 4.25% a.a.) | Despesa | VP Despesa (r = 4.25% a.a.) | Índice Benefício Custo (IBC) |
| ------- | ------- | --------------------------- | ------- | --------------------------- | ---------------------------- |
| 0       | 0       | 0.00                        | 5000    | 5000.00                     | 0.00                         |
| 1       | 2100    | 2014.39                     | 5500    | 5275.78                     | 0.20                         |
| 2       | 6300    | 5796.80                     | 6500    | 5980.83                     | 0.49                         |
| 3       | 7710    | 6804.97                     | 5000    | 4413.08                     | 0.73                         |
| 4       | 7890    | 6679.94                     | 5500    | 4656.49                     | 0.87                         |
| 5       | 8130    | 6602.53                     | 7000    | 5684.83                     | 0.93                         |
| 6       | 8280    | 6450.21                     | 7500    | 5842.58                     | 0.96                         |
| 7       | 8580    | 6411.43                     | 6000    | 4483.52                     | 1.02                         |
| 8       | 9180    | 6580.13                     | 5500    | 3942.34                     | 1.09                         |
| 9       | 9840    | 6765.67                     | 5500    | 3781.62                     | 1.15                         |
| 10      | 10290   | 6786.64                     | 6000    | 3957.22                     | 1.20                         |
| 11      | 10650   | 6737.72                     | 7000    | 4428.55                     | 1.24                         |
| 12      | 11550   | 7009.21                     | 8000    | 4854.87                     | 1.26                         |
| 13      | 11790   | 6863.17                     | 5000    | 2910.59                     | 1.32                         |
| 14      | 12450   | 6951.92                     | 5500    | 3071.13                     | 1.38                         |
| 15      | 13050   | 6989.88                     | 6000    | 3213.74                     | 1.43                         |
| 16      | 13470   | 6920.71                     | 5000    | 2568.93                     | 1.49                         |
| 17      | 13680   | 6742.07                     | 5500    | 2710.63                     | 1.54                         |
| 18      | 14010   | 6623.22                     | 6000    | 2836.50                     | 1.58                         |
| 19      | 15060   | 6829.36                     | 5000    | 2267.38                     | 1.64                         |
| 20      | 16440   | 7151.23                     | 4500    | 1957.45                     | 1.72                         |
| 21      | 17340   | 7235.22                     | 7500    | 3129.42                     | 1.75                         |
| 22      | 17940   | 7180.41                     | 8500    | 3402.09                     | 1.77                         |
| 23      | 18630   | 7152.59                     | 9000    | 3455.36                     | 1.79                         |
| 24      | 19290   | 7104.06                     | 10500   | 3866.91                     | 1.80                         |
| Média   | ---     | ---                         | ---     | ---                         | 1.21                         |

### Tabela de Churn Rate

| Período | Cadastros | Cancelamentos | Usuarios ativos | Churn Rate |
| ------- | --------- | ------------- | --------------- | ---------- |
| 1       | 100       | 30            | 70              | 30.00      |
| 2       | 150       | 10            | 210             | 6.67       |
| 3       | 50        | 3             | 257             | 6.00       |
| 4       | 10        | 4             | 263             | 40.00      |
| 5       | 10        | 2             | 271             | 20.00      |
| 6       | 5         | 0             | 276             | 0.00       |
| 7       | 10        | 0             | 286             | 0.00       |
| 8       | 30        | 10            | 306             | 33.33      |
| 9       | 25        | 3             | 328             | 12.00      |
| 10      | 20        | 5             | 343             | 25.00      |
| 11      | 15        | 3             | 355             | 20.00      |
| 12      | 40        | 10            | 385             | 25.00      |
| 13      | 10        | 2             | 393             | 20.00      |
| 14      | 30        | 8             | 415             | 26.67      |
| 15      | 25        | 5             | 435             | 20.00      |
| 16      | 20        | 6             | 449             | 30.00      |
| 17      | 10        | 3             | 456             | 30.00      |
| 18      | 15        | 4             | 467             | 26.67      |
| 19      | 50        | 15            | 502             | 30.00      |
| 20      | 70        | 24            | 548             | 34.29      |
| 21      | 45        | 15            | 578             | 33.33      |
| 22      | 30        | 10            | 598             | 33.33      |
| 23      | 35        | 12            | 621             | 34.29      |
| 24      | 45        | 23            | 643             | 51.11      |
| Média   | ---       | ---           | ---             | 24.49      |

### Tabela de Custo de Aquisição de Cliente (CAC)

* Investimento = 40% da despesa total do período

  | Período | Investimento | Novos usuários | CAC    |
  | ------- | ------------ | -------------- | ------ |
  | 1       | 2000         | 70             | 28.57  |
  | 2       | 2200         | 140            | 15.71  |
  | 3       | 2600         | 47             | 55.32  |
  | 4       | 2000         | 6              | 333.33 |
  | 5       | 2200         | 8              | 275.00 |
  | 6       | 2800         | 5              | 560.00 |
  | 7       | 3000         | 10             | 300.00 |
  | 8       | 2400         | 20             | 120.00 |
  | 9       | 2200         | 22             | 100.00 |
  | 10      | 2200         | 15             | 146.67 |
  | 11      | 2400         | 12             | 200.00 |
  | 12      | 2800         | 30             | 93.33  |
  | 13      | 3200         | 8              | 400.00 |
  | 14      | 2000         | 22             | 90.91  |
  | 15      | 2200         | 20             | 110.00 |
  | 16      | 2400         | 14             | 171.43 |
  | 17      | 2000         | 7              | 285.71 |
  | 18      | 2200         | 11             | 200.00 |
  | 19      | 2400         | 35             | 68.57  |
  | 20      | 2000         | 46             | 43.48  |
  | 21      | 1800         | 30             | 60.00  |
  | 22      | 3000         | 20             | 150.00 |
  | 23      | 3400         | 23             | 147.83 |
  | 24      | 3600         | 22             | 163.64 |
  | Média   | ---          | ---            | 171.65 |

### Lifetime Value (LTV)

A partir de um plano mínimo de 12 meses, o LTV se estabelece em R$360,00 por usuário, uma vez que o valor mensal é de R$30,00 por mês. 

## Período de Retorno

O período de retorno é de 7 meses, onde os custos já foram cobertos pelos lucros

## Índice Benefício-Custo

O IBC médio previsto para o fim dos 24 meses é de 1,21.

## Benefício

* Preço mais baixo e usando moeda nacional

## Riscos

* Concorrentes bem estabelecidos no mercado como Trello, Notion e WorkStreams.
* Difícil migração de possíveis clientes que já utilizam de outras ferramentas

[Acesso ao google sheets com tabela](https://docs.google.com/spreadsheets/d/1HjwlqMgJIX85KQAqKURbBaViVdO8gh6UfqD9XL6KUmQ/edit?usp=sharing)