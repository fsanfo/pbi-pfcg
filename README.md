# 📊 Power BI Avançado: Campos de Parâmetro, Grupos Calculados e Cálculos Visuais

Este repositório contém um projeto de Power BI focado em demonstrar e explorar três recursos avançados essenciais para a criação de relatórios dinâmicos e análises complexas:

1.  **Parameter Fields (Campos de Parâmetro):** Permite a criação de medidas e dimensões dinâmicas que podem ser alteradas pelo usuário final.
2.  **Calculated Groups (Grupos Calculados):** Uma poderosa ferramenta do Tabular Editor que simplifica a criação de múltiplas medidas relacionadas (ex: YTD, Mês Anterior, Variação) sem a necessidade de duplicar o código DAX.
3.  **Visual Calculations (Cálculos Visuais):** A nova e simplificada abordagem para realizar cálculos dentro do contexto visual, como médias móveis, percentuais do total e cálculos de vizinhança.

## 📁 Estrutura do Repositório

O projeto é composto pelos seguintes arquivos:

| Arquivo | Descrição |
| :--- | :--- |
| `report.pbix` | O arquivo principal do Power BI que contém o relatório e todos os exemplos práticos das técnicas mencionadas. |
| `fato_vendas.csv` | A fonte de dados simples utilizada no projeto, contendo o histórico de vendas (`Data`, `Receita_Total`, `Quantidade`, etc.). |
| `README.md` | Este arquivo, fornecendo uma visão geral e instruções. |

## 🛠️ Requisitos

Para visualizar e interagir com o projeto, você precisará ter instalado:

1.  **Power BI Desktop:** A ferramenta de desenvolvimento de relatórios da Microsoft.
2.  **(Opcional, para explorar Grupos Calculados):** [Tabular Editor 2 ou 3](https://www.sqlbi.com/tools/tabular-editor/) (necessário para criar e editar Grupos Calculados).

## 🚀 Como Executar

1.  **Clone o Repositório:** Faça o download ou clone este repositório para sua máquina local.
2.  **Abra o Relatório:** Abra o arquivo `report.pbix` usando o Power BI Desktop.
3.  **Configuração da Fonte de Dados:**
    * O Power BI deve carregar automaticamente o arquivo `fato_vendas.csv` se ele estiver na mesma pasta do `report.pbix`.
    * Se for solicitada a conexão da fonte de dados, aponte para o arquivo `fato_vendas.csv` que está na raiz deste repositório.

## 📄 Conteúdo do Relatório (`report.pbix`)

O relatório está organizado em páginas, cada uma dedicada a um dos tópicos:

| Página | Foco | O que Encontrar |
| :--- | :--- | :--- |
| **parameter fields** | Demonstra como usar parâmetros de campo para permitir que o usuário alterne entre diferentes dimensões ou medidas em um único visual. | Exemplos de seleção de eixos (X ou Y) e de medidas dinâmicas. |
| **calculated groups** | Ilustra a eficiência dos Grupos Calculados para aplicar cálculos de tempo (Time Intelligence) em várias medidas de forma centralizada. | Matriz com *N* medidas sendo analisadas por *N* cálculos (ex: YTD, Mês Anterior, Variação %). |
| **elegant line chart** | Apresenta a utilização de Cálculos Visuais diretamente no contexto de um visual para realizar análises temporais e apresentar rótulos personalizados de dimensão e variação. | Exemplos de PY, YoY e Min/Max em gráficos de linha