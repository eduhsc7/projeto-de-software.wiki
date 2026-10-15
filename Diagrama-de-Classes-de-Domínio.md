# Diagrama de Classes de Domínio

## Serviço de Assinatura de Marmitas — Minha Refeição

Modelo conceitual do cenário **“Assinar Plano de Refeições”**, revisado em **15/10/2026** conforme a avaliação. Abrange a validação do celular, a contratação inicial, as preferências, a seleção de alimentos, o endereço e as tentativas de pagamento, incluindo recusas.

O conteúdo complementa a [Lista de Classes Candidatas](https://github.com/eduhsc7/projeto-de-software/wiki/Lista-de-Classes-Candidatas) e o [Protótipo — Diagrama de Telas](https://github.com/eduhsc7/projeto-de-software/wiki/Prot%C3%B3tipo-%E2%80%90-Diagrama-de-Telas).

**Nível e escopo:** classes de domínio, com atributos, associações e restrições de negócio. O recorte continua sendo a contratação e seu **pedido inicial**. A geração de pedidos recorrentes, as cobranças futuras, os cancelamentos e os estornos não são especificados aqui. Não há métodos de implementação, controladores ou tabelas de banco de dados.

## Diagrama revisado

![Diagrama de classes de domínio de Minha Refeição](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-dominio/diagrama-dominio.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-dominio/diagrama-dominio.png) · [Versão vetorial SVG](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-dominio/diagrama-dominio.svg) · [Fonte editável PlantUML](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-dominio/diagrama-dominio.puml)

## Correções realizadas

| Ponto da avaliação | Alteração |
| --- | --- |
| Ausência de `CodigoConfirmacao` | Incluída a classe, ligada ao assinante, com valor, emissão, contador de tentativas inválidas e situação. |
| Atributos da validação | Incluídos `tentativasInvalidas: Inteiro = 0 {0..3}` e estados que distinguem código pendente, validado, bloqueado ou substituído. |
| `Assinatura — Pedido` opcional | Passou a **1 para 1**, com o papel `pedidoInicial`. A assinatura e o pedido inicial em montagem passam a existir juntos após a confirmação do plano, como decisão explícita de modelagem. |
| Novas tentativas de pagamento | Uma assinatura registra **0..*** pagamentos solicitados. Cada instância representa uma tentativa, inclusive recusada. No máximo uma pode ser autorizada neste recorte inicial. |
| Nomes de associações | Verbos descrevem o vínculo de negócio. A operadora **analisa** o pagamento, pois pode autorizar ou recusar; a assinatura **utiliza** um endereço. |
| Composição de endereço | Substituída por **associação simples**. O modelo não presume cópia exclusiva nem destruição do endereço junto da assinatura. |
| Estrutura do cardápio | Incluído `ItemCardapio`: `Cardapio` compõe suas entradas, e cada entrada oferece uma `OpcaoCardapio` reutilizável. `ItemPedido` seleciona essa entrada. |
| Clareza UML | Multiplicidades nas duas pontas, losangos apenas em composições justificadas, tipos enumerados explícitos e restrições que complementam os limites estruturais. |

## Classes e atributos

| Classe | Responsabilidade e atributos |
| --- | --- |
| `Assinante` | Pessoa que realiza a contratação. `celular: Texto` identifica o destino da validação no cenário; o atributo não declara por si só uma chave única. |
| `CodigoConfirmacao` | Código emitido para validar o celular do assinante. `valor: Texto`, `dataHoraEmissao: DataHora`, `tentativasInvalidas: Inteiro = 0 {0..3}` e `situacao: SituacaoCodigo`. O contador registra **erros**, não o total de submissões. |
| `PreferenciaAlimentar` | Preferência informada, como tradicional, vegetariana ou sem lactose. `descricao: Texto`. |
| `PlanoAssinatura` | Oferta comercial reutilizável. `nome: Texto`, `quantidadeRefeicoes: Inteiro {> 0}`, `periodicidadeEntrega: Texto` e `valor: Dinheiro`. |
| `Assinatura` | Contratação concreta. `status: SituacaoAssinatura`, `valorContratado: Dinheiro`, `numeroProtocolo: Texto [0..1]` e `previsaoPrimeiraEntrega: Data [0..1]`. Os dois últimos são obrigatórios na confirmação final. |
| `EnderecoEntrega` | Destino utilizado pela contratação. `logradouro`, `numero`, `bairro`, `cidade`, `uf` e `cep: Texto`; `complemento: Texto [0..1]`. Os componentes são um detalhamento de modelagem do endereço solicitado. |
| `Pedido` | Pedido inicial da assinatura, criado vazio e preenchido com a seleção. `status: SituacaoPedido`. |
| `ItemPedido` | Seleção de uma entrada do cardápio em um pedido. `quantidade: Inteiro {> 0}`. A quantidade pertence ao item selecionado, não à opção do catálogo. |
| `Cardapio` | Oferta de opções em um período. `inicioVigencia: Data` e `fimVigencia: Data`. A vigência é uma hipótese de detalhamento para representar o cardápio atualizado. |
| `ItemCardapio` | Entrada exclusiva de um cardápio que oferece uma opção. Materializa o contexto da oferta; não precisa de atributos adicionais neste recorte. |
| `OpcaoCardapio` | Alimento reutilizável em diferentes cardápios. `nome: Texto` e `categoria: CategoriaAlimento`. |
| `Pagamento` | Uma solicitação de pagamento da contratação, com seu resultado. `valor: Dinheiro`, `dataHoraSolicitacao: DataHora`, `dataHoraConfirmacao: DataHora [0..1]` e `situacao: SituacaoPagamento`. Uma nova tentativa gera outra instância. |
| `OperadoraCartao` | Organização que analisa a solicitação e autoriza ou recusa o pagamento. `nome: Texto`. |

`Texto`, `Inteiro`, `Dinheiro`, `Data` e `DataHora` são tipos conceituais. O modelo não determina linguagem, armazenamento de códigos, algoritmo de geração ou formato de banco de dados.

### Enumerações

| Tipo | Valores |
| --- | --- |
| `SituacaoCodigo` | `PENDENTE`, `VALIDADO`, `BLOQUEADO`, `SUBSTITUIDO` |
| `SituacaoAssinatura` | `EM_PREENCHIMENTO`, `AGUARDANDO_PAGAMENTO`, `ATIVA` |
| `SituacaoPedido` | `EM_MONTAGEM`, `APROVADO` |
| `SituacaoPagamento` | `EM_ANALISE`, `AUTORIZADO`, `RECUSADO` |
| `CategoriaAlimento` | `PRATO_PRINCIPAL`, `ACOMPANHAMENTO`, `SOBREMESA` |

As situações intermediárias e os nomes dos estados do código e do pagamento são decisões de modelagem para representar os resultados dos fluxos. `AGUARDANDO_PAGAMENTO`, `ATIVA` e pedido `APROVADO` correspondem às situações nomeadas no cenário. As categorias de alimentos compartilham os atributos necessários; não há diferenças que exijam subclasses neste escopo.

## Associações e multiplicidades

O pequeno triângulo junto ao nome da associação indica **sentido de leitura**, não navegabilidade. A multiplicidade em uma extremidade informa quantas instâncias daquela classe podem se relacionar a uma instância da classe oposta.

| Associação e leitura | Multiplicidades nos dois sentidos |
| --- | --- |
| `Assinante` **recebe** `CodigoConfirmacao` | Um assinante recebe **0..*** códigos ao longo das emissões. Cada código pertence a **1** assinante. |
| `Assinante` **realiza** `Assinatura` | Um assinante realiza **0..*** assinaturas. Cada assinatura tem **1** assinante. |
| `Assinante` **declara** `PreferenciaAlimentar` | Um assinante declara **0..*** preferências. Cada preferência pode ser declarada por **0..*** assinantes. |
| `Assinatura` **refere-se a** `PlanoAssinatura` | Uma assinatura tem **1** plano. Cada plano participa de **0..*** assinaturas. |
| `Assinatura` **utiliza** `EnderecoEntrega` | Uma assinatura utiliza **0..1** endereço durante o preenchimento. Cada endereço pode ser utilizado por **0..*** assinaturas. |
| `Assinatura` **origina** `Pedido` | Uma assinatura origina **1** pedido inicial. Cada pedido pertence a **1** assinatura. |
| `Assinatura` **registra** `Pagamento` | Uma assinatura registra **0..*** tentativas de pagamento. Cada pagamento se refere a **1** assinatura. |
| `OperadoraCartao` **analisa** `Pagamento` | Uma operadora analisa **0..*** pagamentos. Cada solicitação é analisada por **1** operadora. |
| `Pedido` **contém** `ItemPedido` — composição | Um pedido contém **0..*** itens enquanto está em montagem. Cada item pertence exclusivamente a **1** pedido. |
| `ItemPedido` **seleciona** `ItemCardapio` | Cada item de pedido seleciona **1** entrada do cardápio. Uma entrada pode ser selecionada por **0..*** itens de pedidos. |
| `Cardapio` **contém** `ItemCardapio` — composição | Um cardápio publicado contém **1..*** entradas. Cada entrada pertence exclusivamente a **1** cardápio. |
| `ItemCardapio` **oferece** `OpcaoCardapio` | Cada entrada oferece **1** opção. Uma opção aparece em **0..*** entradas de cardápios. |
| `PlanoAssinatura` **permite** `OpcaoCardapio` | Um plano permite **1..*** opções. Uma opção pode ser permitida por **0..*** planos. |
| `OpcaoCardapio` **atende a** `PreferenciaAlimentar` | Uma opção atende a **0..*** preferências. Uma preferência pode ser atendida por **0..*** opções. |

O mínimo zero nas preferências permite representar o momento anterior ao preenchimento; não autoriza ignorar essa etapa. Os mínimos de uma entrada por cardápio e de uma opção por plano representam ofertas publicadas, não cadastros vazios em preparação.

### Por que o pedido inicial passou a ser obrigatório?

A revisão adota uma regra de criação explícita: ao confirmar o plano, são criados a `Assinatura` em `EM_PREENCHIMENTO` e seu `Pedido` inicial em `EM_MONTAGEM`, ainda sem itens. Assim, a relação é **1 para 1** em todo o ciclo representado. Não se pressupõe que o pedido já esteja aprovado ou completo.

Isso resolve a obrigatoriedade estrutural sem transformar o diagrama em um modelo de entregas recorrentes. Uma futura ampliação para vários pedidos por assinatura exigiria detalhar os ciclos, a geração desses pedidos e suas cobranças; o fluxo inicial não basta para definir essas regras.

## Composição, endereço e contexto da oferta

**Pedido — ItemPedido:** o losango preenchido permanece em `Pedido`. A seleção com sua quantidade só existe como parte desse pedido. Destruir conceitualmente o pedido destrói seus itens ainda contidos, mas não as opções selecionadas.

**Assinatura — EnderecoEntrega:** agora é associação simples. O enunciado pede um endereço para entrega, mas não estabelece cópia exclusiva nem dependência de destruição. O vínculo admite reutilização do endereço em outras assinaturas. Cancelar ou remover uma assinatura não implica eliminar o endereço. A política de alteração e preservação histórica dos dados de entrega precisa ser detalhada se o escopo incluir edições posteriores.

**Cardapio — ItemCardapio — OpcaoCardapio:** o losango preenchido fica em `Cardapio`, apontando para sua entrada exclusiva. A opção continua independente e pode aparecer em vários cardápios. `ItemCardapio` é uma classe explícita que materializa o vínculo de oferta; o desenho não utiliza a notação de classe associativa UML.

O par **(cardápio, opção)** é único: uma opção não aparece duas vezes no mesmo cardápio. `ItemPedido` referencia a entrada escolhida; sua opção é obtida por essa entrada, evitando uma associação direta redundante que poderia apontar para outra opção.

Retirar um cardápio de vigência não destrói suas entradas nem suas opções. Cardápios e entradas referenciados por pedidos são preservados para manter o contexto da seleção. A destruição conceitual de um cardápio destruiria suas entradas, mas não as opções; portanto, não é permitida enquanto essas entradas sustentarem pedidos preservados. Essa restrição não define exclusão física de registros.

## Regras de negócio

### Validação do celular — FA1

1. Cada emissão cria um `CodigoConfirmacao` em `PENDENTE`, com `tentativasInvalidas = 0`.
2. Uma submissão inválida incrementa o contador. Ao atingir **3**, o código passa a `BLOQUEADO` e não pode mais validar o celular.
3. Um código correto, ainda pendente e com menos de três erros, passa a `VALIDADO`. A confirmação do plano exige a validação prévia do celular.
4. O novo código possui contador próprio; não reabre o bloqueado. Há no máximo um código `PENDENTE` por assinante. Se houver reenvio antes do bloqueio, o código ainda pendente passa a `SUBSTITUIDO` — decisão de modelagem para evitar códigos concorrentes válidos.
5. Um código validado, bloqueado ou substituído não pode ser reutilizado. A relação com o assinante é independente da assinatura, pois a validação antecede a escolha do plano.

O limite de três erros vem do fluxo alternativo documentado. Emissão, situação e regra de substituição tornam essa regra representável no modelo. Não foi inventado prazo de expiração ou tamanho fixo do código.

### Seleção de alimentos — FA2

Cada `ItemPedido` tem quantidade positiva e seleciona uma entrada de um cardápio vigente **no momento da escolha**. A opção oferecida deve ser permitida pelo plano e compatível com as preferências aplicáveis. `inicioVigencia <= fimVigencia`.

Para um pedido `APROVADO`, são obrigatórios pelo menos um item e uma seleção compatível com a quantidade de refeições do plano. Enquanto `EM_MONTAGEM`, o pedido pode não ter itens. Para uma mesma entrada de cardápio no mesmo pedido, a quantidade é consolidada em um único `ItemPedido`.

Disponibilidade no cardápio, permissão do plano e compatibilidade alimentar são condições distintas. No FA2, uma quantidade incompatível exige ajuste antes da aprovação.

**Ponto em aberto preservado:** o enunciado não define como pratos, acompanhamentos e sobremesas se combinam para contar uma refeição. Por isso, não se impõe que a soma das quantidades de todos os itens seja igual à quantidade de refeições contratada.

### Endereço e pagamento — FA3

Depois de registrar o endereço e concluir uma seleção válida, a assinatura passa a `AGUARDANDO_PAGAMENTO`. Nesse estado, o endereço é obrigatório, embora a multiplicidade geral seja `0..1` para permitir o preenchimento anterior.

Cada solicitação à operadora gera um `Pagamento` em `EM_ANALISE`. A resposta define `AUTORIZADO` ou `RECUSADO`. Em caso de recusa, o registro é preservado, a assinatura permanece aguardando pagamento e uma nova tentativa cria outra instância, inclusive quando se utiliza outro cartão.

Neste recorte inicial, há **no máximo um pagamento em análise** e **no máximo um autorizado** por assinatura. Uma nova tentativa é permitida após recusa; após autorização, não se inicia outra cobrança inicial. Esses limites são restrições complementares ao `0..*`, que permite preservar as tentativas sucessivas.

`dataHoraConfirmacao` é preenchida somente para um pagamento `AUTORIZADO`, sendo obrigatória nesse estado e não anterior a `dataHoraSolicitacao`. `Pagamento.valor` registra o valor solicitado; em uma tentativa autorizada, corresponde ao valor confirmado. Não são representados cadastro de cartões, parcelamento, estornos ou divisão da cobrança entre vários pagamentos.

### Confirmação da contratação

Ao concluir a autorização, a assinatura passa a `ATIVA`, o pedido inicial passa a `APROVADO` e a confirmação apresenta plano, refeições, periodicidade, endereço, previsão da primeira entrega e protocolo.

Uma assinatura **ATIVA** exige, simultaneamente:

- Exatamente um endereço de entrega;
- Seu pedido inicial aprovado, com itens e seleção válida;
- Exatamente um pagamento autorizado entre suas tentativas;
- Número de protocolo e previsão da primeira entrega preenchidos.

`PlanoAssinatura.valor`, `Assinatura.valorContratado` e `Pagamento.valor` distinguem o preço da oferta, o valor da contratação e o valor solicitado à operadora. Sem descontos ou acréscimos definidos neste escopo, a tentativa de pagamento inicial usa o valor contratado.

## Refinamento e limites

`CodigoConfirmacao` passa a ser aceito da lista original de candidatas, pois seu estado e suas tentativas são relevantes ao domínio avaliado. `ItemPedido` continua registrando a quantidade selecionada. `ItemCardapio` é acrescentado para representar a oferta de uma opção em um cardápio específico.

`Protocolo` permanece como `Assinatura.numeroProtocolo`. `PratoPrincipal`, `Acompanhamento` e `Sobremesa` continuam representados por categorias de `OpcaoCardapio`. `OperadoraCartaoCredito` continua com o nome abreviado `OperadoraCartao`. `CartaoCredito` não ganha uma classe de cadastro, pois o cenário descreve seu uso para solicitar autorização, sem exigir gerenciamento de cartões.

São decisões de modelagem declaradas: a criação conjunta da assinatura e do pedido inicial, os estados intermediários, a vigência do cardápio, a preservação das tentativas, a entrada exclusiva no cardápio, o limite de uma análise de pagamento por vez e a substituição de códigos pendentes. Os detalhes de recorrência, edição posterior de endereços e composição de uma refeição continuam pendentes de requisitos específicos.

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
