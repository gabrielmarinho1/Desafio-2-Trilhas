# Desafio 02 — Investigando dados de imóveis para aluguel em São Luís

## Sobre o projeto

Este projeto foi desenvolvido como parte do Desafio 02 da trilha de Ciência de Dados do Programa Trilhas.

O objetivo é investigar uma base de dados de imóveis para aluguel em São Luís (MA), utilizando Python para realizar a limpeza, exploração, análise estatística e visualização dos dados.

## Perguntas investigadas

1. Quais são os bairros com os maiores e menores valores de aluguel?
2. Imóveis mobiliados apresentam aluguéis mais elevados?
3. Quais são os tipos de imóveis mais frequentes?
4. Quais bairros apresentam imóveis com maiores áreas médias?
5. Imóveis que aceitam animais apresentam valores de aluguel diferentes?
6. Imóveis com áreas maiores tendem a apresentar aluguéis mais elevados?

Também foi realizado um teste de hipótese para comparar os valores de aluguel de imóveis mobiliados e não mobiliados.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

## Estrutura do projeto

- `dados/`: contém a base de dados original.
- `ImoveisAluguel.ipynb`: notebook com o tratamento, as análises, os gráficos e as conclusões.
- `requirements.txt`: bibliotecas necessárias para executar o projeto.

## Principais resultados

- Ponta d'Areia apresentou a maior média de aluguel entre os bairros analisados.
- Cohab apresentou a menor média de aluguel.
- Apartamentos representaram 52,5% dos imóveis da base.
- Imóveis mobiliados apresentaram aluguel médio aproximadamente 27,73% maior que os não mobiliados.
- A correlação entre área e aluguel foi de 0,621.
- O teste de hipótese indicou diferença estatisticamente significativa entre as médias de aluguel dos imóveis mobiliados e não mobiliados.

## Equipe

- Evelly Araujo Sales
- Gabriel
- Marcelo

## Execução

Para executar o projeto, instale as dependências listadas em `requirements.txt`, abra o arquivo `ImoveisAluguel.ipynb` no Jupyter Notebook ou VS Code e execute as células.

A base de dados deve permanecer na pasta `dados/`, mantendo a estrutura original do projeto.# Desafio-2-Trilhas