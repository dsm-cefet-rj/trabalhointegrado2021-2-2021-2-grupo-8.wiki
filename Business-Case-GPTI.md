# Business Case - Project Simple

Para que se pudesse propor o início do Gerenciamento do Projeto, houve uma pesquisa sobre o mercado em que o software se enquadra e foi simulado com base nesses dados as tabelas a serem apresentadas. A respeito do valor do produto foram consultados 3 concorrentes, onde o concorrente A possui um preço de 6 euros por pessoa (aproximadamente 39 reais), o concorrente B com um preço entre 5 a 10 dólares p.p. (29 a 58 reais) e o concorrente C a 8 dolares p.p. (em torno de 45 reais). Dessa forma estipulamos um preço de R$30,00 por pessoa. para as informações de Churn Rate e CAC não foi possível obter nenhuma informação a respeito e portanto esses números foram simulados.


Despesas fixas por 3 meses (tempo de execução do projeto):

* [Salario médio de um Gerente de Projetos](https://www.glassdoor.com.br/Sal%C3%A1rios/gerente-de-projetos-sal%C3%A1rio-SRCH_KO0,19.htm) é de R$10.000,00. É indicado pelo PMI que cada Gerente administre no máximo 3 projetos, portanto 10.000/3 ≈ 3.333. Tendo isso em mente consideraremos o salário de 3500 para cada um dos 3 Gerentes de Projetos que temos administrando, totalizando como despesa fixa **R$10.500,00**
* [Salario médio de um Desenvolvedor de Software](https://www.glassdoor.com.br/Sal%C3%A1rios/desenvolvedor-de-software-sal%C3%A1rio-SRCH_KO0,25.htm) é de R$4.700,00. Tendo em vista que os desenvolvedores trabalharão no projeto part-time, ou seja, durante menos que 8 horas diária e também a faixa salarial de um estagiário (de R$1.000,00 à R$1.800,00), consideraremos para cada desenvolvedor o salário de R$1.500,00. Dado que possuímos 3 desenvolvedores para esse projeto, teremos de despesa fixa **R$4.500,00**.

Com isso totalizaremos **R$15.000,00** por mês durante um período de 3 meses.

A estratégia de Marketing nesse período será usar as plataformas do Meta (Facebook, Instagram e Messenger) para as propagandas. O investimento de Marketing feito nesse período de 3 meses será de R$20,00 por dia totalizando R$600,00 por mês. Esse formato de propagando com essa quantia investida alcançará entre 1.800 e 5.300 pessoas e de 66 a 192 cliques por dia. Vamos considerar que 1% do mínimo de pessoas façam a assinatura paga, nesse caso seria 1 pessoa por dia, um total de 30 no mês.

Para o Churn Rate consideraremos que, se tratando de uma startup, [gire em torno de 4 a 5% ao mês.](https://www.zendesk.com.br/blog/churn-rate/) Porém, com os arrendodamentos da quantidade de usuarios novos e cancelamentos esse número pode variar.

Em relação aos meses seguintes, as despesas salariais serão de 1/3 (somente um gerente e um desenvolvedor) do valor da etapa de desenvolvimento para eventuais manutenções no produto.

Para os meses seguintes os valores de Marketing irão variar na expectativa de atrair mais clientes e tentar trazer retorno de forma viável. Nos cinco meses após o desenvolvimento optaremos por subir o orçamento do marketing para R$1500,00 e após esse período haverá um novo aumento, dessa vez para R$2400,00, até o fim do projeto.

## Valor Presente Líquido (VPL)

### Tabela VPL

| Período | Receita | VP Receita (r = 4.25% a.m.) | Despesa | VP Despesa (r = 4.25% a.m.) | Índice Benefício Custo (IBC) | Despesa salários | Despesa Marketing |
| ------- | ------- | --------------------------- | ------- | --------------------------- | ---------------------------- | ---------------- | ----------------- |
| 0       | 0       | 0.00                        | 15600   | 15600.00                    | 0.00                         | 15000            | 600               |
| 1       | 840     | 805.76                      | 15600   | 14964.03                    | 0.03                         | 15000            | 600               |
| 2       | 1680    | 1545.81                     | 15600   | 14353.98                    | 0.05                         | 15000            | 600               |
| 3       | 2520    | 2224.19                     | 6500    | 5737.00                     | 0.09                         | 5000             | 1500              |
| 4       | 4230    | 3581.26                     | 6500    | 5503.12                     | 0.16                         | 5000             | 1500              |
| 5       | 5940    | 4823.99                     | 6500    | 5278.77                     | 0.23                         | 5000             | 1500              |
| 6       | 7650    | 5959.43                     | 6500    | 5063.57                     | 0.31                         | 5000             | 1500              |
| 7       | 9360    | 6994.29                     | 6500    | 4857.14                     | 0.41                         | 5000             | 1500              |
| 8       | 11070   | 7934.86                     | 6500    | 4659.13                     | 0.50                         | 5000             | 1500              |
| 9       | 13620   | 9364.67                     | 7400    | 5088.00                     | 0.61                         | 5000             | 2400              |
| 10      | 16170   | 10664.72                    | 7400    | 4880.58                     | 0.73                         | 5000             | 2400              |
| 11      | 18720   | 11843.20                    | 7400    | 4681.61                     | 0.85                         | 5000             | 2400              |
| 12      | 21270   | 12907.87                    | 7400    | 4490.75                     | 0.98                         | 5000             | 2400              |
| 13      | 23820   | 13866.06                    | 7400    | 4307.67                     | 1.11                         | 5000             | 2400              |
| 14      | 26370   | 14724.66                    | 7400    | 4132.06                     | 1.25                         | 5000             | 2400              |
| 15      | 28920   | 15490.21                    | 7400    | 3963.61                     | 1.40                         | 5000             | 2400              |
| 16      | 31470   | 16168.87                    | 7400    | 3802.02                     | 1.54                         | 5000             | 2400              |
| 17      | 34020   | 16766.45                    | 7400    | 3647.02                     | 1.69                         | 5000             | 2400              |
| 18      | 36570   | 17288.44                    | 7400    | 3498.34                     | 1.84                         | 5000             | 2400              |
| 19      | 39120   | 17740.00                    | 7400    | 3355.73                     | 1.99                         | 5000             | 2400              |
| 20      | 41670   | 18126.01                    | 7400    | 3218.92                     | 2.15                         | 5000             | 2400              |
| 21      | 44220   | 18451.06                    | 7400    | 3087.69                     | 2.30                         | 5000             | 2400              |
| 22      | 46770   | 18719.49                    | 7400    | 2961.82                     | 2.46                         | 5000             | 2400              |
| 23      | 49320   | 18935.36                    | 7400    | 2841.07                     | 2.62                         | 5000             | 2400              |
| 24      | 51870   | 19102.52                    | 7400    | 2725.25                     | 2.78                         | 5000             | 2400              |
| Média   |         |                             |         |                             | 1.12                         |                  |                   |

### Tabela de Churn Rate

| Período | Cadastros | Cancelamentos | Usuarios ativos | Churn Rate | Pessoas alcançadas |
| ------- | --------- | ------------- | --------------- | ---------- | ------------------ |
| 1       | 30        | 2             | 28              | 6.67       | 66                 |
| 2       | 30        | 2             | 56              | 6.67       | 66                 |
| 3       | 30        | 2             | 84              | 6.67       | 66                 |
| 4       | 60        | 3             | 141             | 5.00       | 166                |
| 5       | 60        | 3             | 198             | 5.00       | 166                |
| 6       | 60        | 3             | 255             | 5.00       | 166                |
| 7       | 60        | 3             | 312             | 5.00       | 166                |
| 8       | 60        | 3             | 369             | 5.00       | 166                |
| 9       | 90        | 5             | 454             | 5.56       | 265                |
| 10      | 90        | 5             | 539             | 5.56       | 265                |
| 11      | 90        | 5             | 624             | 5.56       | 265                |
| 12      | 90        | 5             | 709             | 5.56       | 265                |
| 13      | 90        | 5             | 794             | 5.56       | 265                |
| 14      | 90        | 5             | 879             | 5.56       | 265                |
| 15      | 90        | 5             | 964             | 5.56       | 265                |
| 16      | 90        | 5             | 1049            | 5.56       | 265                |
| 17      | 90        | 5             | 1134            | 5.56       | 265                |
| 18      | 90        | 5             | 1219            | 5.56       | 265                |
| 19      | 90        | 5             | 1304            | 5.56       | 265                |
| 20      | 90        | 5             | 1389            | 5.56       | 265                |
| 21      | 90        | 5             | 1474            | 5.56       | 265                |
| 22      | 90        | 5             | 1559            | 5.56       | 265                |
| 23      | 90        | 5             | 1644            | 5.56       | 265                |
| 24      | 90        | 5             | 1729            | 5.56       | 265                |
| Média   |           |               |                 | 5.58       |                    |

### Tabela de Custo de Aquisição de Cliente (CAC)

| Período | Investimento | Novos usuários | CAC   |
| ------- | ------------ | -------------- | ----- |
| 1       | 600          | 30             | 20.00 |
| 2       | 600          | 28             | 21.43 |
| 3       | 600          | 28             | 21.43 |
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
| Média   |              |                | 26.93 |

### Lifetime Value (LTV)

A partir de um plano mínimo de 12 meses, o LTV se estabelece em R$360,00 por usuário, uma vez que o valor mensal é de R$30,00 por mês. 

## Período de Retorno

O período de retorno é de 13 meses, onde os custos já foram cobertos pelos lucros.

## Índice Benefício-Custo

O IBC médio previsto para o fim dos 24 meses é de 1,12.

## Benefício

* Preço mais baixo e usando moeda nacional

## Riscos

* Concorrentes bem estabelecidos no mercado como Trello, Notion e WorkStreams.
* Difícil migração de possíveis clientes que já utilizam de outras ferramentas

[Acesso ao google sheets com tabela](https://docs.google.com/spreadsheets/d/1HjwlqMgJIX85KQAqKURbBaViVdO8gh6UfqD9XL6KUmQ/edit?usp=sharing)