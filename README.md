Repositório criado para hospedagem do MVP de Análise de Dados e Boas Práticas, da pós-graduação da PUC-Rio.<br>
Dezembro/2026

**Amanda Mariano Bandeira**<br>
**Curso: Data Science and Analytics**

# Produção e queima do gás natural nos campos brasileiros, 2020–2025

Análise exploratória e pré-processamento de dados de movimentação de gás natural por campo e mês, com dados dos painéis dinâmicos da ANP - Agência Nacional de Petróleo, Gás Natural e Biocombustíveis.

## Hipóteses estudadas

- **H1:** Entre 2020 e 2025, a destinação do gás difere conforme a profundidade do campo: em águas profundas, a maior parte da produção é reinjetada e a parcela de gás disponível para venda é menor do que em campos de terra e de águas rasas.
- **H2:** A intensidade de queima (queima/produção) é menor em águas profundas do que em águas rasas e também em terra, devido à tecnologia de redução de emissões de novas FPSOs (_Floating Production, Storage and Offloading_) presentes em campos de águas profundas, especialmente no pré-sal localizados na bacia de Santos.

A análise é descritiva. Não há treino de modelos.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `MVP_Analise_de_Dados_e_Boas_Praticas_Amanda_Mariano_Bandeira.ipynb` | Notebook com o relatório completo (código, resultados, interpretações, decisões D1 a D3 e checklist). |
| `MVP_Analise de Dados_Movimentacao de Gas.xlsx` | Exportação original do painel (31.577 linhas × 11 colunas). |

## Como executar no Google Colab

1. Abra o notebook no Colab pelo GitHub.
2. Execute todas as células em ordem.

Caso a URL não esteja acessível, o código lê `MVP_Analise de Dados_Movimentacao de Gas.xlsx` na pasta local do notebook. O anexo está salvo neste mesmo repositório do GitHub.

## Dependências

`pandas`, `numpy`, `matplotlib`, `seaborn` e `openpyxl` (já presentes no Colab). O notebook imprime as versões utilizadas.

## Dados

- **Fonte:** ANP, painéis dinâmicos de produção de petróleo e gás natural (https://www.google.com/url?q=https%3A%2F%2Fwww.gov.br%2Fanp%2Fpt-br%2Fcentrais-de-conteudo%2Fpaineis-dinamicos-da-anp%2Fpaineis-dinamicos-sobre-exploracao-e-producao-de-petroleo-e-gas%2Fpaineis-dinamicos-de-producao-de-petroleo-e-gas-natural).
- **Período analisado:** 2020-01 a 2025-12 (72 meses, anos completos). A exportação vai até 2026-11, mas novembro de 2026 é parcial, e 2026 fica fora do recorte de escopo (seção 2.1 do notebook), e os dados de 2026 permanecem em `df_origem`.
- **Unidade de observação:** campo em um mês. Valores em mil m³/d (metros cúbicos por dia).
- **Médias anuais por campo:** soma dos volumes mensais do ano dividida por 12 (meses sem registro ou com volume zero contam como zero).
- **Dicionário das variáveis:** seção 2.2 do notebook.

## Decisões de preparação

| Decisão | O que foi feito |
|---|---|
| D1 | Exclusão de 44 linhas sem nome de campo (não têm produção nem classificação). |
| D2 | Injeção ausente tratada como zero, e produção ausente mantida (a razão de queima usa somente linhas com produção). |
| D3 | Intensidade de queima por grupo resumida pela razão das somas, com a mediana por campo-ano como complemento. |

Valores extremos e negativos de gás disponível foram mantidos, com justificativa. Escalonamento, codificação e divisão treino/teste não se aplicam (análise descritiva, sem parâmetros aprendidos).
