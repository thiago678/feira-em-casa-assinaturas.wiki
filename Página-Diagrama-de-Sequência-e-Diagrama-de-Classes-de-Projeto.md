# Diagrama de Sequência e Diagrama de Classes de Projeto

**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

---

## Classes Presentes no Projeto

Com base nas classes candidatas sugeridas no material da prova, o modelo final utiliza as seguintes classes principais:   

- **Assinante**
- **Assinatura**
- **Plano**
- **Cesta**
- **ItemCesta**
- **Produto**
- **Pagamento**
- **Cartao**
- **Endereco**
- **Entrega**
- **Catalogo**

Essas classes estão organizadas em um **Diagrama de Classes de Projeto**, que reflete:

- associações entre Assinante, Assinatura, Plano e Cesta;  
- composição entre Cesta e ItemCesta;  
- relacionamento entre Assinatura, Pagamento e Entrega;  
- uso de Cartao dentro de Pagamento;  
- vínculo entre Catalogo, Produto e Plano.

---

## Diagrama de Classes de Projeto

- **Arquivo Draw.io:** `modelo_classes_feira_em_casa.drawio`  
- **Imagem PNG:** (link da imagem após upload)

O diagrama detalha:

- Atributos principais (por exemplo, `Plano.idPlano`, `Plano.nome`, `Plano.valorBase`, `Plano.qtdFrutasPermitidas`, etc.);   
- Métodos básicos (`criarAssinatura`, `montarCesta`, `confirmarPagamento`, etc.);
- Multiplicidades (por exemplo, um Assinante pode ter várias Assinaturas; uma Cesta possui vários ItensCesta).

---

## Diagrama de Sequência

O **Diagrama de Sequência** do UC001 — Assinar Serviço de Feira — complementa o Diagrama de Classes, mostrando como os objetos colaboram em tempo de execução para:

1. Validar o assinante;
2. Selecionar o plano;
3. Montar a cesta;
4. Registrar endereço;
5. Executar o pagamento e gerar o protocolo.

- **Arquivo Draw.io:** `uc001_sequencia_assinar_feira.drawio`  
- **Imagem PNG:** (link a ser inserido)
