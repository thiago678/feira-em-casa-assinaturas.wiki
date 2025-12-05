
**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

---

## Diagrama de Sequência — UC001 Assinar Serviço de Feira

O diagrama de sequência descreve a interação entre o **Assinante** e os principais componentes do sistema durante o processo completo de assinatura da feira.  
Ele documenta a dinâmica desde a validação do celular até o pagamento e a criação da assinatura.

---

## **Participantes do Processo**

### **Ator Principal**
- **Assinante**

### **Objetos / Componentes Internos**
- `TelaAssinatura`  
- `AssinaturaController`  
- `AssinaturaService`  
- `GatewaySMS`  
- `Catalogo`  
- `Cesta`  
- `PagamentoService`  
- `GatewayCartao`  
- `Assinatura`  
- `Entrega`  

---

## **Fluxo Descritivo (Resumo Detalhado)**

### **1. Validação do Celular**
1. O assinante informa seu número na `TelaAssinatura`.  
2. O `AssinaturaController` solicita ao `AssinaturaService` a geração do código.  
3. O `GatewaySMS` envia o código.  
4. O assinante digita o código, e o sistema valida.  
   - Se válido → continua o fluxo.  
   - Se inválido → solicita novo código.

---

### **2. Seleção do Plano**
5. O sistema apresenta os planos disponíveis.  
6. O assinante escolhe o plano desejado e o controller confirma a escolha.

---

### **3. Listagem dos Produtos e Montagem da Cesta**
7. O `Catalogo` fornece listas de:
   - frutas  
   - legumes  
   - verduras  
8. O assinante escolhe os itens permitidos pelo plano.  
9. A `Cesta` é criada e recebe cada item escolhido.

---

### **4. Registro do Endereço**
10. O endereço do assinante é informado, validado e armazenado.

---

### **5. Pagamento**
11. O assinante informa os dados do cartão.  
12. O `PagamentoService` envia a transação ao `GatewayCartao`.  
13. Se aprovado:
   - O pagamento é registrado.  
   - A `Assinatura` é criada.  
   - Um **protocolo** é gerado.  
   - A entrega é agendada pela classe `Entrega`.  

### **6. Conclusão**
14. A `TelaAssinatura` exibe o resumo final da assinatura, protocolo e detalhes da entrega.

---

## **Arquivo Complementar**
O diagrama completo em PlantUML está disponível como:



---

## Arquivo do Diagrama

- **Diagrama Draw.io:** https://github.com/thiago678/feira-em-casa-assinaturas/blob/main/Diagrama%20de%20sequencia.drawio.png está nos commits

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/44f696ff-9a0e-48ed-bb4c-8d8a938c37e8" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/533d807d-1130-4e18-b732-9112525ee88b" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/f9acc0d1-19be-4f04-b0b9-7c260c54baf5" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/04cb63c6-8c3b-4838-afbf-26674553c1b3" />

