# Storyboard e Fluxo Principal

## Serviço de Assinatura de Marmitas — Minha Refeição

Esta página apresenta o **Storyboard do Fluxo Principal** do cenário de uso **“Assinar Plano de Refeições”**.

O fluxo apresentado corresponde ao **caminho feliz**, considerando que todas as etapas são concluídas com sucesso: o código de confirmação é válido, a quantidade de refeições selecionada permanece dentro do limite do plano e o pagamento é autorizado.

Os fluxos alternativos de código inválido, seleção incompatível e pagamento recusado são apresentados nos [Diagramas de Sequência](https://github.com/eduhsc7/projeto-de-software/wiki/Diagramas-de-Sequencia).

---

## PowerPoint da Entrega

O protótipo completo da sequência de telas está disponível no arquivo PowerPoint abaixo:

[📎 Baixar PowerPoint da Entrega 1](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/prototipo-e-classes-candidatas.pptx)

---

## Sequência Geral de Navegação

A sequência resumida do caminho feliz é:

<img width="1352" height="458" alt="image" src="https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/navegacao-geral.png" />

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/navegacao-geral.png)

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

<img width="312" height="577" alt="image" src="https://github.com/user-attachments/assets/62c68e8c-3150-499d-b516-41580cd889e6" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/62c68e8c-3150-499d-b516-41580cd889e6)

---

# 2. Validar SMS

O assinante informa o código de confirmação recebido por SMS.

O sistema verifica o código informado.

**Ação do usuário:** digitar o código recebido e selecionar **“Confirmar código”**.

<img width="304" height="573" alt="image" src="https://github.com/user-attachments/assets/9a4c09e4-c7d7-4798-bac4-cd17a4a2870a" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/9a4c09e4-c7d7-4798-bac4-cd17a4a2870a)

---

# 3. Código validado

Após a validação correta do código, o sistema confirma que o celular foi validado.

A escolha do plano de assinatura é então liberada.

**Ação do usuário:** selecionar **“Continuar”**.

<img width="309" height="576" alt="image" src="https://github.com/user-attachments/assets/a98363de-06a2-4b55-a76c-eeff0136e620" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/a98363de-06a2-4b55-a76c-eeff0136e620)

---

# 4. Planos disponíveis

O sistema apresenta os planos de assinatura disponíveis.

No protótipo são apresentados:

- Plano Semanal;
- Plano Mensal;
- Plano Personalizado.

Cada plano apresenta informações relacionadas à quantidade de refeições, periodicidade e valor.

**Ação do usuário:** escolher o plano desejado e selecionar **“Selecionar plano”**.

<img width="315" height="575" alt="image" src="https://github.com/user-attachments/assets/3e576219-2012-4765-a58d-01025b9e3264" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/3e576219-2012-4765-a58d-01025b9e3264)

---

# 5. Confirmar plano

O sistema apresenta as informações do plano escolhido para confirmação.

No protótipo, o plano selecionado apresenta:

- Quantidade de refeições;
- Periodicidade;
- Valor.

**Ação do usuário:** verificar as informações e selecionar **“Confirmar”**.

A confirmação do plano cria a assinatura em **Em Preenchimento** e seu pedido inicial em **Em Montagem**. O pedido recebe os itens nas etapas de seleção.

<img width="315" height="575" alt="image" src="https://github.com/user-attachments/assets/43888e95-2267-46e7-a59b-2f95dbd9c8b1" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/43888e95-2267-46e7-a59b-2f95dbd9c8b1)

---

# 6. Preferências

O sistema solicita que o assinante informe suas preferências alimentares.

No protótipo são apresentadas as opções:

- Tradicional;
- Vegetariana;
- Sem lactose.

As opções apresentadas posteriormente devem considerar o plano contratado e as preferências selecionadas.

**Ação do usuário:** selecionar suas preferências e escolher **“Salvar preferências”**.

<img width="313" height="576" alt="image" src="https://github.com/user-attachments/assets/c569e73d-d9c4-4917-b44a-f8879a5acddb" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/c569e73d-d9c4-4917-b44a-f8879a5acddb)

---

# 7. Pratos principais

O sistema apresenta os pratos principais disponíveis e compatíveis com o plano e as preferências alimentares do assinante.

O assinante seleciona os pratos principais que deseja receber. A indicação de opções selecionadas descreve a escolha dos pratos; a quantidade de refeições depende da composição prevista pelo plano.

**Ação do usuário:** selecionar os pratos desejados e escolher **“Adicionar pratos”**.

<img width="308" height="576" alt="image" src="https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/tela-07-pratos.png" />

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/tela-07-pratos.png)

---

# 8. Acompanhamentos

Após a seleção dos pratos principais, o sistema apresenta os acompanhamentos disponíveis.

O assinante seleciona os acompanhamentos desejados.

**Ação do usuário:** selecionar os acompanhamentos e escolher **“Adicionar acomp.”**.

<img width="304" height="573" alt="image" src="https://github.com/user-attachments/assets/e818101d-b5f7-49da-8cd6-e9625756cb61" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/e818101d-b5f7-49da-8cd6-e9625756cb61)

---

# 9. Sobremesas

O sistema apresenta as sobremesas disponíveis.

O assinante seleciona as sobremesas desejadas respeitando o limite definido pelo plano contratado.

Neste caminho feliz, a quantidade selecionada permanece compatível com o limite do plano.

**Ação do usuário:** selecionar as sobremesas e escolher **“Adicionar sobremesas”**.

<img width="307" height="578" alt="image" src="https://github.com/user-attachments/assets/6f96f13b-b109-4a73-903b-d6445a545ed6" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/6f96f13b-b109-4a73-903b-d6445a545ed6)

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

<img width="305" height="570" alt="image" src="https://github.com/user-attachments/assets/cf39be74-ad28-4270-8cf7-999cc5251c6d" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/cf39be74-ad28-4270-8cf7-999cc5251c6d)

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

<img width="307" height="571" alt="image" src="https://github.com/user-attachments/assets/5857159d-9551-4abf-ab19-aa4d307affa3" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/5857159d-9551-4abf-ab19-aa4d307affa3)

---

# 12. Aguardando pagamento

Após a confirmação do endereço, o sistema armazena as informações de entrega.

A assinatura passa para o status:

**Aguardando Pagamento**

O sistema informa que a próxima etapa será o preenchimento dos dados de pagamento.

**Ação do usuário:** selecionar **“Ir para pagamento”**.

<img width="320" height="575" alt="image" src="https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/tela-12-aguardando-pagamento.png" />

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/tela-12-aguardando-pagamento.png)

---

# 13. Pagamento

O sistema apresenta o valor total da assinatura e solicita os dados do cartão de crédito.

No protótipo são solicitados:

- Número do cartão;
- Validade;
- CVV.

Neste momento, o status da assinatura permanece como **Aguardando Pagamento**.

**Ação do usuário:** preencher os dados do cartão e selecionar **“Finalizar pagamento”**.

<img width="320" height="575" alt="image" src="https://github.com/user-attachments/assets/6c81f737-68c0-4caf-8192-994dc8e9a460" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/6c81f737-68c0-4caf-8192-994dc8e9a460)

---

# 14. Autorização

O sistema solicita a autorização do pagamento à operadora do cartão de crédito.

No caminho feliz, a operadora confirma o pagamento.

Cada solicitação de autorização possui um registro de pagamento ligado à assinatura e à operadora. No caminho feliz, esse registro fica **Autorizado**, com a data e a hora da confirmação.

**Resultado da etapa:** pagamento confirmado e registrado.

**Ação:** o sistema atualiza os status da assinatura e do pedido.

<img width="323" height="578" alt="image" src="https://github.com/user-attachments/assets/ffa574e8-9e6d-4728-b46e-44d1044e59a6" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/ffa574e8-9e6d-4728-b46e-44d1044e59a6)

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

<img width="320" height="576" alt="image" src="https://github.com/user-attachments/assets/a637c6bd-5dbb-42a0-8feb-6a08a7a38e8e" />

[Abrir PNG em tamanho original](https://github.com/user-attachments/assets/a637c6bd-5dbb-42a0-8feb-6a08a7a38e8e)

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