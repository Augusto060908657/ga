# 📊 Estudo de Caso — Marketplace Olist  

## 📌 Objetivo do Projeto  
Este projeto tem como finalidade realizar uma análise ponta a ponta utilizando a base pública **Brazilian E-Commerce Public Dataset by Olist**, disponível no Kaggle.  

A proposta é simular um **projeto real de consultoria em dados**, contemplando:  
- ETL e preparação de dados;  
- Construção de um **Star Schema**;  
- Análises exploratórias e estatísticas descritivas;  
- Cálculo de **KPIs e indicadores de negócio**;  
- Segmentação de clientes (Pareto, VIP, RFM e Coortes);  
- Avaliação de logística e SLA de entregas;  
- Análise de produtos e categorias;  
- Desenvolvimento de um **modelo preditivo simples** (opcional).  

---

## 📂 Estrutura dos Arquivos  

- **Estudo_de_Caso_Olist_Final.ipynb** → Notebook com todo o pipeline do projeto (ETL, análises, visualizações e respostas às perguntas de negócio).  
- **df_star_final.csv** → Tabela final no formato de **Star Schema**, utilizada como base para as análises.  
- **Tabelas intermediárias (CSV)** → Resultados parciais de limpeza, RFM, coortes, ranking de clientes e categorias.  
- **Apresentação (slides)** → Resumo visual com as principais descobertas e recomendações estratégicas.  
- **README.md** → Este documento, explicando metodologia, execução e resultados.  

---

## 🗂️ Dicionário de Dados  

Os principais datasets utilizados (derivados do Kaggle) foram:  

- **orders** → informações de pedidos (datas, status).  
- **order_items** → produtos, preços, vendedores e frete.  
- **customers** → clientes (ID único, cidade, estado).  
- **products** → categorias e atributos dos itens.  
- **payments** → métodos e valores de pagamento.  
- **sellers** → informações sobre vendedores.  
- **geolocation** → dados de localização aproximada.  
- **reviews** → avaliações e comentários de clientes.  

Variáveis derivadas no projeto:  
- **valor_total** = preço do item + frete.  
- **lead_time** = diferença entre data de compra e entrega.  
- **atraso** = entrega após data estimada (0/1).  
- **mês_compra** = mês da compra.  

---

## 🔎 Metodologia  

1. **ETL & Star Schema**  
   - Padronização de colunas, tratamento de nulos, ajuste de tipos de dados.  
   - Integração de tabelas e construção do **star schema** (fato: pedidos; dimensões: clientes, produtos, pagamentos, vendedores).  

2. **KPIs & Estatística Descritiva**  
   - Receita, número de pedidos, ticket médio, % de atrasos, review score médio.  
   - Análises por **região e categoria**.  
   - Identificação de **clientes VIP (p90)** e aplicação do **Princípio de Pareto**.  

3. **Clientes (RFM & Coortes)**  
   - Segmentação de clientes em perfis (Campeões, Promissores, Em risco etc.).  
   - Análise de retenção por coortes.  

4. **Logística & SLA**  
   - Tempo médio e mediano de entrega por região.  
   - Taxa de atrasos por estado e categoria de produto.  
   - Ranking dos estados com pior SLA.  

5. **Produtos & Categorias**  
   - Categorias líderes em receita e volume.  
   - Análise da relação frete x valor do pedido.  
   - Classificação de categorias por qualidade percebida (reviews).  

6. **Modelo Preditivo (opcional)**  
   - Modelo simples para prever atrasos (Regressão Logística / Árvore de Decisão).  
   - Métricas avaliadas: accuracy, F1-score, matriz de confusão.  
   - Interpretação das variáveis mais relevantes.  

---

## 📈 Principais Descobertas  

- Os **clientes VIPs (top 10%)** concentram a maior parte da receita, confirmando o efeito de Pareto.  
- Há variação significativa no **ticket médio por região**, destacando disparidades entre estados.  
- O **tempo médio de entrega** é razoável, mas alguns estados apresentam **SLA problemático**, exigindo otimização logística.  
- **Categorias específicas** apresentam alta receita, mas baixa avaliação de qualidade — oportunidade de revisão do catálogo e melhoria de fornecedores.  
- O **modelo preditivo** mostrou-se útil para identificar fatores que aumentam a probabilidade de atraso, como distância e valor do frete.  

---

## 🚀 Instruções de Execução  

1. Clonar este repositório ou baixar os arquivos compactados.  
2. Garantir a instalação das bibliotecas necessárias:  

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
