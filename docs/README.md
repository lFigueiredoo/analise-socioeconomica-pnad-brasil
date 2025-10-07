# Projeto de Análise Socioeconômica do Brasil com a PNAD Contínua

## 1. Objetivo

O objetivo deste projeto é analisar a desigualdade de rendimento no Brasil, utilizando os dados da Pesquisa Nacional por Amostra de Domicílios Contínua (PNAD Contínua). A análise foca na evolução do rendimento médio, nas disparidades entre as Grandes Regiões do país e no impacto da escolaridade na renda das famílias.

## 2. Estrutura do Projeto

O projeto está organizado da seguinte forma:

-   **/data**: Contém os dados brutos (`raw`) e os dados tratados (`processed`).
-   **/notebooks**: Contém os notebooks Jupyter com o processo de análise.
    -   `01-exploracao_inicial.ipynb`: Primeiros passos e diagnóstico dos dados.
    -   `02-tratamento_dados.ipynb`: Limpeza, transformação e preparação dos dados.
    -   `03-testes_estatisticos.ipynb`: Análise aprofundada, testes e visualizações.
-   **/assets/imagens**: Armazena os gráficos gerados.
      - `evo_rendimento_médio.png`
      - `rdpc_escolaridade.png`
      - `rdpc_regressão_linear.png`
      - `regioes_rendimento_médio.png`
      - `regioes_rdpc.png`
-   **/docs**: Contém a documentação do projeto, como este README.

## 3. Metodologia

A análise foi conduzida utilizando técnicas estatísticas e de modelagem para garantir profundidade nos resultados:

-   **Estatística Descritiva e Visualização de Dados**: Foram a base da análise, utilizando as bibliotecas Pandas, Matplotlib e Seaborn para manipular os dados e gerar gráficos.
-   **Estatística Inferencial**: Foram aplicados testes de hipótese para validar as observações:
    -   **Teste T de Amostras Independentes**: Utilizado para comparar as médias de rendimento entre duas regiões.
    -   **ANOVA (Análise de Variância)**: Empregada para testar a significância estatística da diferença de rendimento entre os múltiplos níveis de escolaridade.
-   **Modelagem Preditiva**: Foi aplicado um modelo de Regressão Linear com a biblioteca Scikit-learn para identificar e visualizar a tendência geral de crescimento do rendimento ao longo do período analisado.

## 4. Análises e Resultados

### Evolução do Rendimento no Brasil

A análise da série histórica (2012-2019) mostra uma tendência geral de crescimento no rendimento médio do brasileiro, apesar de um período de queda entre 2014 e 2017. Um modelo de Regressão Linear foi aplicado aos dados, e a linha de tendência confirma que, no agregado, o crescimento foi positivo ao longo de todo o período.

![Tendência do Rendimento no Brasil](../assets/imagens/rdpc_regressão_linear.png)

### A Desigualdade Entre as Regiões

Ao comparar as Grandes Regiões em 2019, observa-se uma clara desigualdade de renda. A região Sudeste apresenta o maior rendimento médio de forma disparada. As regiões Norte e Nordeste possuem os menores rendimentos, enquanto Sul e Centro-Oeste ocupam posições intermediárias e muito parecidas entre si.

![Comparação do Rendimento por região em 2019](../assets/imagens/regioes_rendimento_médio.png)

### O Impacto Decisivo da Escolaridade

A análise do **Rendimento Domiciliar Per Capita (RDPC)** por nível de instrução mostra uma diferença colossal:  
quem possui ensino superior completo tem, em média, **mais de 4 vezes** o rendimento de quem possui apenas ensino médio completo.

O teste **ANOVA** confirmou essa diferença com **p < 0.001**, indicando alta significância estatística.

![Rendimento por Nível de Instrução em 2019](../assets/imagens/rdpc_escolaridade.png)

## 5. Conclusão

A análise dos dados da PNAD Contínua revelou uma forte desigualdade de renda no Brasil.  
As regiões **Sudeste** e **Sul** se destacam com rendimentos muito superiores às do **Norte** e **Nordeste**.  

O fator mais determinante foi a **escolaridade**, cuja influência sobre a renda é estatisticamente significativa, evidenciando um abismo social.  
Apesar das flutuações econômicas, a tendência geral do rendimento de 2012 a 2019 foi de **crescimento positivo**, como demonstrado pelo modelo de regressão linear.