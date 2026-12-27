# Funil de aplicativo e teste A/A/B

🇬🇧 [Read in English](README.md)

Uma startup que vende produtos alimentícios por um aplicativo quer mudar as fontes de toda a interface. Este projeto estuda como os usuários avançam pelo funil de compra e testa se as novas fontes mudam o comportamento deles.

**Ferramentas:** Python, pandas, Matplotlib, SciPy, statsmodels

## Principais resultados

- **46% dos usuários que veem a tela principal chegam ao pagamento.** A maior perda está na primeira etapa: 40% param antes das ofertas. A partir do carrinho, 96% concluem o pagamento.
- **O experimento é confiável.** Os dois grupos de controle, que viram o mesmo aplicativo, não tiveram diferença significativa em nenhum evento nem etapa do funil.
- **As novas fontes não tiveram efeito significativo** em nenhum evento. A taxa de pagamento foi de 46,6% com as novas fontes e de 47,2% com as antigas (p = 0,60).
- **Recomendação:** a troca de fontes pode ser decidida por critérios de design, e o próximo experimento deve buscar levar mais usuários da tela principal às ofertas.

## O funil

![Funil de compra](images/funnel.png)

Um usuário conta em uma etapa se viu aquela tela **e todas as anteriores**. Dos 7.419 usuários que viram a tela principal, 4.482 também viram as ofertas, 3.580 destes também viram o carrinho e 3.429 destes também chegaram à tela de pagamento.

A ordem dos horários não é usada. Para cerca de três em cada quatro usuários que viram o carrinho e o pagamento, o pagamento foi registrado no mesmo segundo que o carrinho ou antes dele. Exigir a ordem exata mostraria só 6% dos usuários completando o caminho, o que é um problema de registro, não o comportamento real.

## Teste A/A: verificando o experimento

![Funil dos dois grupos de controle](images/aa_funnel.png)

Os grupos 246 e 247 viram as mesmas fontes, então deveriam se comportar de forma parecida. É o que acontece: os dois perdem usuários nos mesmos pontos, e as diferenças de cerca de 2 pontos percentuais são compatíveis com o acaso (p entre 0,13 e 0,23). Sem sinal de problema na divisão, os dois grupos podem ser reunidos e comparados com o das novas fontes.

## Teste A/B: o efeito das novas fontes

![Resultados do teste A/B](images/ab_test.png)

Todos os intervalos incluem o zero, então nenhuma das diferenças é significativa.

## Etapas

1. **Preparação dos dados:** 244.126 eventos, com 413 duplicados removidos e os dias incompletos excluídos. A amostra final tem 7.534 usuários em uma semana.
2. **Funil:** montado com usuários únicos, depois de verificar se os horários serviam para ordenar as etapas.
3. **Experimento:** teste A/A para validar a divisão dos grupos e, depois, testes z de proporções com intervalos de confiança de 95%, correção de Bonferroni e cálculo da menor diferença detectável.

## Limitações

Os dados cobrem uma única semana. O teste conseguia detectar com segurança diferenças a partir de cerca de 3,4 pontos percentuais, então um efeito menor não pode ser descartado.

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook funnel_and_ab_test.ipynb
```

O notebook está em inglês. A base de dados foi fornecida pelo curso de Análise de Dados da TripleTen e não está incluída aqui. Para executar, crie uma pasta `data/` e coloque nela o arquivo `logs_exp_us.csv`. Ele é separado por tabulação e tem as colunas `EventName`, `DeviceIDHash`, `EventTimestamp` e `ExpId`.

## Sobre

Projeto desenvolvido durante o curso de Análise de Dados da TripleTen e depois revisado e ampliado por Davi Djaymes Dalemole.
