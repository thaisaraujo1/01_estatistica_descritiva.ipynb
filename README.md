# Análise Estatística de Visualizações em Streaming

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/thaisaraujo1/01_estatistica_descritiva.ipynb/blob/main/Desafio2_Estatistica_Python.ipynb)

Análise exploratória e estatística descritiva em Python sobre uma base fictícia de streaming de filmes, investigando o comportamento do tempo assistido e a relação entre o dispositivo utilizado e a conclusão dos títulos.

## Pergunta de Negócio

> **Existe relação entre o dispositivo utilizado e a tendência de concluir ou abandonar filmes em uma plataforma de streaming?**

## Dados Utilizados

A análise cruza uma tabela dimensão e uma tabela fato (55.000 registros de visualizações, sem valores ausentes, duplicatas ou quebras de integridade referencial em `filme_id`):

* **Tabela Dimensão (`filmes.csv`):** 10.300 registros e 7 colunas (`filme_id`, `titulo`, `genero`, `ano_lancamento`, `duracao_min`, `classificacao_indicativa`, `diretor`).
* **Tabela Fato (`visualizacoes.csv`):** 55.000 registros e 7 colunas (`visualizacao_id`, `filme_id`, `usuario_id`, `data_hora_inicio`, `tempo_assistido_min`, `dispositivo`, `concluido`).

## O Que Foi Feito no Notebook

1. **Configuração e carregamento:** integração com Google Drive e upload/organização automática dos arquivos CSV no Google Colab.
2. **Auditoria de qualidade dos dados:** conferência de tipos de dados, valores ausentes, linhas duplicadas e validação da chave estrangeira (`filme_id`).
3. **Estatística descritiva (`tempo_assistido_min`):** cálculo de média, mediana, moda, desvio padrão, variância, mínimo, máximo, amplitude, assimetria (`skew`), percentis e distribuição por faixas.
4. **Comparação entre grupos:** cruzamento das tabelas (`merge`) e análise do tempo assistido e da taxa de conclusão por `dispositivo`, `concluido` e `genero`.
5. **Análise de outliers (regra do IQR):** verificação dos limites estatísticos e comparação das métricas antes e depois do filtro.
6. **Visualização gráfica:** histograma com curvas de média/mediana e KDE, além de boxplot para avaliação de dispersão.

## Principais Resultados

* **Tempo assistido geral:** média de **90,93 min**, mediana de **88,00 min**, moda de **74,00 min** e desvio padrão de **35,26 min** (variando de **2 a 183 min**). A assimetria é leve (**0,22**), com maior concentração entre **74,4 e 110,6 min** (19.183 visualizações).
* **Taxa de conclusão por dispositivo:**
  * **Celular:** 17,47% (2.883 concluídas de 16.503)
  * **Tablet:** 17,08% (953 de 5.581)
  * **Smart TV:** 16,92% (3.721 de 21.994)
  * **Console:** 16,61% (454 de 2.734)
  * **Computador:** 16,50% (1.351 de 8.188)
* **Outliers:** a regra do IQR (`-11,50` a `192,50` min) não identificou nenhum outlier entre os 55.000 registros, mantendo a base integral.

## Conclusão e Limitações

A diferença entre a maior e a menor taxa de conclusão por dispositivo é de apenas **0,97 ponto percentual** (celular vs. computador), e as médias de tempo assistido também ficam próximas entre dispositivos e gêneros. Na prática, o dispositivo isoladamente não aponta uma diferença expressiva na conclusão dos filmes.

* **Próximo passo sugerido:** investigar variáveis adicionais — como duração total do filme em relação ao tempo assistido, gênero e horário de início — antes de propor alterações de produto com base no dispositivo.
* **Limitação:** base sintética/fictícia com 55.000 eventos; os achados são descritivos e não indicam causalidade.

## Ferramentas

* **Linguagem:** Python 3
* **Bibliotecas:** `pandas`, `seaborn`, `matplotlib`, `pathlib`, `shutil`
* **Ambiente:** Google Colab / Google Drive
