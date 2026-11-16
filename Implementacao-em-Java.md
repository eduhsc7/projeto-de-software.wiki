# Implementação em Java — Cenário: Assinar Plano de Refeições

## Minha Refeição — Tradução dos Diagramas de Sequência e de Classes de Projeto para Java (Entrega 4)

Esta página documenta a implementação prática em **Java** do cenário de uso **“Assinar Plano de Refeições”**, traduzindo diretamente o **[Diagrama de Sequência Completo (`10-sequencia-completa.png`)](https://github.com/eduhsc7/projeto-de-software/wiki/Cenario-Assinar-Plano-de-Refeicoes#3-diagrama-de-sequência)** e o **[Diagrama de Classes de Projeto (`diagrama-classes-projeto.png`)](https://github.com/eduhsc7/projeto-de-software/wiki/Cenario-Assinar-Plano-de-Refeicoes#4-diagrama-de-classes-de-projeto)** elaborados na fase de análise e design.

- [1. Visão geral da arquitetura em Java](#1-visão-geral-da-arquitetura-em-java)
- [2. Correspondência entre os Diagramas UML e o Código-Fonte](#2-correspondência-entre-os-diagramas-uml-e-o-código-fonte)
- [3. Realização do Fluxo Principal e dos Fluxos Alternativos (FA1, FA2 e FA3)](#3-realização-do-fluxo-principal-e-dos-fluxos-alternativos-fa1-fa2-e-fa3)
- [4. Persistência de Dados em Arquivos CSV](#4-persistência-de-dados-em-arquivos-csv)
- [5. Como Compilar e Executar no Terminal do VS Code](#5-como-compilar-e-executar-no-terminal-do-vs-code)
- [6. Vídeo Explicativo](#6-vídeo-explicativo)

---

## 1. Visão geral da arquitetura em Java

O código-fonte em [`src/`](https://github.com/eduhsc7/projeto-de-software/tree/main/src) está organizado em pacotes que espelham os estereótipos UML do modelo de projeto:

| Pacote Java | Estereótipos UML | Classes Implementadas | Responsabilidade |
| --- | --- | --- | --- |
| `boundary` | `«boundary»` | `TelaIdentificacao`, `TelaContratacao`, `TelaPagamento` | Receber estímulos do usuário no terminal (cobrindo as 15 telas do protótipo) e exibir os retornos, delegando todas as decisões ao controlador. |
| `controller` | `«control»` | `AssinaturaController` | Coordenar o caso de uso e delegar regras e criação de instâncias às coleções, entidades e processadores. |
| `collection` | `«collection»` | `Assinantes`, `Assinaturas`, `Planos`, `PreferenciasAlimentares`, `Cardapios`, `EnderecosEntrega` | Localizar, criar e manter os objetos sob sua responsabilidade, sincronizando o estado em arquivos CSV na pasta `dados/`. |
| `service` | `«processor»`, `«external»` | `ProcessadorSMS`, `ProcessadorProtocolo`, `OperadoraCartao` | Enviar o código SMS simulado no console, gerar o protocolo único de contratação e analisar/autorizar solicitações de pagamento. |
| `entity` | `«entity»`, `«datatype»`, `«enumeration»` | `Assinante`, `CodigoConfirmacao`, `PlanoAssinatura`, `PreferenciaAlimentar`, `Assinatura`, `Pedido`, `ItemPedido`, `Cardapio`, `ItemCardapio`, `OpcaoCardapio`, `EnderecoEntrega`, `Entrega`, `Pagamento`, `DadosEndereco`, `DadosCartao`, `ConfirmacaoContratacao`, `SituacaoCodigo`, `SituacaoAssinatura`, `SituacaoPedido`, `SituacaoPagamento`, `CategoriaAlimento` | Executar as regras de negócio do domínio, controlar transições de estado e criar objetos-parte (composições). |

---

## 2. Correspondência entre os Diagramas UML e o Código-Fonte

A implementação preserva os mesmos nomes de classes, atributos, visibilidades (`public` / `private`), tipos de retorno e assinaturas de operações definidos no [Diagrama de Classes de Projeto](https://github.com/eduhsc7/projeto-de-software/wiki/Cenario-Assinar-Plano-de-Refeicoes#4-diagrama-de-classes-de-projeto) e na [Rastreabilidade das Operações](https://github.com/eduhsc7/projeto-de-software/wiki/Cenario-Assinar-Plano-de-Refeicoes#5-rastreabilidade-das-operações):

1. **Nenhuma instanciação de entidade pelo controlador:** `AssinaturaController` nunca chama `new Assinante(...)`, `new Assinatura(...)`, `new Pedido(...)`, `new EnderecoEntrega(...)` ou `new Pagamento(...)`. Toda criação parte da coleção ou entidade responsável (`Assinantes.localizarOuCadastrar`, `Assinante.emitirCodigo`, `Assinaturas.criar`, `Assinatura` criando seu `Pedido` inicial, `Pedido` criando seus `ItemPedido`, `EnderecosEntrega.cadastrar`, `Assinatura.definirPrimeiraEntrega` criando `Entrega` e `Assinatura.iniciarPagamento` criando `Pagamento`).
2. **Atributos derivados sem duplicação:** em `Assinatura.java`, `getEndereco()` (`/endereco`) e `getPrevisaoPrimeiraEntrega()` (`/previsaoPrimeiraEntrega`) são derivados diretamente do vínculo `primeiraEntrega: Entrega [0..1]`.
3. **Navegabilidade bidirecional no cardápio:** `ItemCardapio.estaVigente(data)` consulta `cardapio.estaVigente(data)` para validar a vigência da oferta no momento da montagem do pedido.

---

## 3. Realização do Fluxo Principal e dos Fluxos Alternativos (FA1, FA2 e FA3)

### Etapa 1 — Identificação e Validação do Celular (Telas 01 a 03 + FA1)
- **Fluxo Principal:** `TelaIdentificacao` aciona `controller.iniciarContratacao(celular)`, que delega a `assinantes.localizarOuCadastrar(celular)` (reutilizando o cadastro se já existir em `dados/assinantes.csv`), chama `assinante.emitirCodigo()` e envia o SMS via `processadorSMS.enviar(...)`. Na validação, `controller.confirmarCelular(assinante, valorInformado)` delega a `assinante.validarCodigo(...)` → `codigo.validar(...)`, que altera a situação para `VALIDADO`.
- **FA1 — Código inválido, bloqueio e reenvio:**
  - Se o valor informado estiver incorreto, `CodigoConfirmacao.validar` invoca `registrarTentativaInvalida()`. Enquanto `tentativasInvalidas < 3`, a situação permanece `PENDENTE`. Na **3ª tentativa inválida**, a situação passa a `BLOQUEADO`.
  - Quando `controller.reenviarCodigo(assinante)` é acionado, `Assinante.emitirCodigo()` verifica `codigoPendente()`: se houver um código ainda `PENDENTE`, chama `codigoAnterior.substituir()` (passando para `SUBSTITUIDO` e preservando-o no histórico) antes de instanciar um novo `CodigoConfirmacao` com `tentativasInvalidas = 0`.

### Etapa 2 — Contratação do Plano, Preferências e Montagem do Pedido (Telas 04 a 10 + FA2)
- **Fluxo Principal:** `TelaContratacao` consulta `controller.consultarPlanos()` e confirma o plano escolhido em `controller.contratarPlano(assinante, plano)`, que verifica `assinante.celularValidado()` e solicita `assinaturas.criar(assinante, plano)`. O construtor de `Assinatura` define `status = SituacaoAssinatura.EM_PREENCHIMENTO` e instancia `new Pedido(this)` com `status = SituacaoPedido.EM_MONTAGEM` e `selecaoConfirmada = false`.
- Em seguida, o usuário define suas `PreferenciaAlimentar` (`Tradicional`, `Vegetariana`, `Sem lactose`) e `controller.consultarRefeicoes(assinatura)` obtém do `Cardapio` vigente apenas as entradas `ItemCardapio` permitidas pelo plano (`plano.permiteOpcao`) e compatíveis com as preferências (`opcao.atende`).
- **FA2 — Seleção incompatível e ajuste no resumo:**
  - `Pedido.definirSelecao(...)` primeiro executa `validarSelecao(...)`, verificando seleção não vazia, quantidades `> 0`, vigência (`itemOferta.estaVigente`), permissão do plano, compatibilidade alimentar e limite de refeições (`calcularTotalRefeicoes` soma apenas itens `PRATO_PRINCIPAL` e verifica `plano.permiteQuantidade`).
  - Se qualquer regra falhar, retorna `false` **sem alterar os itens anteriores**.
  - Se válida, `sincronizarItens(...)` cria novos `ItemPedido` para entradas inéditas, chama `alterarQuantidade` nos itens já existentes do mesmo pedido e chama `removerItem` para itens desmarcados, redefinindo `selecaoConfirmada = false` até que o usuário confirme o resumo em `controller.confirmarPedido(assinatura)`.

### Etapa 3 — Primeira Entrega, Pagamento e Confirmação (Telas 11 a 15 + FA3)
- **Primeira Entrega (Telas 11 e 12):** `controller.definirLocalEntrega(assinatura, dados)` cadastra o `EnderecoEntrega` na coleção `EnderecosEntrega`, chama `assinatura.definirPrimeiraEntrega(endereco)` (que instancia `Entrega` e calcula a previsão conforme a periodicidade do plano), aciona `assinatura.aguardarPagamento()` (transicionando para `AGUARDANDO_PAGAMENTO`) e persiste via `assinaturas.guardar(assinatura)`.
- **Pagamento e Confirmação (Telas 13 a 15 + FA3):**
  - `controller.pagarAssinatura(assinatura, cartao)` chama `assinatura.iniciarPagamento(operadoraCartao)` (criando uma nova instância de `Pagamento` em `EM_ANALISE`) e consulta `operadoraCartao.autorizar(valorContratado, cartao)`.
  - **FA3 — Pagamento recusado:** se a operadora retornar `RECUSADO`, `pagamento.registrarRecusa()` é chamado, a tentativa recusada é preservada no histórico (`dados/pagamentos.csv`) e a assinatura permanece em `AGUARDANDO_PAGAMENTO`, permitindo nova tentativa, troca de cartão ou encerramento.
  - **Autorização e Ativação:** se `AUTORIZADO`, `pagamento.confirmarAutorizacao()` preenche `dataHoraConfirmacao`, `processadorProtocolo.gerar()` emite o número de protocolo e `assinatura.ativar(protocolo)` aprova o pedido inicial (`pedido.aprovar()` → `APROVADO`) e ativa a assinatura (`ATIVA`). Por fim, `controller.consultarConfirmacao(assinatura)` retorna `ConfirmacaoContratacao` para exibição na Tela 15.

---

## 4. Persistência de Dados em Arquivos CSV

As coleções (`package collection`) persistem automaticamente todos os dados em arquivos CSV (codificação UTF-8, separador `;`) no diretório `dados/`:

| Arquivo CSV | Coleção Responsável | Conteúdo Persistido |
| --- | --- | --- |
| `dados/assinantes.csv` | `Assinantes` | Celular, status de validação, preferências alimentares e total de códigos emitidos. |
| `dados/codigos_confirmacao.csv` | `Assinantes` | Histórico completo de códigos emitidos por assinante (`PENDENTE`, `VALIDADO`, `BLOQUEADO`, `SUBSTITUIDO`) e contador de tentativas inválidas. |
| `dados/planos.csv` | `Planos` | Catálogo de planos (`Plano Semanal`, `Plano Mensal`, `Plano Personalizado`). |
| `dados/preferencias_alimentares.csv` | `PreferenciasAlimentares` | Preferências disponíveis (`Tradicional`, `Vegetariana`, `Sem lactose`). |
| `dados/cardapios.csv` e `dados/itens_cardapio.csv` | `Cardapios` | Cardápios cadastrados, datas de vigência e opções oferecidas por categoria. |
| `dados/enderecos_entrega.csv` | `EnderecosEntrega` | Endereços de entrega cadastrados. |
| `dados/assinaturas.csv` | `Assinaturas` | Estado das assinaturas (`EM_PREENCHIMENTO`, `AGUARDANDO_PAGAMENTO`, `ATIVA`), protocolo e previsão. |
| `dados/pedidos.csv` e `dados/itens_pedido.csv` | `Assinaturas` | Estado do pedido inicial (`EM_MONTAGEM`, `APROVADO`), confirmação do resumo e itens selecionados com quantidades. |
| `dados/entregas.csv` | `Assinaturas` | Registro da primeira entrega vinculada à assinatura e sua data prevista. |
| `dados/pagamentos.csv` | `Assinaturas` | Histórico de todas as tentativas de pagamento (`RECUSADO` em FA3 e `AUTORIZADO` no fluxo principal), com timestamps de solicitação e confirmação. |

---

## 5. Como Compilar e Executar no Terminal do VS Code

No terminal integrado do VS Code, na raiz do repositório:

```bat
.\executar.bat
```

Ou para executar diretamente a **Demonstração Automática Guiada** (que percorre e imprime passo a passo o Fluxo Principal e os Fluxos Alternativos **FA1**, **FA2** e **FA3**, exibindo em seguida os arquivos CSV gerados):

```bat
.\executar.bat --demo
```

---

## 6. Vídeo Explicativo

O vídeo explicativo apresenta a relação entre o **Diagrama de Sequência Completo**, o **Diagrama de Classes de Projeto** e o **código-fonte em Java**, seguido da demonstração prática do sistema funcionando no terminal do VS Code (exercitando o Fluxo Principal, os Fluxos Alternativos **FA1**, **FA2** e **FA3**, e a persistência em arquivos CSV):

- ▶️ **[Assistir ao Vídeo Explicativo no YouTube (`https://youtu.be/xIyOvPayKi8`)](https://youtu.be/xIyOvPayKi8)**

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
