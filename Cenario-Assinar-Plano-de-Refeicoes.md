# Cenário de uso: Assinar Plano de Refeições

## Minha Refeição — Diagramas de Sequência e de Classes de Projeto (Entrega 3)

Esta seção reúne, para o cenário **Assinar Plano de Refeições**, o cenário de uso, o protótipo, os diagramas de sequência e o diagrama de classes de projeto. Os dois diagramas estão na mesma versão. Cada mensagem enviada a um objeto nas sequências é uma operação da classe receptora no diagrama de classes, com o mesmo nome, parâmetros e retorno.

- [1. Cenário de uso](#1-cenário-de-uso)
- [2. Protótipo](#2-protótipo)
- [3. Diagramas de sequência](#3-diagramas-de-sequência)
- [4. Diagrama de classes de projeto](#4-diagrama-de-classes-de-projeto)
- [5. Rastreabilidade das operações](#5-rastreabilidade-das-operações)

---

## 1. Cenário de uso

**Ator:** Usuário (futuro assinante). **Sistema externo:** operadora de cartão de crédito.
**Objetivo:** contratar um plano de assinatura de marmitas e receber o protocolo da assinatura.

### Fluxo principal

1. O usuário informa o número do celular.
2. O sistema identifica o assinante pelo celular (ou o cadastra) e envia um código por SMS.
3. O usuário informa o código; o sistema valida o código e libera a escolha do plano.
4. O sistema apresenta os planos disponíveis (quantidade de refeições, periodicidade e valor).
5. O usuário escolhe e confirma o plano; o sistema cria a assinatura (`EM_PREENCHIMENTO`) e seu pedido inicial (`EM_MONTAGEM`).
6. O usuário informa suas preferências alimentares.
7. O sistema apresenta os itens do cardápio vigente permitidos pelo plano e compatíveis com as preferências, separados em pratos principais, acompanhamentos e sobremesas.
8. O usuário seleciona itens e quantidades; o sistema verifica se a quantidade de refeições está dentro do limite do plano.
9. O sistema apresenta o resumo do pedido e o usuário o confirma.
10. O usuário informa o endereço de entrega; o sistema registra o endereço, calcula a previsão da primeira entrega e coloca a assinatura em **Aguardando Pagamento**.
11. O usuário informa os dados do cartão; o sistema registra o pagamento e solicita autorização à operadora.
12. Com o pagamento autorizado, o sistema registra o pagamento, aprova o pedido, gera o protocolo, ativa a assinatura e apresenta a confirmação.

### Fluxos alternativos

- **FA1 — Código inválido (passo 3).** O sistema informa o erro e permite nova tentativa. Na terceira tentativa inválida o código é bloqueado e o usuário precisa solicitar um novo código, que começa com zero tentativas. Um reenvio substitui o código ainda pendente.
- **FA2 — Seleção incompatível (passo 8).** Se a seleção estiver vazia, tiver quantidade não positiva ou exceder a quantidade de refeições do plano, o sistema informa o limite e pede ajuste.
- **FA3 — Pagamento não autorizado (passo 11).** A tentativa é registrada como recusada; a assinatura continua aguardando pagamento. O usuário pode tentar novamente, usar outro cartão ou encerrar.

### Regra de quantidade de refeições

Uma refeição corresponde a uma unidade de **prato principal**; acompanhamentos e sobremesas complementam as refeições. O total de refeições do pedido é a soma das quantidades dos itens da categoria `PRATO_PRINCIPAL` e deve ficar entre 1 e `PlanoAssinatura.quantidadeRefeicoes`.

---

## 2. Protótipo

O storyboard completo, com as 15 telas, está em [Protótipo — Diagrama de Telas](https://github.com/eduhsc7/projeto-de-software/wiki/Prot%C3%B3tipo-%E2%80%90-Diagrama-de-Telas).

![Sequência geral de navegação do protótipo](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/navegacao-geral.png)

| Telas do protótipo | Objeto de interface (boundary) | Diagrama de sequência |
| --- | --- | --- |
| 1 a 3 — celular, SMS, código validado | `:TelaIdentificacao` | Sequência 1 |
| 4 a 12 — planos, preferências, pratos, acompanhamentos, sobremesas, resumo, endereço, aguardando pagamento | `:TelaContratacao` | Sequência 2 |
| 13 a 15 — pagamento, autorização, confirmação | `:TelaPagamento` | Sequência 3 |

---

## 3. Diagramas de sequência

As linhas de vida usam os estereótipos UML de **interface** (boundary), **controle** (control), **coleção** (collections) e **domínio** (entity). A tela recebe as ações do ator e repassa ao `AssinaturaController`, que coordena o fluxo e delega as regras às entidades. Setas tracejadas são retornos; `alt`, `opt` e `loop` cobrem os fluxos alternativos FA1, FA2 e FA3.

### 3.1 Identificação e validação do celular (passos 1 a 3, FA1)

![Diagrama de sequência 1: identificação e validação do celular](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

### 3.2 Plano, preferências, seleção e endereço (passos 4 a 10, FA2)

![Diagrama de sequência 2: plano, preferências, seleção e endereço](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

### 3.3 Pagamento e confirmação (passos 11 e 12, FA3)

![Diagrama de sequência 3: pagamento e confirmação](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

---

## 4. Diagrama de classes de projeto

![Diagrama de classes de projeto](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

As classes `«entity»` vêm do [Diagrama de Classes de Domínio](https://github.com/eduhsc7/projeto-de-software/wiki/Diagrama-de-Classes-de-Dom%C3%ADnio), agora com operações, visibilidade e navegabilidade. As telas do protótipo aparecem apenas como objetos de interface nas sequências; não são classes de projeto.

### Novas classes de projeto identificadas nas interações

| Classe | Tipo | Responsabilidade no cenário |
| --- | --- | --- |
| `AssinaturaController` | controle | Recebe as solicitações das telas, coordena os passos do cenário e delega regras às entidades, coleções e serviços. Não guarda regras de negócio. |
| `RepositorioAssinantes` | coleção | Localizar o assinante pelo celular e guardar novos assinantes (passo 2). |
| `RepositorioAssinaturas` | coleção | Guardar a assinatura e seu estado a cada etapa (passos 5, 10, 12 e FA3). |
| `Catalogo` | coleção | Fornecer planos, preferências e o cardápio vigente (passos 4, 6 e 7). |
| `ServicoSMS` | serviço | Enviar o código ao celular (passo 2). |
| `GeradorProtocolo` | serviço | Gerar o número de protocolo da assinatura (passo 12). |
| `OperadoraCartao` | sistema externo | Analisar e autorizar ou recusar o pagamento (passo 11, FA3). |
| `DadosCartao` e `DadosEndereco` | tipos de dados | Transportar os dados informados nas telas 11 e 13. Os dados do cartão não são armazenados. |

### Distribuição das responsabilidades

- **Interface:** recebe as ações do ator e exibe os retornos; não decide regras.
- **Controle:** `AssinaturaController` coordena e delega; nenhuma regra de validação fica nele.
- **Domínio:** cada entidade decide sobre seus dados: `CodigoConfirmacao.validar` conta tentativas e bloqueia; `PlanoAssinatura.permiteQuantidade` aplica o limite do plano; `Pedido.atualizarItens` sincroniza os itens; `Assinatura.iniciarPagamento` impede pagamento duplicado; `Assinatura.ativar` aprova o pedido e ativa a assinatura.

### Relacionamentos

- **Associações navegáveis** do controlador para coleções e serviços: são colaboradores que ele usa em várias mensagens.
- **Composição:** `Assinante`–`CodigoConfirmacao`, `Assinatura`–`Pedido`, `Assinatura`–`Pagamento`, `Pedido`–`ItemPedido` e `Cardapio`–`ItemCardapio`; a parte é criada pelo todo nas sequências e não existe sem ele.
- **Agregação:** coleções agregam os objetos que guardam, sem controlar seu ciclo de vida.
- **Dependência:** `«create»` quando o controlador apenas instancia (`Assinatura`, `EnderecoEntrega`) e `«use»` para os tipos de dados passados como parâmetro.

---

## 5. Rastreabilidade das operações

| Mensagem nas sequências | Classe receptora | Sequência |
| --- | --- | --- |
| `identificarAssinante(celular: Texto): Assinante` | `AssinaturaController` | 1 |
| `buscarPorCelular(celular: Texto): Assinante` · `salvar(assinante: Assinante): void` | `RepositorioAssinantes` | 1 |
| `Assinante(celular: Texto)` · `emitirCodigo(): CodigoConfirmacao` · `codigoPendente(): CodigoConfirmacao` | `Assinante` | 1 |
| `solicitarCodigo(assinante: Assinante): void` · `validarCodigo(assinante: Assinante, valorInformado: Texto): SituacaoCodigo` | `AssinaturaController` | 1 |
| `CodigoConfirmacao()` · `validar(valorInformado: Texto): SituacaoCodigo` · `substituir(): void` · `registrarTentativaInvalida(): void` | `CodigoConfirmacao` | 1 |
| `enviar(celular: Texto, mensagem: Texto): void` | `ServicoSMS` | 1 |
| `listarPlanos()` · `confirmarPlano(assinante, plano): Assinatura` · `listarPreferencias()` · `registrarPreferencias(assinante, preferencias): void` · `listarOpcoes(assinatura): Lista<ItemCardapio>` · `definirSelecao(assinatura, selecao): Booleano` · `obterItens(assinatura): Lista<ItemPedido>` · `registrarEndereco(assinatura, dados): Data` | `AssinaturaController` | 2 |
| `listarPlanos()` · `listarPreferencias()` · `buscarCardapioVigente(data: Data): Cardapio` | `Catalogo` | 2 |
| `Assinatura(assinante, plano)` · `definirEndereco(endereco): void` · `calcularPrevisaoPrimeiraEntrega(): Data` · `aguardarPagamento(): void` | `Assinatura` | 2 |
| `Pedido(assinatura)` · `atualizarItens(selecao): Booleano` · `calcularTotalRefeicoes(): Inteiro` · `getItens(): Lista<ItemPedido>` | `Pedido` | 2 |
| `definirPreferencias(preferencias): void` | `Assinante` | 2 |
| `itensElegiveis(plano, preferencias): Lista<ItemCardapio>` | `Cardapio` | 2 |
| `permiteOpcao(opcao): Booleano` · `permiteQuantidade(totalRefeicoes: Inteiro): Booleano` | `PlanoAssinatura` | 2 |
| `atende(preferencias): Booleano` | `OpcaoCardapio` | 2 |
| `EnderecoEntrega(dados: DadosEndereco)` | `EnderecoEntrega` | 2 |
| `salvar(assinatura: Assinatura): void` | `RepositorioAssinaturas` | 2 e 3 |
| `pagar(assinatura: Assinatura, cartao: DadosCartao): SituacaoPagamento` | `AssinaturaController` | 3 |
| `iniciarPagamento(operadora: OperadoraCartao): Pagamento` · `ativar(protocolo: Texto): void` | `Assinatura` | 3 |
| `Pagamento(valor, operadora)` · `confirmarAutorizacao(): void` · `registrarRecusa(): void` | `Pagamento` | 3 |
| `autorizar(valor: Dinheiro, cartao: DadosCartao): SituacaoPagamento` | `OperadoraCartao` | 3 |
| `gerar(): Texto` | `GeradorProtocolo` | 3 |
| `aprovar(): void` | `Pedido` | 3 |

### Conferência do cenário

| Item do checklist | Onde está |
| --- | --- |
| Validação de celular e código SMS, código inválido e limite de tentativas | Sequência 1 (FA1) |
| Seleção do plano, preferências alimentares e itens do cardápio | Sequência 2, grupos Plano, Preferências e Seleção |
| Verificação da quantidade de refeições permitida pelo plano | Sequência 2: `calcularTotalRefeicoes` e `permiteQuantidade` (FA2) |
| Registro do endereço e transição para Aguardando Pagamento | Sequência 2, grupo Endereço: `aguardarPagamento` |
| Autorização com a operadora e pagamento não autorizado | Sequência 3: `autorizar` e FA3 |
| Após aprovação: pagamento registrado, assinatura Ativa, pedido Aprovado, protocolo e confirmação | Sequência 3: `confirmarAutorizacao`, `gerar`, `ativar`, `aprovar` |

Os arquivos-fonte PlantUML ficam em `assets/diagramas-sequencia` e `assets/diagramas-projeto` no repositório da wiki.

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
