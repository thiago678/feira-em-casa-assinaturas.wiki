# Modelagem Banco de Dados

**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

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

---

## Exemplo de Script SQL (trecho resumido)

```sql
CREATE TABLE PLANO (
    id_plano INT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL,
    valor_base DECIMAL(10,2) NOT NULL,
    qtd_frutas_permitidas INT NOT NULL,
    qtd_legumes_permitidos INT NOT NULL,
    qtd_verdurass_permitidas INT NOT NULL
);

CREATE TABLE PRODUTO (
    id_produto INT PRIMARY KEY,
    nome VARCHAR(80) NOT NULL,
    tipo VARCHAR(30) NOT NULL
);
