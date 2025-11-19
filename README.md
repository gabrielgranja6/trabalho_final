# trabalho_final
Trabalho final, data science

# Projeto: Pré-processamento de Dados – Pensamento Computacional

## Integrantes
- Gabriel Pasuch Granja
- Guilherme Vieira Marques

## Descrição do projeto
Este projeto consiste em aplicar técnicas de pré-processamento de dados usando Python e Pandas.  
O objetivo é transformar uma coluna textual do dataset em uma coluna numérica útil para análise da quantidade de uso das redes sociais e bem-estar.

## Conteúdo
trabalho_pynb.ipynb: O notebook principal contendo todo o código de análise.

## Fonte de Dados
Os dados são provenientes de um inquérito (Google Forms ou similar) e são carregados diretamente de uma planilha pública no formato CSV:
URL da Fonte de Dados: https://docs.google.com/spreadsheets/d/16qyOrv0wBxtQysGmTmNz7_UwU6xXeB-aFXt1wlT0MZ4/export?format=csv&gid=1206072769

## Pré-requisitos
Para executar o notebook, você precisará das seguintes bibliotecas Python:
pandas
matplotlib.pyplot (para visualizações)
seaborn (para visualizações mais avançadas, como o Violin Plot)

## Estrutura da Análise
O notebook segue os seguintes passos:

Carregamento e Visualização Inicial: O dataset é lido a partir do URL e é apresentada a visualização dos primeiros registos (df.head()).

Exploração das Colunas: São listados todos os 21 nomes das colunas, que representam as perguntas do inquérito.

Contagem de Frequências: É realizada a contagem de respostas para a coluna 'Quantas horas por dia, em média, você passa em redes sociais?'.

Transformação de Dados: Uma função (analisar_tempo_redes_sociais) é definida para converter as faixas de tempo de uso em redes sociais (e.g., "3-4 horas") para valores numéricos (e.g., 3.5), facilitando a análise quantitativa.

Cálculos Estatísticos: É calculada a média das horas de uso de redes sociais.

Visualização de Dados: São gerados gráficos (Histograma e Violin Plot) para visualizar a distribuição do tempo de uso de redes sociais.

Resultados Chave (Amostra)
A análise preliminar dos dados revelou:

Tempo de Uso Mais Comum: A maioria dos inquiridos passa 3-4 horas por dia em redes sociais.

Tempo Médio de Uso: A média numérica de horas diárias gastas em redes sociais é de aproximadamente 3.83 horas.

