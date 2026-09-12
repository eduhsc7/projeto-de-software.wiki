# Storyboard e Fluxo Principal

## Serviço de Assinatura de Marmitas — Minha Refeição

Esta página apresenta o **Storyboard do Fluxo Principal** do cenário de uso **“Assinar Plano de Refeições”**.

O fluxo apresentado corresponde ao **caminho feliz**, considerando que todas as etapas são concluídas com sucesso: o código de confirmação é válido, a quantidade de refeições selecionada permanece dentro do limite do plano e o pagamento é autorizado.

---

## PowerPoint da Entrega

O protótipo completo da sequência de telas está disponível no arquivo PowerPoint abaixo:

[📎 Visualizar/Baixar PowerPoint da Entrega 1](COLE_AQUI_O_LINK_DO_POWERPOINT)

---

## Sequência Geral de Navegação

A sequência resumida do caminho feliz é:

**01. Celular**  
↓  
**02. Código SMS**  
↓  
**03. Planos**  
↓  
**04. Preferências**  
↓  
**05. Pratos**  
↓  
**06. Acompanhamentos**  
↓  
**07. Sobremesas**  
↓  
**08. Resumo**  
↓  
**09. Endereço**  
↓  
**10. Pagamento**  
↓  
**11. Confirmação**

A seguir, é apresentada a sequência detalhada das **15 telas do protótipo**, exatamente na ordem utilizada no PowerPoint.

---

# 1. Informar celular

O assinante informa seu número de celular para iniciar o processo de assinatura.

O sistema utiliza o número informado para enviar um código de confirmação por SMS.

**Ação do usuário:** informar o número de celular e selecionar **“Enviar código”**.

<!-- Inserir aqui a imagem da tela "Informar celular" -->

---

# 2. Validar SMS

O assinante informa o código de confirmação recebido por SMS.

O sistema verifica o código informado.

**Ação do usuário:** digitar o código recebido e selecionar **“Confirmar código”**.

<!-- Inserir aqui a imagem da tela "Validar SMS" -->

---

# 3. Código validado

Após a validação correta do código, o sistema confirma que o celular foi validado.

A escolha do plano de assinatura é então liberada.

**Ação do usuário:** selecionar **“Continuar”**.

<!-- Inserir aqui a imagem da tela "Código validado" -->

---

# 4. Planos disponíveis

O sistema apresenta os planos de assinatura disponíveis.

No protótipo são apresentados:

- Plano Semanal;
- Plano Mensal;
- Plano Personalizado.

Cada plano apresenta informações relacionadas à quantidade de refeições, periodicidade e valor.

**Ação do usuário:** escolher o plano desejado e selecionar **“Selecionar plano”**.

<!-- Inserir aqui a imagem da tela "Planos disponíveis" -->

---

# 5. Confirmar plano

O sistema apresenta as informações do plano escolhido para confirmação.

No protótipo, o plano selecionado apresenta:

- Quantidade de refeições;
- Periodicidade;
- Valor.

**Ação do usuário:** verificar as informações e selecionar **“Confirmar”**.

<!-- Inserir aqui a imagem da tela "Confirmar plano" -->

---

# 6. Preferências

O sistema solicita que o assinante informe suas preferências alimentares.

No protótipo são apresentadas as opções:

- Tradicional;
- Vegetariana;
- Sem lactose.

As opções apresentadas posteriormente devem considerar o plano contratado e as preferências selecionadas.

**Ação do usuário:** selecionar suas preferências e escolher **“Salvar preferências”**.

<!-- Inserir aqui a imagem da tela "Preferências" -->

---

# 7. Pratos principais

O sistema apresenta os pratos principais disponíveis e compatíveis com o plano e as preferências alimentares do assinante.

O assinante seleciona os pratos principais que deseja receber.

**Ação do usuário:** selecionar os pratos desejados e escolher **“Adicionar pratos”**.

<!-- Inserir aqui a imagem da tela "Pratos principais" -->

---

# 8. Acompanhamentos

Após a seleção dos pratos principais, o sistema apresenta os acompanhamentos disponíveis.

O assinante seleciona os acompanhamentos desejados.

**Ação do usuário:** selecionar os acompanhamentos e escolher **“Adicionar acomp.”**.

<!-- Inserir aqui a imagem da tela "Acompanhamentos" -->

---

# 9. Sobremesas

O sistema apresenta as sobremesas disponíveis.

O assinante seleciona as sobremesas desejadas respeitando o limite definido pelo plano contratado.

Neste caminho feliz, a quantidade selecionada permanece compatível com o limite do plano.

**Ação do usuário:** selecionar as sobremesas e escolher **“Adicionar sobremesas”**.

<!-- Inserir aqui a imagem da tela "Sobremesas" -->

---

# 10. Resumo do pedido

Após a seleção das refeições, o sistema apresenta a composição completa do pedido.

O resumo apresenta informações como:

- Plano contratado;
- Quantidade de refeições;
- Pratos selecionados;
- Acompanhamentos;
- Sobremesas;
- Periodicidade;
- Valor da assinatura.

**Ação do usuário:** revisar as informações e selecionar **“Confirmar pedido”**.

<!-- Inserir aqui a imagem da tela "Resumo do pedido" -->

---

# 11. Endereço de entrega

O sistema solicita o endereço no qual as refeições deverão ser entregues.

No protótipo são solicitadas informações como:

- Rua ou avenida;
- Número e complemento;
- Bairro;
- Cidade.

Também é apresentada a previsão da primeira entrega.

**Ação do usuário:** informar o endereço e selecionar **“Confirmar endereço”**.

<!-- Inserir aqui a imagem da tela "Endereço de entrega" -->

---

# 12. Aguardando pagamento

Após a confirmação do endereço, o sistema armazena as informações de entrega.

A assinatura passa para o status:

**Aguardando Pagamento**

O sistema informa que a próxima etapa será o preenchimento dos dados de pagamento.

**Ação do usuário:** selecionar **“Ir para pagamento”**.

<!-- Inserir aqui a imagem da tela "Aguardando pagamento" -->

---

# 13. Pagamento

O sistema apresenta o valor total da assinatura e solicita os dados do cartão de crédito.

No protótipo são solicitados:

- Número do cartão;
- Validade;
- CVV.

Neste momento, o status da assinatura permanece como **Aguardando Pagamento**.

**Ação do usuário:** preencher os dados do cartão e selecionar **“Finalizar pagamento”**.

<!-- Inserir aqui a imagem da tela "Pagamento" -->

---

# 14. Autorização

O sistema solicita a autorização do pagamento à operadora do cartão de crédito.

No caminho feliz, a operadora confirma o pagamento.

O sistema registra o pagamento realizado.

**Resultado da etapa:** pagamento confirmado e registrado.

**Ação:** o sistema atualiza os status da assinatura e do pedido.

<!-- Inserir aqui a imagem da tela "Autorização" -->

---

# 15. Confirmação

Após a autorização do pagamento, o processo de assinatura é concluído.

A assinatura passa para o status:

**Ativa**

E o pedido passa para o status:

**Aprovado**

O sistema também gera um número de protocolo.

A confirmação apresenta informações relacionadas a:

- Plano contratado;
- Refeições selecionadas;
- Endereço de entrega;
- Periodicidade;
- Previsão da primeira entrega;
- Número do protocolo.

**Resultado final:** assinatura ativa, pedido aprovado e protocolo gerado.

**Ação do usuário:** selecionar **“Encerrar”**.

<!-- Inserir aqui a imagem da tela "Confirmação" -->

---

## Fluxo Detalhado do Protótipo

**Informar celular**  
↓  
**Validar SMS**  
↓  
**Código validado**  
↓  
**Planos disponíveis**  
↓  
**Confirmar plano**  
↓  
**Preferências**  
↓  
**Pratos principais**  
↓  
**Acompanhamentos**  
↓  
**Sobremesas**  
↓  
**Resumo do pedido**  
↓  
**Endereço de entrega**  
↓  
**Aguardando pagamento**  
↓  
**Pagamento**  
↓  
**Autorização**  
↓  
**Confirmação**

---

## Observação

Este storyboard representa somente o **Fluxo Principal (Caminho Feliz)** do cenário de uso **“Assinar Plano de Refeições”**.

Não estão representados nesta sequência os fluxos alternativos relacionados a:

- Código de confirmação inválido;
- Quantidade de refeições incompatível com o plano;
- Pagamento não autorizado.