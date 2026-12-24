# Funil de aplicativo e teste A/A/B

🇬🇧 [Read in English](README.md)

Uma startup que vende produtos alimentícios por um aplicativo quer mudar as fontes de toda a interface. Este projeto estuda como os usuários avançam pelo funil de compra e testa se as novas fontes mudam o comportamento deles.

**Ferramentas:** Python, pandas, Matplotlib, SciPy, statsmodels

## Principais resultados

- **46% dos usuários vão da tela principal até o pagamento.** A maior perda está na primeira etapa: 40% dos usuários nunca abrem as ofertas.
- **As novas fontes não tiveram efeito significativo** em nenhum evento. A taxa de pagamento foi de 46,6% com as novas fontes e de 47,2% com as antigas (p = 0,60).
- **Recomendação:** a troca de fontes pode ser decidida por critérios de design, e o próximo experimento deve buscar levar mais usuários da tela principal às ofertas.

![Funil de compra](images/funnel.png)

![Resultados do teste A/B](images/ab_test.png)

## Etapas

1. **Preparação dos dados:** 244.126 eventos, com 413 duplicados removidos e os dias incompletos excluídos. A amostra final tem 7.534 usuários em uma semana.
2. **Funil:** montado com usuários únicos. Em cerca de três de cada quatro compradores, o pagamento foi registrado no mesmo segundo que o carrinho ou antes dele. Por isso, um funil que exige a ordem exata mostraria 6% de conclusão em vez de 46%.
3. **Experimento:** teste A/A para validar a divisão dos grupos e, depois, testes z de proporções com intervalos de confiança de 95%, correção de Bonferroni e cálculo da menor diferença detectável.

## Limitações

Os dados cobrem uma única semana. O teste conseguia detectar com segurança diferenças a partir de cerca de 3,4 pontos percentuais, então um efeito menor não pode ser descartado.

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook funnel_and_ab_test.ipynb
```

O notebook está em inglês. A base de dados foi fornecida pelo curso de Análise de Dados da TripleTen e não está incluída aqui. Para executar, coloque o arquivo `logs_exp_us.csv` na pasta `data/`. Ele é separado por tabulação e tem as colunas `EventName`, `DeviceIDHash`, `EventTimestamp` e `ExpId`.

## Sobre

Projeto desenvolvido durante o curso de Análise de Dados da TripleTen e depois revisado e ampliado por Davi D Dalemole.
