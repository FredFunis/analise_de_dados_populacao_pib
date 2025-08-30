# 📊 Mini Projeto SQL - Análise de Dados Públicos (População & PIB)

Este projeto tem como objetivo simular uma análise de dados públicos
utilizando **MySQL**, com dados fictícios inspirados em informações do
**IBGE** sobre população e PIB dos estados brasileiros.

O foco é praticar **modelagem de dados**, **consultas analíticas** e o
uso de **recursos avançados em SQL** como *Views, Functions e
Procedures*.

------------------------------------------------------------------------

## 🗂 Criação do Banco de Dados

``` sql
DROP DATABASE IF EXISTS DadosPublicos;
CREATE DATABASE DadosPublicos;
USE DadosPublicos;
```

------------------------------------------------------------------------

## 🏗 Estrutura das Tabelas

### 1. Tabela `Estados`

``` sql
CREATE TABLE Estados (
  EstadoID INT PRIMARY KEY AUTO_INCREMENT,
  Nome VARCHAR(100) NOT NULL,
  Sigla CHAR(2) UNIQUE
);
```

### 2. Tabela `Populacao`

``` sql
CREATE TABLE Populacao (
  PopulacaoID INT PRIMARY KEY AUTO_INCREMENT,
  EstadoID INT,
  Ano INT,
  Habitantes BIGINT,
  FOREIGN KEY (EstadoID) REFERENCES Estados(EstadoID)
);
```

### 3. Tabela `PIB`

``` sql
CREATE TABLE PIB (
  PibID INT PRIMARY KEY AUTO_INCREMENT,
  EstadoID INT,
  Ano INT,
  PibTotal DECIMAL(15,2),  -- em milhões de reais
  PibPerCapita DECIMAL(15,2),
  FOREIGN KEY (EstadoID) REFERENCES Estados(EstadoID)
);
```

------------------------------------------------------------------------

## 📥 Inserindo Dados Fictícios

### Estados

``` sql
INSERT INTO Estados (Nome, Sigla) VALUES
('São Paulo', 'SP'),
('Minas Gerais', 'MG'),
('Rio de Janeiro', 'RJ'),
('Bahia', 'BA'),
('Paraná', 'PR');
```

### População (2020--2022)

``` sql
INSERT INTO Populacao (EstadoID, Ano, Habitantes) VALUES
(1, 2020, 46289333), (1, 2021, 46350000), (1, 2022, 46770000),
(2, 2020, 21292666), (2, 2021, 21380000), (2, 2022, 21430000),
(3, 2020, 17366189), (3, 2021, 17410000), (3, 2022, 17460000),
(4, 2020, 14930634), (4, 2021, 15000000), (4, 2022, 15120000),
(5, 2020, 11516840), (5, 2021, 11570000), (5, 2022, 11610000);
```

### PIB (2020--2022)

``` sql
INSERT INTO PIB (EstadoID, Ano, PibTotal, PibPerCapita) VALUES
(1, 2020, 2500000, 54000), (1, 2021, 2600000, 56000), (1, 2022, 2700000, 58000),
(2, 2020, 700000, 33000), (2, 2021, 730000, 34000), (2, 2022, 760000, 35500),
(3, 2020, 850000, 49000), (3, 2021, 870000, 50000), (3, 2022, 890000, 51000),
(4, 2020, 600000, 40000), (4, 2021, 620000, 41000), (4, 2022, 640000, 42000),
(5, 2020, 650000, 56000), (5, 2021, 670000, 57000), (5, 2022, 690000, 59000);
```

------------------------------------------------------------------------

## 🔎 Consultas Analíticas

### Ranking de estados por população em 2022

``` sql
SELECT e.Nome, p.Habitantes
FROM Populacao p
JOIN Estados e ON p.EstadoID = e.EstadoID
WHERE Ano = 2022
ORDER BY p.Habitantes DESC;
```

### Ranking de estados por PIB em 2022

``` sql
SELECT e.Nome, pib.PibTotal
FROM PIB pib
JOIN Estados e ON pib.EstadoID = e.EstadoID
WHERE Ano = 2022
ORDER BY pib.PibTotal DESC;
```

### Crescimento populacional (2020--2022)

``` sql
SELECT e.Nome,
  MAX(p.Habitantes) - MIN(p.Habitantes) AS CrescimentoAbsoluto,
  ROUND(((MAX(p.Habitantes) - MIN(p.Habitantes)) / MIN(p.Habitantes))*100, 2) AS CrescimentoPercentual
FROM Populacao p
JOIN Estados e ON p.EstadoID = e.EstadoID
WHERE Ano BETWEEN 2020 AND 2022
GROUP BY e.Nome;
```

### PIB per capita médio por estado (últimos 3 anos)

``` sql
SELECT e.Nome, ROUND(AVG(pib.PibPerCapita), 2) AS MediaPibPerCapita
FROM PIB pib
JOIN Estados e ON pib.EstadoID = e.EstadoID
GROUP BY e.Nome
ORDER BY MediaPibPerCapita DESC;
```

------------------------------------------------------------------------

## 🛠 Recursos Avançados

### VIEW: Resumo socioeconômico (2022)

``` sql
CREATE OR REPLACE VIEW Resumo2022 AS
SELECT e.Nome AS Estado,
       p.Habitantes AS Populacao,
       pib.PibTotal AS PIB_Total,
       pib.PibPerCapita AS PIB_PerCapita
FROM Estados e
JOIN Populacao p ON e.EstadoID = p.EstadoID AND p.Ano = 2022
JOIN PIB pib ON e.EstadoID = pib.EstadoID AND pib.Ano = 2022;
```

### FUNCTION: Crescimento populacional

``` sql
DELIMITER //
CREATE FUNCTION CrescimentoPopulacao(estado INT) RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
  DECLARE popInicial BIGINT;
  DECLARE popFinal BIGINT;
  DECLARE crescimento DECIMAL(10,2);

  SELECT Habitantes INTO popInicial FROM Populacao WHERE EstadoID = estado AND Ano = 2020;
  SELECT Habitantes INTO popFinal FROM Populacao WHERE EstadoID = estado AND Ano = 2022;

  SET crescimento = ((popFinal - popInicial) / popInicial) * 100;
  RETURN crescimento;
END//
DELIMITER ;
```

### PROCEDURE: Inserir novos dados

``` sql
DELIMITER //
CREATE PROCEDURE InserirDadosPublicos(
  IN estado INT,
  IN ano INT,
  IN habitantes BIGINT,
  IN pibTotal DECIMAL(15,2),
  IN pibPerCapita DECIMAL(15,2)
)
BEGIN
  -- Inserir população
  INSERT INTO Populacao (EstadoID, Ano, Habitantes)
  VALUES (estado, ano, habitantes);

  -- Inserir PIB
  INSERT INTO PIB (EstadoID, Ano, PibTotal, PibPerCapita)
  VALUES (estado, ano, pibTotal, pibPerCapita);
END//
DELIMITER ;
```

------------------------------------------------------------------------

## 🚀 Tecnologias Utilizadas

-   **MySQL**
-   **SQL (DDL, DML, DQL)**
-   Views, Functions, Procedures
-   Modelagem de dados relacional

------------------------------------------------------------------------

## 🎯 Objetivo do Projeto

-   Praticar **modelagem e manipulação de bancos de dados**\
-   Desenvolver consultas para **análises socioeconômicas**\
-   Utilizar **recursos avançados de SQL** em cenários de dados públicos

------------------------------------------------------------------------

## 📖 Próximos Passos

-   Criar **dashboards no Power BI** conectados ao banco.\
-   Expandir a base de dados para outros estados e anos.\
-   Realizar análises preditivas (projeções populacionais e econômicas).

------------------------------------------------------------------------

👤 **Autor:** [Frederico Feitosa
Funis](www.linkedin.com/in/frederico-funis-952123215)\
📧 **Contato:** disponível via LinkedIn
