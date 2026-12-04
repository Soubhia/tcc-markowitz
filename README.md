# Impacto das Janelas Temporais na Otimização de Portfólios

Este repositório contém o código em Python utilizado no Trabalho de Conclusão de Curso (TCC) **Impacto das Janelas Temporais na Otimização de Portfólios**, desenvolvido no curso de Administração da Faculdade de Economia, Administração e Contabilidade de Ribeirão Preto (FEA-RP/USP), em 2026.

## Objetivo

Avaliar como a utilização de diferentes janelas históricas de estimação (3, 12 e 36 meses) influencia a composição e o desempenho fora da amostra de carteiras de ações brasileiras construídas pelo modelo de média-variância de Markowitz.

## Metodologia

O experimento utiliza dez ações selecionadas com base em sua participação no Ibovespa no último quadrimestre de 2024:

`VALE3`, `PETR4`, `ITUB4`, `PETR3`, `BBDC4`, `BBAS3`, `B3SA3`, `WEGE3`, `SBSP3` e `ELET3` (ticker atual `AXIA3` na fonte consultada).

As carteiras são formadas a partir de três janelas, todas encerradas em dezembro de 2024:

| Janela | Período de estimação |
| --- | --- |
| 3 meses | 01/10/2024 a 31/12/2024 |
| 12 meses | 01/01/2024 a 31/12/2024 |
| 36 meses | 01/01/2022 a 31/12/2024 |

Em cada janela, o notebook estima retornos e covariâncias a partir de preços diários ajustados, constrói a fronteira eficiente e seleciona a carteira de **maior Índice de Sharpe**, usando o algoritmo SLSQP. Os pesos devem somar 100%, com alocação entre 0% e 100% em cada ativo, sem vendas a descoberto ou alavancagem.

As três carteiras são avaliadas durante **2025**, por meio de uma estratégia **buy-and-hold**, sem rebalanceamentos. Como referência, o estudo utiliza uma carteira igualmente ponderada (**1/N**), com alocação inicial de 10% em cada ação.

Os resultados incluem composição das carteiras, retorno acumulado, volatilidade anualizada, Índice de Sharpe realizado, índice de concentração HHI, fronteiras eficientes e evolução do patrimônio.

## Fontes de dados

- **Yahoo Finance**, acessado pela biblioteca `yfinance`: séries históricas de preços ajustados das ações.
- **Banco Central do Brasil**, série SGS **432**: meta da taxa Selic, utilizada como referência de taxa livre de risco.

Os dados são consultados durante a execução e dependem da disponibilidade dos serviços. Atualizações ou revisões das séries podem alterar os resultados de uma reprodução futura.

## Como executar

1. Instale o Python e, opcionalmente, crie um ambiente virtual.
2. Instale as dependências:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Abra o notebook `Markowitz.ipynb` no **Google Colab** ou em um ambiente Jupyter.
4. Execute as células em ordem, do início ao fim.

**Observações:**

- O notebook original contém uma célula `!pip install sgs`, própria de ambientes de notebook. Ela é dispensável caso as dependências já tenham sido instaladas pelo `requirements.txt`.
- A exportação de alguns resultados usa caminhos como `/content/`, próprios do Google Colab. Para executar localmente, ajuste esses caminhos para uma pasta existente.
- É necessário acesso à internet para obter os preços e a série Selic.

## Arquivos do repositório

| Arquivo | Descrição |
| --- | --- |
| `Markowitz.ipynb` | Notebook com coleta dos dados, otimizações, backtesting e gráficos |
| `requirements.txt` | Bibliotecas necessárias à execução |
| `README.md` | Apresentação do projeto e instruções |
| `Resultados.md` | Apresentação dos Resultados do trabalho |

## Escopo e limitações

O estudo considera dez ações e um único período de avaliação fora da amostra (2025). Os resultados não estabelecem a superioridade de uma janela histórica em outros períodos ou condições de mercado. A simulação não incorpora tributação ou custos de transação.

## Autor

Carlos Alberto Prudente de Mello Soubhia — Administração, FEA-RP/USP (2026).
