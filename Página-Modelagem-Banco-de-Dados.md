# Modelagem Banco de Dados
---

## Visão Geral

A modelagem de banco de dados do **Feira em Casa** apoia o fluxo de assinatura de planos, montagem de cestas e registro de pagamentos. As tabelas foram pensadas para futura implementação em um SGBD relacional (ex.: PostgreSQL ou MySQL).

Além do modelo lógico, foram criados arquivos CSV com dados fictícios para **Plano** e **Produto**:

- `Plano.csv` — planos disponíveis ao assinante;  
- `Produto.csv` — catálogo da semana com frutas, legumes e verduras.   

---

## Tabelas Principais

### Tabela `PLANO`

Baseada no arquivo `Plano.csv`:

- `id_plano` (PK, inteiro)
- `nome` (varchar)
- `valor_base` (decimal)
- `qtd_frutas_permitidas` (inteiro)
- `qtd_legumes_permitidos` (inteiro)
- `qtd_verdurass_permitidas` (inteiro)

Exemplos (Plano.csv):

- Básico — 2 frutas, 2 legumes, 2 verduras  
- Básico Plus — 4 frutas, 4 legumes, 4 verduras  
- Premium — 8 frutas, 8 legumes, 4 verduras   

### Tabela `PRODUTO`

Baseada no arquivo `Produto.csv`:

- `id_produto` (PK, inteiro)
- `nome` (varchar)
- `tipo` (varchar) — valores como **“Bandeja de Fruta”**, **“Bandeja de Legume”**, **“Bandeja de Verdura”**

O catálogo inclui diferentes frutas (banana, maçã, laranja...), legumes (cenoura, batata, tomate, etc.) e verduras (alface, rúcula, couve, etc.).

### Tabela `ASSINANTE`

- `id_assinante` (PK)
- `nome`
- `celular`
- `email` (opcional)
- outros campos de identificação se necessário

### Tabela `ASSINATURA`

- `id_assinatura` (PK)
- `id_assinante` (FK → ASSINANTE)
- `id_plano` (FK → PLANO)
- `id_cesta` (FK → CESTA)
- `id_endereco` (FK → ENDERECO)
- `id_pagamento` (FK → PAGAMENTO)
- `data_criacao`
- `status` (aguardando_aprovacao, aprovado, cancelado)
- `protocolo` (varchar)

### Tabela `CESTA`

- `id_cesta` (PK)
- `data_semana` (data de referência da semana)
- `status` (pendente, aprovado)

### Tabela `ITEM_CESTA`

- `id_item_cesta` (PK)
- `id_cesta` (FK → CESTA)
- `id_produto` (FK → PRODUTO)
- `quantidade` (inteiro)

### Tabela `ENDERECO`

- `id_endereco` (PK)
- `logradouro`
- `numero`
- `complemento`
- `bairro`
- `cidade`
- `cep`

### Tabela `PAGAMENTO`

- `id_pagamento` (PK)
- `valor_total`
- `status` (aprovado, recusado)
- `data_pagamento`
- `id_cartao` (FK → CARTAO)

### Tabela `CARTAO`

- `id_cartao` (PK)
- `nome_impresso`
- `numero_mascarado`
- `bandeira`
- `validade_mes`
- `validade_ano`

### Tabela `ENTREGA`

- `id_entrega` (PK)
- `id_assinatura` (FK → ASSINATURA)
- `data_prevista`
- `janela_horario`
- `status` (pendente, em_transporte, entregue)

## 🧩 Relação entre Modelo Lógico (SQL) e Classes Java

### Assinante.java → tabela ASSINANTE
Representa os dados do assinante no sistema.

### Plano.java → tabela PLANO
Regras do plano contratado.

### Produto.java → tabela PRODUTO
Itens disponíveis no catálogo.

### Catalogo.java → tabelas CATALOGO e CATALOGO_PRODUTO (N:N)
Lista semanal de produtos.

### Cesta.java → tabela CESTA
Cesta da semana.

### ItemCesta.java → tabela ITEM_CESTA
Itens dentro da cesta.

### Endereco.java → tabela ENDERECO
Local de entrega.

### Cartao.java → tabela CARTAO
Pagamento do assinante.

### Pagamento.java → tabela PAGAMENTO
Transação associada à assinatura.

### Assinatura.java → tabela ASSINATURA
Processo completo da assinatura.

### Entrega.java → tabela ENTREGA
Agendamento e status da entrega.

## 💾 Inserts de Exemplo — Banco de Dados Feira em Casa

### ASSINANTE
```sql
INSERT INTO Assinante (nome, celular, email)
VALUES 
('Thiago Azevedo', '11988887777', 'thiago@teste.com'),
('Maria Silva', '11999998888', 'maria@teste.com');

INSERT INTO Plano (nome, valor_base, qtd_frutas_permitidas, qtd_legumes_permitidos, qtd_verduras_permitidas)
VALUES
('Plano Básico', 39.90, 2, 2, 2),
('Plano Plus', 59.90, 4, 4, 4),
('Plano Premium', 89.90, 6, 6, 4);

INSERT INTO Produto (nome, tipo_produto)
VALUES
('Banana', 'FRUTA'),
('Maçã', 'FRUTA'),
('Cenoura', 'LEGUME'),
('Batata', 'LEGUME'),
('Alface', 'VERDURA'),
('Couve', 'VERDURA');

INSERT INTO Catalogo (data_semana)
VALUES (CURDATE());

INSERT INTO Catalogo_Produto (id_catalogo, id_produto)
SELECT 1, id_produto FROM Produto;

INSERT INTO Cesta (data_semana)
VALUES (CURDATE());

INSERT INTO Item_Cesta (id_cesta, id_produto, quantidade)
VALUES
(1, 1, 2),  -- 2 bananas
(1, 3, 1),  -- 1 cenoura
(1, 5, 2);  -- 2 alfaces

INSERT INTO Endereco (logradouro, numero, complemento, bairro, cidade, cep)
VALUES
('Rua Flores', '123', 'Apto 10', 'Centro', 'São Paulo', '01000-000');

INSERT INTO Assinatura (id_assinante, id_plano, id_cesta, id_endereco, protocolo, status, data_criacao)
VALUES
(1, 2, 1, 1, 'PRT-20250001', 'ATIVA', CURDATE());

INSERT INTO Entrega (id_assinatura, data_prevista, janela_horario, status)
VALUES
(1, CURDATE() + INTERVAL 3 DAY, '08:00 - 12:00', 'PENDENTE');


---

## Script SQL 

```sql
-- =========================================================
-- MODELAGEM SQL - PROJETO "FEIRA EM CASA"
-- =========================================================

-- (opcional)
CREATE DATABASE IF NOT EXISTS feira_em_casa;
USE feira_em_casa;

-- =========================================================
-- TABELA ASSINANTE
-- =========================================================
CREATE TABLE Assinante (
    id_assinante       BIGINT PRIMARY KEY AUTO_INCREMENT,
    nome               VARCHAR(120) NOT NULL,
    celular            VARCHAR(20)  NOT NULL,
    email              VARCHAR(120) NOT NULL UNIQUE
);

-- =========================================================
-- TABELA PLANO
-- =========================================================
CREATE TABLE Plano (
    id_plano                  BIGINT PRIMARY KEY AUTO_INCREMENT,
    nome                      VARCHAR(80)  NOT NULL,
    valor_base                DECIMAL(10,2) NOT NULL,
    qtd_frutas_permitidas     INT NOT NULL,
    qtd_legumes_permitidos    INT NOT NULL,
    qtd_verduras_permitidas   INT NOT NULL
);

-- =========================================================
-- TABELA PRODUTO
-- tipo_produto: FRUTA / LEGUME / VERDURA
-- =========================================================
CREATE TABLE Produto (
    id_produto    BIGINT PRIMARY KEY AUTO_INCREMENT,
    nome          VARCHAR(100) NOT NULL,
    tipo_produto  ENUM('FRUTA','LEGUME','VERDURA') NOT NULL
);

-- =========================================================
-- TABELA CATALOGO (lista de produtos da semana)
-- =========================================================
CREATE TABLE Catalogo (
    id_catalogo  BIGINT PRIMARY KEY AUTO_INCREMENT,
    data_semana  DATE NOT NULL
);

-- Catálogo x Produto (N:N)
CREATE TABLE Catalogo_Produto (
    id_catalogo  BIGINT NOT NULL,
    id_produto   BIGINT NOT NULL,
    PRIMARY KEY (id_catalogo, id_produto),
    FOREIGN KEY (id_catalogo) REFERENCES Catalogo(id_catalogo),
    FOREIGN KEY (id_produto)  REFERENCES Produto(id_produto)
);

-- =========================================================
-- TABELA CESTA (cesta semanal montada pelo assinante)
-- =========================================================
CREATE TABLE Cesta (
    id_cesta     BIGINT PRIMARY KEY AUTO_INCREMENT,
    data_semana  DATE NOT NULL
);

-- Itens da cesta
CREATE TABLE Item_Cesta (
    id_cesta     BIGINT NOT NULL,
    id_produto   BIGINT NOT NULL,
    quantidade   INT    NOT NULL,
    PRIMARY KEY (id_cesta, id_produto),
    FOREIGN KEY (id_cesta)   REFERENCES Cesta(id_cesta),
    FOREIGN KEY (id_produto) REFERENCES Produto(id_produto)
);

-- =========================================================
-- TABELA ENDERECO (endereço de entrega)
-- =========================================================
CREATE TABLE Endereco (
    id_endereco   BIGINT PRIMARY KEY AUTO_INCREMENT,
    logradouro    VARCHAR(150) NOT NULL,
    numero        VARCHAR(20)  NOT NULL,
    complemento   VARCHAR(60),
    bairro        VARCHAR(80)  NOT NULL,
    cidade        VARCHAR(80)  NOT NULL,
    cep           VARCHAR(15)  NOT NULL
);

-- =========================================================
-- TABELA CARTAO (dados básicos do cartão)
-- =========================================================
CREATE TABLE Cartao (
    id_cartao      BIGINT PRIMARY KEY AUTO_INCREMENT,
    id_assinante   BIGINT NOT NULL,
    nome_impresso  VARCHAR(120) NOT NULL,
    numero_mascarado VARCHAR(30) NOT NULL,
    bandeira       VARCHAR(20)  NOT NULL,
    validade_mes   INT NOT NULL,
    validade_ano   INT NOT NULL,
    FOREIGN KEY (id_assinante) REFERENCES Assinante(id_assinante)
);

-- =========================================================
-- TABELA ASSINATURA
-- status_assinatura: ATIVA / CANCELADA / SUSPENSA
-- =========================================================
CREATE TABLE Assinatura (
    id_assinatura  BIGINT PRIMARY KEY AUTO_INCREMENT,
    id_assinante   BIGINT NOT NULL,
    id_plano       BIGINT NOT NULL,
    id_cesta       BIGINT NOT NULL,
    id_endereco    BIGINT NOT NULL,
    protocolo      VARCHAR(40) NOT NULL UNIQUE,
    status         ENUM('ATIVA','CANCELADA','SUSPENSA') NOT NULL DEFAULT 'ATIVA',
    data_criacao   DATE NOT NULL,
    FOREIGN KEY (id_assinante) REFERENCES Assinante(id_assinante),
    FOREIGN KEY (id_plano)     REFERENCES Plano(id_plano),
    FOREIGN KEY (id_cesta)     REFERENCES Cesta(id_cesta),
    FOREIGN KEY (id_endereco)  REFERENCES Endereco(id_endereco)
);

-- =========================================================
-- TABELA PAGAMENTO
-- status: PENDENTE / APROVADO / RECUSADO
-- =========================================================
CREATE TABLE Pagamento (
    id_pagamento   BIGINT PRIMARY KEY AUTO_INCREMENT,
    id_assinatura  BIGINT NOT NULL,
    id_cartao      BIGINT NOT NULL,
    valor          DECIMAL(10,2) NOT NULL,
    status         ENUM('PENDENTE','APROVADO','RECUSADO') NOT NULL,
    data_pagamento DATETIME,
    FOREIGN KEY (id_assinatura) REFERENCES Assinatura(id_assinatura),
    FOREIGN KEY (id_cartao)     REFERENCES Cartao(id_cartao)
);

-- =========================================================
-- TABELA ENTREGA
-- status: PENDENTE / EM_ROTA / ENTREGUE / PROBLEMA
-- =========================================================
CREATE TABLE Entrega (
    id_entrega     BIGINT PRIMARY KEY AUTO_INCREMENT,
    id_assinatura  BIGINT NOT NULL,
    data_prevista  DATE NOT NULL,
    janela_horario VARCHAR(40) NOT NULL,
    status         ENUM('PENDENTE','EM_ROTA','ENTREGUE','PROBLEMA') NOT NULL DEFAULT 'PENDENTE',
    FOREIGN KEY (id_assinatura) REFERENCES Assinatura(id_assinatura)
);




