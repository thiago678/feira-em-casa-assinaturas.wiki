# Sequência de Telas

<img width="1920" height="1080" alt="UC001 — UC001 Assinar Serviço de Feira" src="https://github.com/user-attachments/assets/17d750a1-6402-4174-90de-4e1a1ef516f2" />


**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

---

## Fluxo Principal — UC001 Assinar Serviço de Feira

### 1. Tela “Bem-vindo ao Feira em Casa”

- Botão: **“Assinar agora”**
- Link para termos de uso e política de privacidade.

### 2. Tela “Validação de Celular”

- Campo: Número de celular  
- Botão: **“Enviar código por SMS”**
- Após envio:
  - Campo: Código recebido  
  - Botão: **“Validar código”**

### 3. Tela “Escolha seu Plano”

- Lista de planos disponíveis (dados de `Plano.csv`):
  - Básico
  - Básico Plus
  - Premium   
- Para cada plano, exibir:
  - Valor semanal
  - Quantidade permitida de frutas, legumes e verduras
- Botão: **“Continuar para montar a cesta”**

### 4. Tela “Escolha suas Frutas”

- Lista de produtos do tipo **Fruta** (filtrado de `Produto.csv`).
- Para cada fruta:
  - Nome
  - Campo de quantidade (até o limite do plano).
- Indicador de “quantidade restante”.
- Botão: **“Confirmar frutas”**

### 5. Tela “Escolha seus Legumes”

- Mesma lógica das frutas, para produtos do tipo **Legume**.

### 6. Tela “Escolha suas Verduras”

- Mesma lógica das frutas, para produtos do tipo **Verdura**.

### 7. Tela “Resumo da Cesta”

- Lista com:
  - Frutas selecionadas
  - Legumes selecionados
  - Verduras selecionadas
- Botões:
  - **“Editar seleção”**
  - **“Continuar para endereço”**

### 8. Tela “Endereço de Entrega”

- Campos:
  - Logradouro
  - Número
  - Complemento
  - Bairro
  - Cidade
  - CEP
- Botão: **“Confirmar endereço e continuar”**

### 9. Tela “Pagamento”

- Exibição do total da assinatura semanal.
- Campos do cartão:
  - Nome impresso
  - Número do cartão
  - Validade
  - CVV
- Botão: **“Confirmar pagamento”**

### 10. Tela “Confirmação de Assinatura”

- Mensagem de sucesso.
- Exibir:
  - Resumo do plano
  - Resumo da cesta
  - Endereço de entrega
  - **Número de protocolo da assinatura**
- Opções:
  - **“Ver detalhes da minha assinatura”**
  - **“Voltar para a página inicial”**
