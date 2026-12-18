# MVP 03 | Transformações nas importações brasileiras de óleo diesel (2021–2025)

**Pós-graduação em Ciência de Dados | PUC-Rio**  
**Disciplina:** Análise de Dados e Boas Práticas  
**Autora:** Bruna Roedel Carvalho

## Por que escolhi este tema?

Minha atuação na área Tributária, no setor de distribuição de combustíveis, motivou a escolha de um problema relacionado à dinâmica do mercado brasileiro de derivados de petróleo. Ao longo da pós-graduação em Ciência de Dados, busquei aproximar o aprendizado técnico de questões que fazem sentido para minha trajetória profissional.

As mudanças nos fluxos internacionais de óleo diesel após o início da guerra entre Rússia e Ucrânia oferecem um contexto relevante para investigar, com dados públicos, como evoluíram os fornecedores, os volumes e os valores das importações brasileiras. O projeto é **acadêmico e independente**: não utiliza dados internos da empresa em que trabalho e não pretende avaliar suas operações.

## Pergunta de pesquisa e objetivo

**Como se transformaram as importações brasileiras de óleo diesel entre 2021 e 2025, especialmente quanto à origem dos fornecedores, à massa importada e aos valores comerciais?**

O objetivo é realizar uma análise exploratória e descritiva das importações brasileiras classificadas na **NCM 27101921**, contextualizando os resultados no período da guerra Rússia–Ucrânia, sem atribuir causalidade ao conflito.

### Hipóteses investigadas

- **H1 | Fornecedores:** houve mudança relevante na participação da Rússia entre os países de origem.
- **H2 | Quantidades e valores:** massa importada, valor FOB total e FOB por quilograma evoluíram de maneiras distintas.
- **H3 | Contexto internacional:** as variações anuais do Brent e do FOB/kg podem ser comparadas descritivamente, sem pressupor relação causal.

## Fontes e recorte

| Fonte | Uso na análise |
|---|---|
| **MDIC / Comex Stat** | Fonte principal: importações de óleo diesel, NCM 27101921, 2021–2025, por país e período; massa (kg), valor FOB (US$) e quantidade estatística (m³). |
| **ANP, Tabela 1.5** | Série de preços internacionais de petróleo para contextualizar o Brent. |
| **ANP, Tabela 2.60** | Conferência e contexto setorial, sem união automática à base principal. |
| **ANP, boletim setorial de 2024** | Fundamentação contextual sobre o mercado e as mudanças nos fluxos comerciais. |

Os arquivos de entrada estão na pasta [`dataset/`](dataset/). Materiais complementares e evidências estão em [`referencias/`](referencias/). As referências e condições de uso são detalhadas no notebook.

## Caminho analítico

O notebook foi organizado para conectar perguntas, preparação dos dados, visualizações e decisões metodológicas:

1. **Definição do problema e das fontes:** escopo, unidade de observação e hipóteses.
2. **Preparação reprodutível:** reorganização de colunas, construção de datas, indicadores derivados e verificações de integridade.
3. **Análise exploratória:** estatísticas descritivas e sete figuras para examinar fornecedores, massa, FOB/kg e Brent.
4. **Decisões documentadas:** manutenção e sinalização de valores extremos (D1); comparação entre média simples e indicador ponderado pela massa (D2); preservação dos escopos das fontes (D3).
5. **Síntese:** respostas a H1–H3, limitações e checklist de entrega.

**Tecnologias:** Python, pandas, NumPy, Matplotlib, Seaborn e Google Colab. O estudo é descritivo e exploratório; **não há treinamento de modelo preditivo**.

## Principais evidências

- A participação da **Rússia** nas importações analisadas passou de **0,205% (2021)** para **50,395% (2023)**, atingiu **65,439% (2024)** e ficou em **47,060% (2025)**.
- A massa importada foi de aproximadamente **12,127 milhões de toneladas em 2021** e **14,358 milhões em 2025**.
- O maior valor FOB anual da série analisada ocorreu em **2022**, aproximadamente **US$ 13,957 bilhões**; o FOB/kg ponderado também atingiu seu máximo naquele ano.
- Brent e FOB/kg apresentaram movimentos de mesma direção em alguns intervalos, mas **divergiram em 2024**. Essa comparação é descritiva e não demonstra causalidade.

Esses resultados se referem ao **recorte da NCM e das bases utilizadas**, não necessariamente à totalidade de conceitos de importação de diesel adotados por outras fontes.

## Qualidade dos dados e decisões

- A base analítica preparada contém **1.055 registros**, abrangendo **31 países** e o período de **2021 a 2025**.
- Registros com peso líquido zero não permitem calcular FOB/kg; foram preservados na base, com restrição de uso desse indicador.
- Valores extremos identificados pelo **IQR** foram sinalizados, não removidos automaticamente, pois podem representar operações legítimas.
- A comparação entre **média simples** e **FOB total / massa total** evidenciou que o critério de agregação altera a interpretação. O indicador ponderado foi adotado como principal.
- As verificações finais mostraram **diferença zero** nos totais de massa, FOB e quantidade estatística entre a base preparada e a visão final.

## Como reproduzir

1. Abra o [notebook no Google Colab](https://colab.research.google.com/github/roedelbruna/ciencia_de_dados_-analytics-/blob/main/MVP_03_Importacoes_Diesel/Importa%C3%A7%C3%B5es_Brasileiras_de_%C3%93leo_Diesel_2021-2025.ipynb).
2. Confira os arquivos disponíveis em [`dataset/`](dataset/) e as referências no próprio notebook.
3. No Colab, escolha **Ambiente de execução → Executar tudo**.
4. Verifique as tabelas, as sete figuras e as verificações finais.

O notebook foi executado integralmente em uma sessão reiniciada do Google Colab, sem erros, utilizando os arquivos disponibilizados no repositório.

## Limitações e interpretação responsável

- O período coincide com mudanças geopolíticas relevantes, mas **coincidência temporal não estabelece causa e efeito**.
- A análise anual Brent × FOB/kg utiliza **cinco observações anuais**, limitando inferências estatísticas.
- Comex Stat e ANP possuem diferenças de escopo e unidade; seus totais não devem ser tratados como intercambiáveis sem harmonização.
- Registros sem FOB/kg calculável e valores extremos exigem interpretação contextual; não são automaticamente erros.
- O valor FOB/kg de importação não equivale ao preço final pago pelo consumidor.

## Uso de inteligência artificial

Durante o desenvolvimento deste projeto, utilizei ferramentas de inteligência artificial como apoio técnico na elaboração e revisão de códigos Python, organização do notebook, construção de visualizações e identificação de possíveis inconsistências.

Esse apoio também contribuiu para a revisão da estrutura e da clareza do relatório. As sugestões foram examinadas criticamente, considerando os objetivos da investigação, os resultados obtidos e os requisitos da disciplina.

A escolha do tema, a definição do problema e das perguntas de pesquisa partiram do meu interesse em compreender as transformações nas importações brasileiras de óleo diesel, considerando sua relação com minha área de atuação profissional. As decisões metodológicas foram fundamentadas nas características dos dados e nas verificações realizadas. A interpretação dos resultados e a elaboração das conclusões partiram da minha análise das evidências obtidas, considerando criticamente as contribuições da IA.

---

Projeto acadêmico com dados públicos, desenvolvido a partir de um interesse profissional no setor de combustíveis.
