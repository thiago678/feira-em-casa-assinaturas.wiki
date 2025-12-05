## Diagrama de Classes de Projeto — UC001 Assinar Serviço de Feira

O diagrama de classes representa a estrutura estática do sistema **Feira em Casa**, identificando entidades, atributos, responsabilidades e relacionamentos necessários para suportar o fluxo completo de assinatura semanal.

---

## **Principais Classes do Modelo**

### **Assinante**
Representa o cliente que utiliza o sistema.  
Atributos incluem `idAssinante`, `nome`, `celular`, `email`.  
Relaciona-se com várias assinaturas.

---

### **Assinatura**
Centraliza todas as informações da contratação: plano, cesta, pagamento e entrega.  
Contém atributos como `idAssinatura`, `status`, `protocolo`, `dataCriacao`.

**Relações:**
- 1 Assinante → N Assinaturas  
- 1 Assinatura → 1 Plano  
- 1 Assinatura → 1 Cesta  
- 1 Assinatura → 1 Pagamento  
- 1 Assinatura → 1 Endereco  
- 1 Assinatura → N Entregas  

---

### **Plano**
Define limites e valores da assinatura (frutas, legumes, verduras).  
Atributos incluem `idPlano`, `nome`, `valorBase`, `qtdFrutasPermitidas`, etc.

---

### **Catalogo**
Disponibiliza os produtos da semana, filtrados por tipo.  
Contém um conjunto de `Produto`.

---

### **Produto**
Representa itens classificados como **FRUTA**, **LEGUME** ou **VERDURA**.  
Associado a `ItemCesta`.

---

### **Cesta**
Agrupa todos os produtos escolhidos pelo assinante para aquela semana.  
Possui relação de **composição** com `ItemCesta`.

---

### **ItemCesta**
Une um produto e sua quantidade dentro da cesta.  
Relação:
- 1 `Cesta` → N `ItemCesta`
- N `ItemCesta` → 1 `Produto`

---

### **Endereco**
Contém os dados para entrega (`logradouro`, `numero`, `cidade`, `cep`).  
Associação: 1 Assinatura → 1 Endereco.

---

### **Pagamento**
Registra o resultado da transação.  
Atributos: `idPagamento`, `valor`, `status`, `dataPagamento`.

Relação:
- 1 Pagamento → 1 Cartao

---

### **Cartao**
Representa o cartão utilizado na compra.  
Armazena apenas dados seguros como `numeroMascarado`.

---

### **Entrega**
Representa uma entrega programada da assinatura.  
Associação: 1 Assinatura → N Entrega.

---

## **Relacionamentos (Resumo)**

- **Assinante 1 ── N Assinaturas**  
- **Assinatura 1 ── 1 Plano**  
- **Assinatura 1 ── 1 Cesta**  
- **Cesta 1 ◼── N ItemCesta** *(composição)*  
- **ItemCesta N ── 1 Produto**  
- **Catalogo 1 ◻── N Produto** *(agregação)*  
- **Assinatura 1 ── 1 Endereco**  
- **Assinatura 1 ── 1 Pagamento**  
- **Pagamento 1 ── 1 Cartao**  
- **Assinatura 1 ── N Entrega**

---

## **Descrição Geral**
O diagrama integra três grandes áreas do domínio:

1. **Assinante e Assinatura**  
2. **Produtos e Catálogo da Semana**  
3. **Entrega e Pagamento**

Ele garante coerência entre o modelo estático (classes) e o fluxo do sistema representado no **Diagrama de Sequência UC001**.

---

## Arquivo Complementar
O diagrama pode ser encontrado como:

- **Arquivo Draw.io:** [`uc001_sequencia_assinar_feira.drawio`  ](https://github.com/thiago678/feira-em-casa-assinaturas/blob/main/Diagrama%20de%20classes.drawio.png) está em commits
- **Imagem PNG:** <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/1cf486a6-4386-44f8-8ba8-8c5c7c471229" />