# Diagrama de Sequência

**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

---

## Diagrama de Sequência — UC001 Assinar Serviço de Feira

O diagrama de sequência descreve a interação entre o **Assinante** e os principais componentes do sistema durante o processo de assinatura do serviço de feira.

### Participantes

- Ator: **Assinante**
- Objetos/Componentes:
  - `TelaAssinatura`
  - `AssinaturaController`
  - `AssinaturaService`
  - `PlanoRepository`
  - `ProdutoRepository`
  - `Cesta`
  - `PagamentoService`
  - `GatewayCartao` (representa a operadora de cartão)

### Principais Mensagens (resumidas)

1. Assinante informa número de celular na `TelaAssinatura`.
2. `AssinaturaController` solicita geração de código de validação.
3. Sistema envia SMS (representado por `GatewaySMS` ou similar).
4. Assinante informa código; `AssinaturaService` valida o código.
5. `AssinaturaService` consulta `PlanoRepository` para listar planos.
6. Assinante escolhe plano; controller registra escolha.
7. `AssinaturaService` consulta `ProdutoRepository` para frutas, legumes e verduras.
8. Assinante monta a **cesta da semana**, enviando as escolhas ao controller.
9. `AssinaturaService` cria a `Cesta` e associa ao assinante.
10. Assinante informa endereço de entrega.
11. Assinante informa dados de cartão.
12. `PagamentoService` envia requisição para `GatewayCartao`.
13. Caso aprovado, `AssinaturaService` grava a assinatura, atualiza status e gera protocolo.
14. `TelaAssinatura` exibe mensagem de sucesso e o número de protocolo.   

---

## Arquivo do Diagrama

- **Diagrama Draw.io:** [`uc001_assinar_servico_feira.drawio`  ](https://app.diagrams.net/?title=Diagrama%20sem%20nome.drawio&lightbox=1&page-id=AxAqsXYPXDCDJMYlV7jA&client=1)
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/1449666d-f8b0-4b0c-bf76-a47a1ca60439" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/f9acc0d1-19be-4f04-b0b9-7c260c54baf5" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/04cb63c6-8c3b-4838-afbf-26674553c1b3" />

