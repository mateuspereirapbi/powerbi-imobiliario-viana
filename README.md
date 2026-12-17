# 📊 Projeção do Mercado Imobiliário — Viana do Castelo
<img width="1116" height="733" alt="image" src="https://github.com/user-attachments/assets/d9422548-a67f-4971-b75f-f59e84a03928" />


## 📌 Sobre o Projeto

Análise exploratória e preditiva do preço médio da habitação (€/m²) nos 10 concelhos do distrito de Viana do Castelo, desenvolvida em Power BI. Dados semestrais de janeiro de 2020 a junho de 2026, com previsão até 2028.

## 🛠️ Tecnologias & Metodologias

- **Power BI & DAX:** medidas dinâmicas, inteligência temporal (`CALCULATE`, `DATEADD`) e formatação personalizada.
- **Modelação de Dados:** esquema em estrela, com uma tabela de factos (preços) e dimensões de calendário e concelhos.
- **Previsão:** suavização exponencial (ETS) do Power BI, com intervalo de confiança de 95% e sazonalidade S=2 (dados semestrais).
- **Projeção a 12 meses:** taxa de crescimento anual composta calculada a partir dos dados desde junho de 2020 (cerca de 10% ao ano).
- **Fonte de dados:** relatórios de preços de habitação do Idealista (2020–2026).

## 💡 Principais Insights

- **Preço médio atual:** 1 378 €/m² (+77,6% face a junho de 2020; +18,3% nos últimos 12 meses).
- **Projeção a 12 meses:** 1 516 €/m².
- **Litoral vs interior:** Viana do Castelo (2 275 €/m²) e Caminha (1 974 €/m²) têm os preços mais altos, e Melgaço (693 €/m²) e Paredes de Coura (1 046 €/m²) os mais baixos.
- **Crescimento generalizado:** desde junho de 2020 os preços subiram em todo o distrito, com Ponte da Barca à frente (+119%). A exceção é Melgaço, com a menor subida (+25%).

## ⚠️ Limitações

- Os valores do Idealista são preços **pedidos** nos anúncios, não preços de venda.
- Valores nominais, sem ajuste à inflação.
- Nos concelhos com poucos anúncios (como Melgaço), a média oscila muito e a previsão tem um intervalo de confiança largo.
- A variação depende da data de base: para Melgaço, é de +5% face a janeiro de 2020 e de +25% face a junho de 2020.
- A previsão prolonga a tendência histórica e não antecipa mudanças em juros, crédito ou legislação.
- Esta análise tem fins informativos e não constitui aconselhamento financeiro.

## ▶️ Como abrir

Descarregar `Imob_Viana_2028.pbix` e abrir no **Power BI Desktop** (Windows).
