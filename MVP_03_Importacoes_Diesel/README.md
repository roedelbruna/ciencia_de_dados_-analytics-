#MVP 03 - Importações Brasileiras de Óleo Diesel (2021–2025)

## Sobre o projeto

Projeto desenvolvido na pós-graduação em Ciência de Dados da PUC-Rio, na disciplina Análise de Dados e Boas Práticas.

O estudo investiga as transformações nas importações brasileiras de óleo diesel entre 2021 e 2025, considerando o contexto da guerra Rússia–Ucrânia.

## Objetivo

Analisar a evolução dos países fornecedores, das quantidades importadas e dos valores comerciais por meio de análise exploratória de dados.

## Hipóteses

- *H1:* mudanças na participação da Rússia entre os países fornecedores. 
 - *H2:* evolução da massa importada, do valor FOB total e do FOB por quilograma. 
 - *H3:* comparação descritiva entre  preço médio anual do Brent e o FOB/kg.

## Fontes de dados

- *MDIC / Comex Stat:* importações brasileiras de óleo diesel, NCM 27101921, 2021–2025. 
 - *ANP:* Anuário Estatístico 2026, Tabela 1.5 (Brent e WTI) e Tabela 2.60 (referência complementar). 
 - *ANP:* Boletim Trimestral do Mercado de Combustíveis (2024), para contextualização.

## Estrutura do projeto

- dataset/: arquivos originais do Comex Stat e da ANP. 
 - referencias/: documentos e evidências das fontes. 
 - Notebook .ipynb: código, análises, gráficos e interpretações. Será publicado na pasta principal do MVP após a validação final.

## Metodologia

Foram utilizados Python, Pandas, NumPy, Matplotlib e Seaborn para análise exploratória, estatística descritiva, visualização de dados e verificações de integridade.

A base do Comex Stat foi reorganizada para observações por ano, mês, país fornecedor e NCM, preservando os totais dos indicadores originais. O FOB/kg foi calculado apenas para registros com peso líquido positivo. Valores extremos foram sinalizados pelo intervalo interquartil (IQR), sem exclusão automática.

O estudo é descritivo e exploratório, sem treinamento de modelos preditivos e sem alegações de causalidade.

## Reprodutibilidade

As bases estão na pasta dataset/ deste repositório. O notebook foi estruturado para carregá-las por URLs públicas do GitHub no Google Colab, sem credenciais adicionais.

Após a publicação do notebook, abra o arquivo .ipynb no Google Colab e execute as células na ordem, em uma sessão limpa. *A execução limpa e a publicação final ainda precisam ser confirmadas.*

## Limitações

- Os dados não demonstram que a guerra causou as mudanças observadas. 
 - Existem diferenças de escopo e unidade entre Comex Stat e ANP 2.60. 
 - A quantidade estatística em m³ foi preservada, mas não adotada como indicador principal devido a discrepâncias ainda não esclarecidas. 
 - A comparação Brent × FOB/kg considera poucos anos e indicadores com unidades diferentes.

## Uso de inteligência artificial

Ferramentas de IA foram utilizadas como apoio à organização do notebook, revisão dos códigos, estruturação das análises e elaboração das visualizações. As saídas foram examinadas e as interpretações revisadas criticamente durante o desenvolvimento do projeto.

## Autora

Bruna Roedel Carvalho 
 PUC-Rio - Pós-graduação em Ciência de Dados
