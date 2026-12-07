Desafio 02 — Aluguel de Imóveis em São Luís

Sobre o projeto

Este projeto foi desenvolvido como parte do Desafio 02 da Trilha de Ciência de Dados do Programa Trilhas.

O objetivo é investigar uma base de dados de anúncios de imóveis para aluguel em São Luís (MA), utilizando Python para realizar a preparação, exploração, análise estatística e visualização dos dados.

Integrantes

- Evelly Araujo Sales
- Gabriel
- Marcelo

Base de dados

A base original contém 328 registros e nove variáveis relacionadas às características dos imóveis, localização e valores de aluguel.

Após a remoção de oito registros duplicados, foram utilizados 320 anúncios nas análises.

A base foi escolhida por permitir a investigação de questões relacionadas aos preços, tipos, áreas e demais características dos imóveis.

Perguntas investigadas

1. Quais são os bairros mais caros?
2. Imóveis mobiliados têm aluguel mais caro?
3. Qual tipo de imóvel é mais ofertado?
4. Quais são os bairros com maior e menor área média dos imóveis?
5. Imóveis que aceitam animais são mais caros?
6. Bairros com aluguéis médios mais elevados apresentam imóveis com menores áreas médias?

Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

Estrutura do projeto

- "dados/imoveis_aluguel.csv": base de dados original.
- "ImoveisAluguel.ipynb": notebook contendo a preparação, análises, gráficos, teste de hipótese e conclusões.
- "requirements.txt": dependências necessárias.
- ".gitignore": configuração dos arquivos ignorados pelo Git.
- "README.md": documentação do projeto.

Principais resultados

Investigação| Resultado
Maior aluguel médio| Ponta d'Areia — R$ 3.160,42
Menor aluguel médio| Cohab — R$ 1.332,68
Aluguel médio dos mobiliados| R$ 2.479,67
Aluguel médio dos não mobiliados| R$ 1.941,35
Tipo mais frequente| Apartamento — 52,5%
Maior área média| Anil — 79,83 m²
Menor área média| Turu — 65,92 m²
Diferença média associada à aceitação de animais| Aproximadamente 2,09%
Correlação individual entre área e aluguel| 0,6213
Correlação entre as médias dos bairros| −0,0882
Maior aluguel médio por m²| Calhau — R$ 46,53/m²
Menor aluguel médio por m²| Anil — R$ 17,47/m²

Teste de hipótese

Foi realizado um teste t de Welch bilateral para comparar as médias dos valores de aluguel dos imóveis mobiliados e não mobiliados.

- Hipótese nula: igualdade entre as médias populacionais.
- Hipótese alternativa: diferença entre as médias populacionais.
- Nível de significância: 5%.
- Estatística t: 3,4295.
- Valor-p: 0,000801.

Como o valor-p foi inferior ao nível de significância, rejeitou-se a hipótese nula. Considerando os pressupostos do teste, existem evidências estatísticas de diferença entre as médias dos grupos.

Esse resultado não demonstra que a mobília seja a causa da diferença observada.

Como executar

No Linux, execute os seguintes comandos na raiz do repositório:

python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

Para executar integralmente o notebook:

python -m jupyter nbconvert --to notebook --execute --inplace ImoveisAluguel.ipynb

Também é possível abrir o notebook pelo VS Code ou Jupyter Notebook, selecionar o ambiente Python configurado e executar todas as células.

Conclusão

A análise identificou diferenças nos preços dos aluguéis entre bairros e características dos imóveis.

Os imóveis mobiliados apresentaram valores médios superiores, enquanto a aceitação de animais esteve associada a uma pequena diferença descritiva de preço.

A área apresentou associação positiva com o aluguel dos imóveis individuais. Entretanto, a comparação entre bairros não indicou uma tendência linear relevante de redução da área média conforme o aumento do aluguel médio.

Os resultados representam a base analisada e não devem ser automaticamente generalizados para todo o mercado imobiliário de São Luís.