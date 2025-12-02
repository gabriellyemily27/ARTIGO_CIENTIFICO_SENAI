# Análise Estatística: Correlação entre Educação, Força de Trabalho e PIB

**Autores:** Erica Lelis de Jesus, Gabrielly Emily Pinheiro  
**Instituição:** SENAI Suíço-Brasileiro ‘Paulo Ernesto Tolle’

---

## 📄 Descrição do Projeto

Este projeto tem como objetivo analisar a correlação entre educação, força de trabalho e o Produto Interno Bruto (PIB) do Brasil, compreendendo o impacto de uma população qualificada sobre a economia. A análise considera dados de 2000 a 2024 provenientes de fontes públicas, como:

- **World Bank Data**: PIB do Brasil em dólares.  
- **IBGE / PNAD Contínua**: Dados sobre escolaridade e força de trabalho.  
- **ONU / Human Development Index (HDI)**: Dados sobre alfabetização e graduação.  

O estudo utiliza **análise estatística descritiva** e o **coeficiente de correlação de Pearson** para avaliar relações entre variáveis.

---

## 🧪 Metodologia

1. **Coleta de dados**: Extração de bases públicas sobre PIB, educação e força de trabalho.  
2. **Tratamento dos dados**:  
   - Interpolação de dados ausentes.  
   - Cálculo de variações anuais entre 2000 e 2024.  
3. **Análise estatística**:  
   - Aplicação de coeficiente de correlação de Pearson.  
   - Visualização com gráficos (ScatterPlots) para interpretação dos resultados.  
4. **Interpretação**: Avaliação do impacto da educação e força de trabalho sobre o PIB.

---

## 📊 Resultados

- Os dados brutos mostram correlação positiva, mas muito influenciada pelo crescimento populacional.  
- Ao analisar a variação anual (diferença entre anos consecutivos), as correlações diretas com o PIB são pouco significativas.  
- Evidencia-se que a qualificação educacional ainda não impacta diretamente o PIB brasileiro, indicando lacunas na formação profissional alinhada ao mercado.

---

## 🛠 Tecnologias Utilizadas

- Python 3.x  
- Bibliotecas:
  - `pandas` (manipulação de dados)
  - `numpy` (cálculos numéricos)
  - `matplotlib` e `seaborn` (visualização)
  - `scipy.stats` (análise estatística – correlação de Pearson)

---

## 🚀 Como Rodar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd nome_do_projeto
   ```

2. **Crie e ative um ambiente virtual (opcional, recomendado):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux / macOS
   venv\Scripts\activate     # Windows
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o notebook ou script principal:**
   ```bash
   jupyter notebook
   ```
   ou
   ```bash
   python main.py
   ```

5. **Visualize os resultados:**
   - O notebook exibe tabelas, gráficos e análises de correlação.  
   - Gráficos como ScatterPlots e tabelas de correlação permitem interpretar a relação entre educação, força de trabalho e PIB.

---

## 📂 Estrutura do Projeto

```
├── data/               # Bases de dados (bruto e tratado)
├── notebooks/          # Notebooks de análise e visualização
├── scripts/            # Scripts em Python para processamento e análise
├── requirements.txt    # Dependências do Python
└── README.md           # Este arquivo
```

---

## ⚖ Considerações Finais

- A análise evidencia que o investimento em educação é essencial para o desenvolvimento econômico, mas o impacto ainda não é claramente refletido no PIB.  
- Sugere-se maior alinhamento entre educação, tecnologia e mercado de trabalho para alavancar a produtividade nacional.

---

## 📚 Referências

- BECKER, Gary. *Human Capital: A Theoretical and Empirical Analysis*. Chicago: The University of Chicago Press, 1964.
- CARVALHO, Sandro Sacchet de; REIS, Maurício Cortez. *A evolução da sobre-educação no Brasil e o papel do ciclo econômico entre 2012 e 2023*. Rio de Janeiro: Ipea, 2024.
- FUNDAÇÃO GETULIO VARGAS. *Desindustrialização no Brasil: um resumo da evidência*. FGV IBRE, 2021.
- IBGE. *Pesquisa Nacional por Amostra de Domicílios Contínua*. IBGE, 2025.
- OECD. *Education at a Glance 2022: OECD Indicators*. Paris: OECD Publishing, 2022.
- ONU. *Data Portal Population Division*. Portal das Nações Unidas, 2025.
- WORLD BANK. *Brazil overview*. Washington, D.C.: World Bank, 2024.
- WORLDOMETER. *PIB do Brasil*. 2025.

