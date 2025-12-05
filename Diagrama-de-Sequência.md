# Diagrama de Sequência

**Links rápidos:**  
Home • Diagrama de Sequência • Sequência de Telas • Planejamento • Protótipo • Diagrama de Sequência e Diagrama de Classes de Projeto • Contribuição Individual • Modelagem Banco de Dados • Referências

---

## Diagrama de Sequência — UC001 Assinar Serviço de Feira

O diagrama de sequência apresenta de forma estruturada todas as interações entre o Assinante e os componentes internos do sistema durante o processo completo de assinatura do serviço de feira.
O fluxo inicia na validação do celular e termina na confirmação do pagamento, criação da assinatura e agendamento da entrega.

Participantes do Processo
Ator Principal:

Assinante

Objetos / Componentes Internos do Sistema:

TelaAssinatura — Interface gráfica onde o assinante realiza as ações.

AssinaturaController — Camada que coordena o fluxo entre a tela e os serviços.

AssinaturaService — Contém a lógica central da assinatura (validação, plano, cesta, endereço, protocolo).

GatewaySMS — Serviço externo responsável pelo envio do código de validação via SMS.

Catalogo — Responsável por fornecer os produtos da semana por tipo (frutas, legumes, verduras).

Cesta — Representa a cesta semanal montada pelo assinante.

PagamentoService — Serviço responsável por processar e validar pagamentos.

GatewayCartao — Operadora que autoriza ou recusa transações com cartão.

Assinatura — Entidade criada após aprovação do pagamento.

Entrega — Responsável pelo agendamento da entrega da cesta.

Descrição do Fluxo — Principais Mensagens
1. Validação de Celular

O assinante informa seu número de celular na TelaAssinatura.

O AssinaturaController solicita ao AssinaturaService a geração de um código de validação.

O AssinaturaService gera o código e envia via GatewaySMS.

O assinante digita o código recebido; o sistema valida o código.

Se válido → prossegue.

Se inválido → o sistema solicita novo código.

2. Seleção do Plano

O sistema solicita ao AssinaturaService a lista de planos disponíveis.

O assinante escolhe um plano e o AssinaturaController registra a seleção.

3. Listagem de Produtos e Montagem da Cesta

O AssinaturaController consulta o Catalogo para listar produtos por tipo:

frutas

legumes

verduras

O assinante escolhe os itens desejados em cada categoria.

O AssinaturaService cria uma Cesta e adiciona cada item selecionado.

4. Registro do Endereço

O assinante informa seu endereço; o sistema registra e exibe o resumo do endereço.

5. Pagamento

O assinante informa os dados do cartão de crédito.

O PagamentoService envia a transação ao GatewayCartao.

Se aprovado:

O pagamento é registrado.

O AssinaturaService cria a Assinatura, gera o protocolo e agenda a entrega via Entrega.

A TelaAssinatura exibe a confirmação, o protocolo e os dados da entrega.

Resumo do Processo

O caso de uso UC001 abrange:

Validação de identidade via SMS

Escolha do plano

Seleção detalhada dos itens da cesta

Registro do endereço

Processamento do pagamento

Criação da assinatura, geração do protocolo e agendamento da entrega

Cada etapa é refletida diretamente no diagrama de sequência completo, demonstrando o papel de cada participante e a ordem precisa de mensagens necessárias para concluir a assinatura da feira semanal.

---

## Arquivo do Diagrama

- **Diagrama Draw.io:** https://github.com/thiago678/feira-em-casa-assinaturas está nos commits

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/f9acc0d1-19be-4f04-b0b9-7c260c54baf5" />

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/04cb63c6-8c3b-4838-afbf-26674553c1b3" />

