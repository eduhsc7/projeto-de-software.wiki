# Cenário de uso: Assinar Plano de Refeições

## Minha Refeição — Diagramas de Sequência e de Classes de Projeto (Entrega 3)

Esta seção reúne, para o cenário **Assinar Plano de Refeições**, o cenário de uso, o protótipo, os diagramas de sequência e o diagrama de classes de projeto. O **fluxo principal completo está em um único diagrama**, da identificação à confirmação; **FA1 a FA3 estão juntos em outro diagrama**. O fluxo não é dividido em diagramas por etapa. As mensagens e as classes receptoras mantêm os mesmos nomes, parâmetros e retornos nas duas visões de projeto.

Também estão disponíveis [a versão original em três partes e a versão completa com principal e FA1 a FA3 na mesma imagem](https://github.com/eduhsc7/projeto-de-software/wiki/Versoes-do-Diagrama-de-Sequencia), cada uma acompanhada das classes de projeto correspondentes.

- [1. Cenário de uso](#1-cenário-de-uso)
- [2. Protótipo](#2-protótipo)
- [3. Diagramas de sequência](#3-diagrama-de-sequência)
- [4. Diagrama de classes de projeto](#4-diagrama-de-classes-de-projeto)
- [5. Rastreabilidade das operações](#5-rastreabilidade-das-operações)

---

## 1. Cenário de uso

**Ator:** Usuário (futuro assinante). **Sistema externo:** operadora de cartão de crédito.
**Objetivo:** contratar um plano de assinatura de marmitas e receber o protocolo da assinatura.

### Fluxo principal

1. O usuário inicia a contratação de um plano e informa o número do celular para se identificar.
2. O sistema identifica o assinante pelo celular (ou o cadastra) e envia um código por SMS.
3. O usuário informa o código; o sistema valida o código e libera a escolha do plano.
4. O sistema apresenta os planos disponíveis (quantidade de refeições, periodicidade e valor).
5. O usuário escolhe e confirma o plano; o sistema cria a assinatura (`EM_PREENCHIMENTO`) e seu pedido inicial (`EM_MONTAGEM`).
6. O usuário informa suas preferências alimentares.
7. O sistema apresenta os itens do cardápio vigente permitidos pelo plano e compatíveis com as preferências, separados em pratos principais, acompanhamentos e sobremesas.
8. O usuário seleciona itens e quantidades; o sistema verifica a vigência e a compatibilidade das ofertas, as quantidades positivas e o limite de refeições do plano.
9. O sistema apresenta o resumo do pedido e o usuário o confirma.
10. O usuário informa o endereço de entrega; o sistema registra a primeira entrega com endereço e previsão e coloca a assinatura em **Aguardando Pagamento**.
11. O usuário informa os dados do cartão; o sistema registra o pagamento e solicita autorização à operadora.
12. Com o pagamento autorizado, o sistema registra o pagamento, aprova o pedido, gera o protocolo, ativa a assinatura e apresenta a confirmação.

### Fluxos alternativos

- **FA1 — Código inválido (passo 3).** O sistema informa o erro e permite nova tentativa. Na terceira tentativa inválida o código é bloqueado e o usuário precisa solicitar um novo código, que começa com zero tentativas. Um reenvio substitui o código ainda pendente.
- **FA2 — Seleção incompatível (passo 8).** Se a seleção estiver vazia, tiver quantidade não positiva, contiver oferta fora da vigência, não permitida pelo plano ou incompatível com as preferências, ou exceder o limite de refeições do plano, o sistema informa o problema e pede ajuste. A seleção inválida preserva os itens anteriores; o usuário também pode voltar do resumo para ajustar uma seleção válida.
- **FA3 — Pagamento não autorizado (passo 11).** A tentativa é registrada como recusada; a assinatura continua aguardando pagamento. O usuário pode tentar novamente, usar outro cartão ou encerrar.

### Regra de quantidade de refeições

Uma refeição corresponde a uma unidade de **prato principal**; acompanhamentos e sobremesas complementam as refeições. O total de refeições do pedido é a soma das quantidades dos itens da categoria `PRATO_PRINCIPAL` e deve ficar entre 1 e `PlanoAssinatura.quantidadeRefeicoes`.

---

## 2. Protótipo

O storyboard completo, com as 15 telas, está em [Protótipo — Diagrama de Telas](https://github.com/eduhsc7/projeto-de-software/wiki/Prot%C3%B3tipo-%E2%80%90-Diagrama-de-Telas).

![Sequência geral de navegação do protótipo](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/prototipo/navegacao-geral.png)

| Telas do protótipo | Objeto de interface (boundary) | Cobertura nos diagramas |
| --- | --- | --- |
| 1 a 3 — celular, SMS, código validado | `:TelaIdentificacao` | Fluxo principal completo; FA1 no diagrama de alternativos |
| 4 a 12 — planos, preferências, pratos, acompanhamentos, sobremesas, resumo, endereço, aguardando pagamento | `:TelaContratacao` | Fluxo principal completo; FA2 no diagrama de alternativos |
| 13 a 15 — pagamento, autorização, confirmação | `:TelaPagamento` | Fluxo principal completo; FA3 no diagrama de alternativos |

---

<a id="3-diagrama-de-sequência"></a>

## 3. Diagramas de sequência

O primeiro diagrama mostra toda a contratação bem-sucedida, sem fragmentar o percurso em identificação, seleção e pagamento separados. O segundo reúne os fluxos alternativos FA1, FA2 e FA3, vinculados aos pontos correspondentes do principal.

As linhas de vida distinguem **interface** (boundary), **controle** (control), **coleção** (collections), **domínio** (entity) e integrações externas. Os estímulos do usuário expressam o objetivo de negócio de cada interação. A interface repassa as solicitações ao `AssinaturaController`, que coordena o fluxo e delega as regras e a criação de objetos aos responsáveis. Setas tracejadas representam retornos; guardas e fragmentos UML identificam as condições e repetições necessárias.

### 3.1 Fluxo principal completo

O caminho ilustrado considera um celular ainda não cadastrado, tornando explícita a criação do assinante pela coleção `Assinantes`. Se o cadastro já existir, `localizarOuCadastrar` devolve o mesmo assinante sem criar outro. Planos e cardápio vigente já estão disponíveis nas coleções.

![Diagrama de sequência do fluxo principal completo: Assinar Plano de Refeições, da identificação à confirmação](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/08-sequencia-principal.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/08-sequencia-principal.png)

### 3.2 Fluxos alternativos

![Diagrama de sequência dos fluxos alternativos: FA1 código inválido, FA2 seleção incompatível e FA3 pagamento não autorizado](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/09-sequencia-alternativos.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/09-sequencia-alternativos.png)

| Fluxo alternativo | Ponto do fluxo principal | Tratamento |
| --- | --- | --- |
| FA1 — código inválido | Passo 3, validação da identidade | Nova tentativa, bloqueio na terceira falha e emissão de novo código |
| FA2 — seleção incompatível | Passo 8, validação do pedido | Informação do problema e ajuste da seleção |
| FA3 — pagamento não autorizado | Passo 11, autorização do pagamento | Registro da recusa, nova tentativa, outro cartão ou encerramento |

---

## 4. Diagrama de classes de projeto

![Diagrama de classes de projeto](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

As classes `«entity»` vêm do [Diagrama de Classes de Domínio](https://github.com/eduhsc7/projeto-de-software/wiki/Diagrama-de-Classes-de-Dom%C3%ADnio), agora com operações, visibilidade e navegabilidade. Os objetos de interface representam as interações das telas, e o controlador coordena a realização do caso de uso.

### Novas classes de projeto identificadas nas interações

| Classe | Tipo | Responsabilidade no cenário |
| --- | --- | --- |
| `AssinaturaController` | controle | Receber as solicitações das interfaces e coordenar o caso de uso, delegando regras e criação às coleções e aos objetos responsáveis. |
| `Assinantes` | coleção | Localizar o assinante pelo celular e criar e manter seu cadastro quando necessário (passo 2). |
| `Assinaturas` | coleção | Criar a assinatura e manter seu estado durante a contratação (passos 5, 10, 12 e FA3). |
| `Planos` | coleção | Fornecer os planos de assinatura disponíveis (passo 4). |
| `PreferenciasAlimentares` | coleção | Fornecer as preferências alimentares disponíveis (passo 6). |
| `Cardapios` | coleção | Localizar o cardápio vigente para a seleção das refeições (passo 7). |
| `EnderecosEntrega` | coleção | Criar e manter os endereços informados para entrega (passo 10). |
| `ProcessadorSMS` | processamento | Enviar ao celular o código de confirmação (passo 2). |
| `ProcessadorProtocolo` | processamento | Gerar o número de protocolo da assinatura (passo 12). |
| `Entrega` | entidade | Registrar endereço e previsão da primeira entrega da assinatura (passo 10). Este cenário não gera entregas recorrentes. |
| `OperadoraCartao` | sistema externo | Analisar e autorizar ou recusar o pagamento (passo 11, FA3). |
| `DadosCartao` e `DadosEndereco` | tipos de dados | Transportar os dados informados nas telas 11 e 13. Os dados do cartão não são armazenados. |
| `ConfirmacaoContratacao` | tipo de dados | Transportar plano, itens, periodicidade, endereço, previsão e protocolo para a interface depois da autorização e ativação. |

### Distribuição das responsabilidades

- **Interface:** recebe as ações do ator e exibe os retornos; não decide regras.
- **Controle:** `AssinaturaController` coordena e delega às coleções, entidades e processadores, inclusive quando uma interação exige criar um objeto.
- **Coleções e criação:** cada coleção administra os objetos sob sua responsabilidade. As entidades criam suas partes quando necessário; o controlador solicita essas operações sem instanciar os objetos.
- **Domínio:** o código de confirmação controla tentativas e bloqueio; o plano aplica seu limite de refeições; o pedido administra seus itens; a assinatura controla os estados da contratação e as tentativas de pagamento. A primeira entrega reúne endereço e previsão.
- **Confirmação do pedido:** `Pedido.selecaoConfirmada` começa em `false`. Uma alteração válida sincroniza os itens e redefine esse estado para `false`; a confirmação explícita do resumo o torna `true`. A autorização do pagamento aprova o pedido, que permanece `EM_MONTAGEM` durante o preenchimento.
- **Produtos do cardápio:** `OpcaoCardapio` representa o produto oferecido, com nome e categoria; `ItemCardapio` registra sua oferta no cardápio, e `ItemPedido` registra sua seleção e quantidade no pedido.
- **Vigência:** `ItemCardapio.estaVigente` consulta `Cardapio.estaVigente`, pois as datas da oferta vêm do cardápio ao qual a entrada pertence.
- **Confirmação da contratação:** após a autorização, a interface solicita os dados da confirmação ao controlador, que os obtém da assinatura como `ConfirmacaoContratacao` e os devolve à tela.

### Relacionamentos

- **Colaboradores do controlador:** as associações navegáveis indicam as coleções, os processadores e a integração usados na coordenação do cenário.
- **Objetos e suas partes:** códigos de confirmação pertencem ao assinante; pedido inicial e tentativas de pagamento pertencem à assinatura; itens pertencem ao pedido ou ao cardápio correspondente. A criação de cada parte fica com seu responsável.
- **Primeira entrega:** a assinatura possui `primeiraEntrega` com multiplicidade `0..1`. `Entrega` mantém endereço e previsão; `/endereco` e `/previsaoPrimeiraEntrega` são informações derivadas desse vínculo. A ausência da entrega durante o preenchimento não elimina sua obrigatoriedade antes do pagamento e da ativação.
- **Tipos de dados:** as dependências de `DadosEndereco`, `DadosCartao` e `ConfirmacaoContratacao` indicam os dados transportados entre participantes. A assinatura produz a confirmação após a contratação. O relacionamento com o endereço não presume sua destruição quando uma assinatura é removida.

---

## 5. Rastreabilidade das operações

As assinaturas abaixo correspondem às operações das classes receptoras. **Principal** identifica o fluxo principal completo; **FA1**, **FA2** e **FA3** identificam os grupos do diagrama de alternativos. Construtores aparecem na classe criada; a mensagem parte da coleção ou entidade responsável pela criação.

### Controle e coleções

| Classe receptora | Assinatura da operação | Onde conferir |
| --- | --- | --- |
| `AssinaturaController` | `iniciarContratacao(celular: Texto): Assinante` | Principal |
| `AssinaturaController` | `confirmarCelular(assinante: Assinante, valorInformado: Texto): SituacaoCodigo` | Principal, FA1 |
| `AssinaturaController` | `reenviarCodigo(assinante: Assinante): void` | FA1 |
| `AssinaturaController` | `consultarPlanos(): Lista<PlanoAssinatura>` | Principal |
| `AssinaturaController` | `contratarPlano(assinante: Assinante, plano: PlanoAssinatura): Assinatura` | Principal |
| `AssinaturaController` | `consultarPreferencias(): Lista<PreferenciaAlimentar>` | Principal |
| `AssinaturaController` | `definirPreferencias(assinante: Assinante, preferencias: Lista<PreferenciaAlimentar>): void` | Principal |
| `AssinaturaController` | `consultarRefeicoes(assinatura: Assinatura): Lista<ItemCardapio>` | Principal |
| `AssinaturaController` | `montarPedido(assinatura: Assinatura, selecao: Mapa<ItemCardapio, Inteiro>): Booleano` | Principal, FA2 |
| `AssinaturaController` | `consultarResumoPedido(assinatura: Assinatura): Lista<ItemPedido>` | Principal, FA2 |
| `AssinaturaController` | `confirmarPedido(assinatura: Assinatura): Booleano` | Principal, FA2 |
| `AssinaturaController` | `definirLocalEntrega(assinatura: Assinatura, dados: DadosEndereco): Data` | Principal |
| `AssinaturaController` | `pagarAssinatura(assinatura: Assinatura, cartao: DadosCartao): SituacaoPagamento` | Principal, FA3 |
| `AssinaturaController` | `consultarConfirmacao(assinatura: Assinatura): ConfirmacaoContratacao` | Principal, FA3 |
| `AssinaturaController` | `obterValorPagamento(assinatura: Assinatura): Dinheiro` | Principal |
| `Assinantes` | `localizarOuCadastrar(celular: Texto): Assinante` | Principal |
| `Assinantes` | `buscarPorCelular(celular: Texto): Assinante [0..1]` | Principal |
| `Assinaturas` | `criar(assinante: Assinante, plano: PlanoAssinatura): Assinatura` | Principal |
| `Assinaturas` | `guardar(assinatura: Assinatura): void` | Principal, FA3 |
| `Planos` | `listar(): Lista<PlanoAssinatura>` | Principal |
| `PreferenciasAlimentares` | `listar(): Lista<PreferenciaAlimentar>` | Principal |
| `Cardapios` | `buscarVigente(data: Data): Cardapio` | Principal |
| `EnderecosEntrega` | `cadastrar(dados: DadosEndereco): EnderecoEntrega` | Principal |

### Processamento e integração

| Classe receptora | Assinatura da operação | Onde conferir |
| --- | --- | --- |
| `ProcessadorSMS` | `enviar(celular: Texto, mensagem: Texto): void` | Principal, FA1 |
| `ProcessadorProtocolo` | `gerar(): Texto` | Principal, FA3 |
| `OperadoraCartao` | `autorizar(valor: Dinheiro, cartao: DadosCartao): SituacaoPagamento` | Principal, FA3 |

### Entidades do domínio

| Classe receptora | Assinatura da operação | Onde conferir |
| --- | --- | --- |
| `Assinante` | `Assinante(celular: Texto)` | Principal |
| `Assinante` | `emitirCodigo(): CodigoConfirmacao` | Principal, FA1 |
| `Assinante` | `codigoPendente(): CodigoConfirmacao [0..1]` | Principal, FA1 |
| `Assinante` | `validarCodigo(valorInformado: Texto): SituacaoCodigo` | Principal, FA1 |
| `Assinante` | `celularValidado(): Booleano` | Principal |
| `Assinante` | `definirPreferencias(preferencias: Lista<PreferenciaAlimentar>): void` | Principal |
| `Assinante` | `getPreferencias(): Lista<PreferenciaAlimentar>` | Principal, FA2 |
| `CodigoConfirmacao` | `CodigoConfirmacao()` | Principal, FA1 |
| `CodigoConfirmacao` | `validar(valorInformado: Texto): SituacaoCodigo` | Principal, FA1 |
| `CodigoConfirmacao` | `substituir(): void` | FA1 |
| `CodigoConfirmacao` | `registrarTentativaInvalida(): void` | FA1 |
| `PlanoAssinatura` | `permiteOpcao(opcao: OpcaoCardapio): Booleano` | Principal, FA2 |
| `PlanoAssinatura` | `permiteQuantidade(totalRefeicoes: Inteiro): Booleano` | Principal, FA2 |
| `Assinatura` | `Assinatura(assinante: Assinante, plano: PlanoAssinatura)` | Principal |
| `Assinatura` | `getPlano(): PlanoAssinatura` | Principal, FA2 |
| `Assinatura` | `getAssinante(): Assinante` | Principal, FA2 |
| `Assinatura` | `getPedido(): Pedido` | Principal, FA2 |
| `Assinatura` | `definirPrimeiraEntrega(endereco: EnderecoEntrega): Data` | Principal |
| `Assinatura` | `aguardarPagamento(): void` | Principal |
| `Assinatura` | `iniciarPagamento(operadora: OperadoraCartao): Pagamento` | Principal, FA3 |
| `Assinatura` | `getValorContratado(): Dinheiro` | Principal, FA3 |
| `Assinatura` | `ativar(protocolo: Texto): void` | Principal, FA3 |
| `Assinatura` | `obterConfirmacao(): ConfirmacaoContratacao` | Principal, FA3 |
| `Pedido` | `Pedido(assinatura: Assinatura)` | Principal |
| `Pedido` | `definirSelecao(selecao: Mapa<ItemCardapio, Inteiro>, plano: PlanoAssinatura, preferencias: Lista<PreferenciaAlimentar>, data: Data): Booleano` | Principal, FA2 |
| `Pedido` | `validarSelecao(selecao: Mapa<ItemCardapio, Inteiro>, plano: PlanoAssinatura, preferencias: Lista<PreferenciaAlimentar>, data: Data): Booleano` | Principal, FA2 |
| `Pedido` | `calcularTotalRefeicoes(selecao: Mapa<ItemCardapio, Inteiro>): Inteiro` | Principal, FA2 |
| `Pedido` | `sincronizarItens(selecao: Mapa<ItemCardapio, Inteiro>): void` | Principal, FA2 |
| `Pedido` | `buscarItem(item: ItemCardapio): ItemPedido [0..1]` | FA2 |
| `Pedido` | `removerItem(item: ItemPedido): void` | FA2 |
| `Pedido` | `confirmarSelecao(): Booleano` | Principal, FA2 |
| `Pedido` | `getItens(): Lista<ItemPedido>` | Principal, FA2 |
| `Pedido` | `aprovar(): void` | Principal, FA3 |
| `ItemPedido` | `ItemPedido(item: ItemCardapio, quantidade: Inteiro)` | Principal, FA2 |
| `ItemPedido` | `alterarQuantidade(quantidade: Inteiro): void` | FA2 |
| `Cardapio` | `itensElegiveis(plano: PlanoAssinatura, preferencias: Lista<PreferenciaAlimentar>): Lista<ItemCardapio>` | Principal |
| `Cardapio` | `estaVigente(data: Data): Booleano` | Principal, FA2 |
| `ItemCardapio` | `getOpcao(): OpcaoCardapio` | Principal, FA2 |
| `ItemCardapio` | `estaVigente(data: Data): Booleano` | Principal, FA2 |
| `OpcaoCardapio` | `atende(preferencias: Lista<PreferenciaAlimentar>): Booleano` | Principal, FA2 |
| `OpcaoCardapio` | `getCategoria(): CategoriaAlimento` | Principal, FA2 |
| `EnderecoEntrega` | `EnderecoEntrega(dados: DadosEndereco)` | Principal |
| `Entrega` | `Entrega(endereco: EnderecoEntrega, plano: PlanoAssinatura)` | Principal |
| `Entrega` | `calcularPrevisao(plano: PlanoAssinatura): Data` | Principal |
| `Entrega` | `getPrevisao(): Data` | Principal |
| `Pagamento` | `Pagamento(valor: Dinheiro, operadora: OperadoraCartao)` | Principal, FA3 |
| `Pagamento` | `confirmarAutorizacao(): void` | Principal, FA3 |
| `Pagamento` | `registrarRecusa(): void` | FA3 |

### Conferência do cenário

| Item do checklist | Onde está |
| --- | --- |
| Validação de celular e código SMS, código inválido e limite de tentativas | Fluxo principal, validação da identidade; diagrama de alternativos, FA1 |
| Seleção do plano, preferências alimentares e itens do cardápio | Fluxo principal, contratação do plano e montagem do pedido |
| Verificação da quantidade de refeições permitida pelo plano | Fluxo principal, validação do pedido; diagrama de alternativos, FA2 |
| Registro do endereço e transição para Aguardando Pagamento | Fluxo principal, definição da primeira entrega |
| Autorização com a operadora e pagamento não autorizado | Fluxo principal, pagamento; diagrama de alternativos, FA3 |
| Após aprovação: pagamento registrado, assinatura Ativa, pedido Aprovado, protocolo e confirmação | Fluxo principal, autorização e confirmação da contratação |

Os arquivos-fonte PlantUML ficam em `assets/diagramas-sequencia/08-sequencia-principal.puml` e `assets/diagramas-sequencia/09-sequencia-alternativos.puml`; o fonte de classes fica em `assets/diagramas-projeto` no repositório da wiki.

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
