# 📊 Projeto de Modelagem Dimensional – Financial Sample (Star Schema)

Este projeto apresenta a construção de um **modelo dimensional no padrão Star Schema**, utilizando a base **Financial Sample**, com foco em análise de vendas. O modelo foi desenvolvido no **Power BI**, aplicando boas práticas de **Business Intelligence, modelagem de dados e DAX**.

---

## 🎯 Objetivo do Projeto

Criar um modelo dimensional a partir de uma tabela única, separando corretamente:

- Tabelas Dimensão
- Tabela Fato
- Dimensão Calendário gerada via DAX

O objetivo é permitir análises eficientes de vendas por:

- Produto  
- Período  
- País  
- Segmento  
- Descontos  
- Lucro  

---

## 🧱 Estrutura do Modelo (Star Schema)

![Modelo Star Schema](diagrama star schema vendas com dax.png)

O modelo foi organizado no formato de **estrela**, onde a tabela fato **F_Vendas** se relaciona com todas as tabelas dimensão em cardinalidade **1 : N (Um para Muitos)**.

---

## 🗂️ Tabelas do Modelo

### 🔹Tabela Fato

 **F_Vendas**  

- SK_ID  
- ID_Produto  
- Produto  
- Units Sold  
- Sales Price  
- Discount Band  
- Segment  
- Country  
- Profit  
- Date  

---

### 🔹 Tabelas Dimensão

- **D_Produtos**
- **D_Produtos_Detalhes**
- **D_Descontos**
- **D_Detalhes**
- **D_Calendario**

> A tabela **D_Detalhes** foi construída com os campos *Segment* e *Country*, pois a versão da base utilizada não possuía a coluna *Sellers*.

---

## ⚙️ Etapas de Construção do Projeto

1. Importação da base **Financial Sample** no Power BI  
2. Limpeza e organização dos dados no Power Query  
3. Duplicação da tabela original como **Financials_origem** (tabela backup)  
4. Criação das tabelas dimensão por **referenciamento**  
5. Criação da tabela fato **F_Vendas**  
6. Criação da tabela **D_Calendario** via DAX com a função `CALENDAR()`  
7. Criação dos relacionamentos no padrão **Star Schema**  
8. Organização do layout do modelo  
9. Exportação da imagem do modelo  

---

## 🧮 Principais Funções DAX Utilizadas

- `SUMMARIZE`
- `SELECTCOLUMNS`
- `DISTINCT`
- `CALENDAR`
- `ADDCOLUMNS`
- `MINX`, `MAXX`
- `AVERAGE`
- `MEDIAN`
- `MIN`, `MAX`
- `YEAR`, `MONTH`, `FORMAT`, `DAY`, `WEEKDAY`

---

## 🛠️ Ferramentas Utilizadas

- Power BI Desktop  
- Power Query  
- DAX  
- GitHub  

---

## 📁 Arquivos do Repositório

- `diagrama star schema vendas com dax.png` → Imagem do modelo dimensional  
- `star schema vendas diagrama.pbix` → Arquivo do Power BI  
- `README.md` → Documentação do projeto  

---

## ✅ Resultado Final

O projeto resultou em um **modelo dimensional otimizado para análises de vendas**, seguindo boas práticas de BI e modelagem de dados. O modelo está pronto para criação de dashboards e análises estratégicas.

---

## 👩‍💻 Autora

**Vanessa  da Silva**  
Estudante de Engenharia da Computação | Técnica em Informática  
Área de atuação: **Business Intelligence e Análise de Dados**

🔗 GitHub: <https://github.com/Van1723>
