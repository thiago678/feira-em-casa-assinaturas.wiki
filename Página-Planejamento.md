# Planejamento

**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

---

## Estratégia Geral

O projeto foi planejado em **sprints curtas**, com entregas incrementais de documentação, modelagem e código, seguindo a disciplina de **Projeto de Software**.

Como o projeto é individual, todas as atividades foram atribuídas a **Thiago Azevedo Bezerra de Menezes**.

---

## Sprints e Entregas

### Sprint 1 — Setup e Entendimento do Problema

- Criação do repositório GitHub (`feira-em-casa-assinaturas`);
- Configuração do `README.md` e da Wiki;
- Leitura e interpretação do enunciado da prova substitutiva;   
- Definição inicial das classes candidatas (Assinante, Plano, Produto, Cesta, etc.).

### Sprint 2 — Modelagem Conceitual e Protótipo

- Diagrama de Caso de Uso do UC001 — Assinar Serviço de Feira;
- Diagrama de Atividade do fluxo principal;
- Protótipo de telas do fluxo de assinatura;
- Primeira versão do Diagrama de Classes (modelo de domínio).

### Sprint 3 — Modelagem Detalhada e Banco de Dados

- Diagrama de Sequência do fluxo de assinatura;
- Refinamento do Diagrama de Classes de Projeto;
- Modelagem do banco de dados (tabelas, chaves, relacionamentos);
- Criação dos arquivos `Plano.csv` e `Produto.csv` com dados de exemplo.

### Sprint 4 — Implementação e Ajustes

- Implementação do fluxo de assinatura em Java;
- Criação das classes de modelo, serviço e controller;
- Simulação do processo de pagamento (mock da operadora de cartão);
- Testes básicos do fluxo principal;
- Atualização final da Wiki (todos os artefatos e referências).

---

## Definition of Done (DoD)

Uma tarefa é considerada concluída quando:

1. Existe **código, diagrama ou protótipo** correspondente no repositório;  
2. A Wiki possui **uma seção ou página** descrevendo o artefato;  
3. O **fluxo principal de assinatura** continua funcionando após as alterações;  
4. Os arquivos de dados (`Plano.csv` e `Produto.csv`) permanecem consistentes com o modelo.
