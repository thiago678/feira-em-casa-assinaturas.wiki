
---

## 3. WIKI — Páginas e conteúdos

---

### 3.1. Página **Home**

```markdown
# Feira em Casa — WIKI

**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

---

## Visão Geral do Projeto

O **Feira em Casa** é um sistema de assinatura semanal de produtos de feira (frutas, legumes e verduras) entregues na casa do assinante. O objetivo é permitir que o usuário:

1. Informe seu número de celular e valide um código recebido por SMS;  
2. Selecione um **plano de assinatura** semanal;  
3. Monte sua **cesta da semana**, escolhendo frutas, legumes e verduras respeitando os limites do plano;  
4. Informe o **endereço de entrega**;  
5. Realize o **pagamento** com cartão de crédito;  
6. Receba a confirmação da assinatura com um **número de protocolo**.   

O projeto foi desenvolvido individualmente por **Thiago Azevedo Bezerra de Menezes** na disciplina **Projeto de Software**.

---

## Cenário de Uso Principal

### UC001 — Assinar Serviço de Feira

- **Ator Principal:** Assinante  
- **Ator Secundário:** Operadora de Cartão de Crédito  
- **Objetivo:** Realizar a assinatura de um plano de entrega semanal de produtos de feira (frutas, legumes e verduras) em domicílio.  
- **Pré-condições:**
  - Planos de assinatura cadastrados;
  - Catálogo de produtos da semana atualizado;   
- **Pós-condições:**
  - Assinante validado e armazenado;
  - Plano de assinatura associado ao assinante;
  - Cesta semanal cadastrada com os itens selecionados;
  - Endereço de entrega armazenado;
  - Pagamento aprovado e protocolo gerado.

---

## Escopo do Projeto

- Modelagem UML do caso de uso **Assinar Serviço de Feira** (caso de uso, atividade, sequência e classes);
- Protótipo das principais telas do fluxo de assinatura;
- Implementação em Java do fluxo principal do caso de uso;
- Modelagem inicial de banco de dados para suporte ao cadastro de planos, produtos, assinantes e assinaturas;
- Documentação do projeto na Wiki do GitHub.

---

## Artefatos Entregues

- **Diagramas UML:**
  - Diagrama de Caso de Uso
  - Diagrama de Atividades
  - Diagrama de Sequência
  - Diagrama de Classes de Projeto
- **Protótipo de Telas (wireframes)**
- **Código Java** com foco no fluxo de assinatura
- **Modelagem de Banco de Dados** (tabelas, relacionamentos e exemplos de dados)
- **Documentação** (esta Wiki + README)
