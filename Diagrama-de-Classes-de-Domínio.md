# Diagrama de Classes de Domínio

## Serviço de Assinatura de Marmitas — Minha Refeição

Esta página apresenta o **Diagrama de Classes de Domínio** do cenário de uso **“Assinar Plano de Refeições”**, referente à plataforma **Minha Refeição**.

O modelo representa os conceitos do negócio envolvidos na contratação inicial: assinante, plano, preferências alimentares, cardápio, seleção de alimentos, endereço de entrega e pagamento. Também permite representar a contratação ainda incompleta, antes da confirmação do pagamento.

O conteúdo complementa a [Lista de Classes Candidatas](https://github.com/eduhsc7/projeto-de-software/wiki/Lista-de-Classes-Candidatas) e o [Protótipo - Diagrama de Telas](https://github.com/eduhsc7/projeto-de-software/wiki/Prot%C3%B3tipo-%E2%80%90-Diagrama-de-Telas).

---

## 1. Objetivo e Escopo

O objetivo é identificar quais informações e relações precisam existir no domínio para realizar a assinatura de um plano de refeições.

O diagrama abrange:

- Identificação do assinante pelo celular informado no cenário;
- Escolha de um plano com quantidade de refeições, periodicidade e valor;
- Registro de preferências alimentares;
- Consulta às opções do cardápio e seleção dos alimentos;
- Montagem do pedido inicial;
- Registro do endereço de entrega;
- Confirmação do pagamento e ativação da assinatura;
- Registro do protocolo e da previsão da primeira entrega.

**Nível adotado:** modelo conceitual de domínio. Por isso, as classes apresentam atributos e relações do negócio, sem métodos de implementação, controladores, telas ou tabelas de banco de dados.

**Limite do escopo:** são representados o pedido inicial e seu pagamento. A geração de pedidos recorrentes, as cobranças futuras, os cancelamentos e os estornos exigiriam um detalhamento adicional.

---

## 2. Diagrama

![Diagrama de classes de domínio revisado com agregação e composição](https://github.com/user-attachments/assets/41232350-6e1d-4961-956a-28a4af43ec39)

---

## 3. Como Ler o Diagrama

Cada **caixa de classe** apresenta o nome de um conceito e seus atributos. Por exemplo, `PlanoAssinatura` apresenta a quantidade de refeições, a periodicidade e o valor da oferta.

As **linhas contínuas** representam associações. Os verbos sobre as linhas indicam o significado de cada relação, como “contrata”, “adota” e “seleciona”.

As **multiplicidades** indicam quantas instâncias de uma classe podem se relacionar com uma instância da classe na outra extremidade:

| Multiplicidade | Significado |
| --- | --- |
| `1` | Exatamente uma instância. |
| `0..1` | Nenhuma ou uma instância. |
| `0..*` | Nenhuma, uma ou várias instâncias. |
| `1..*` | Uma ou várias instâncias. |

Na relação entre `Assinante` e `Assinatura`, por exemplo, o `0..*` junto de `Assinatura` significa que um assinante pode ter várias assinaturas ou ainda não ter nenhuma. O `1` junto de `Assinante` significa que cada assinatura pertence a exatamente um assinante.

O **losango preenchido** indica composição: aparece em `Pedido` na relação com `ItemPedido` e em `Assinatura` na relação com sua cópia de `EnderecoEntrega`. O **losango vazio** em `Cardapio` indica agregação compartilhada de `OpcaoCardapio`. Em ambos os casos, o losango fica na extremidade do todo.

As caixas identificadas por **«enumeration»** definem os valores permitidos para os atributos de categoria e situação. Elas são tipos do domínio, não novas entidades. Nos atributos, `[0..1]` indica um valor opcional e `{> 0}` indica quantidade positiva. As cores ajudam na leitura e não acrescentam significado à notação.

---

## 4. Classes e Atributos

### 4.1. Assinante

Representa a pessoa que contrata o serviço.

- **`celular`:** número informado no início do caso de uso e utilizado para receber o código de confirmação.

O modelo utiliza apenas o dado exigido pelo cenário. A existência desse atributo não declara, por si só, que o celular seja uma chave única.

### 4.2. PreferenciaAlimentar

Representa uma preferência informada pelo assinante, como **tradicional**, **vegetariana** ou **sem lactose**.

- **`descricao`:** identificação da preferência.

Uma mesma preferência pode ser compartilhada por vários assinantes e atendida por várias opções do cardápio. O enunciado não define todas as combinações possíveis entre preferências; essa compatibilidade deve ser detalhada quando necessário.

### 4.3. PlanoAssinatura

Representa a oferta comercial disponível para contratação.

- **`nome`:** identificação do plano;
- **`quantidadeRefeicoes`:** quantidade de refeições prevista no plano;
- **`periodicidadeEntrega`:** frequência de entrega;
- **`valor`:** preço apresentado na oferta.

O plano pode ser contratado por vários assinantes. No modelo, a quantidade e a periodicidade pertencem ao plano selecionado. Regras adicionais para personalização dessas condições não estão detalhadas no enunciado.

### 4.4. Assinatura

Representa a contratação concreta de um plano por um assinante.

- **`status`:** situação da contratação;
- **`valorContratado`:** valor registrado para aquela contratação;
- **`numeroProtocolo`:** número apresentado na confirmação;
- **`previsaoPrimeiraEntrega`:** data prevista para a primeira entrega.

`PlanoAssinatura` descreve a oferta; `Assinatura` registra uma contratação dessa oferta. A separação permite que várias contratações adotem o mesmo plano.

O protocolo e a previsão aparecem com multiplicidade `[0..1]` nos próprios atributos, pois podem estar ausentes enquanto o processo está incompleto. Ambos devem estar disponíveis na confirmação final, conforme o cenário. A assinatura passa a existir neste modelo após a escolha do plano.

### 4.5. EnderecoEntrega

Representa o destino informado para a contratação.

- **`logradouro`, `numero`, `complemento`, `bairro`, `cidade`, `uf` e `cep`:** dados que descrevem o local de entrega.

Esses campos são um detalhamento de modelagem; o enunciado exige o endereço, mas não enumera todos os seus componentes. O complemento pode não se aplicar a determinado endereço.

**Decisão de modelagem:** `EnderecoEntrega` representa uma cópia dos dados de entrega pertencente exclusivamente à contratação, e não um endereço de uma agenda compartilhada. Por isso, foi adotada composição com `Assinatura`. Duas contratações podem guardar dados iguais em cópias distintas. Se o sistema passar a reutilizar o mesmo endereço cadastrado entre contratações, essa relação deverá ser revista como associação simples. O atributo `complemento` é opcional, indicado por `[0..1]`.

### 4.6. Pedido

Representa a seleção inicial de alimentos da assinatura.

- **`status`:** situação do pedido; o cenário determina a situação **Aprovado** após a confirmação do pagamento.

O pedido agrupa os itens selecionados. Durante a montagem, ele pode existir sem itens; para ser aprovado, precisa conter uma seleção válida.

### 4.7. ItemPedido

Representa a seleção de uma opção do cardápio dentro de um pedido.

- **`quantidade`:** número de unidades selecionadas daquela opção, sempre maior que zero.

Por exemplo, selecionar duas unidades de uma opção pode ser representado por um item com quantidade igual a dois. A quantidade pertence à seleção feita naquele pedido, e não à opção disponível no catálogo.

### 4.8. OpcaoCardapio

Representa um alimento que pode ser selecionado.

- **`nome`:** identificação da opção;
- **`categoria`:** classificação como **prato principal**, **acompanhamento** ou **sobremesa**.

As três categorias compartilham os atributos necessários neste escopo. Como o enunciado não exige atributos ou responsabilidades distintos para cada uma, elas são valores da enumeração `CategoriaAlimento`: `PRATO_PRINCIPAL`, `ACOMPANHAMENTO` e `SOBREMESA`. Cada `OpcaoCardapio` tem uma categoria; não foram criadas subclasses sem características próprias.

### 4.9. Cardapio

Representa o conjunto de opções oferecidas em um período.

- **`inicioVigencia`:** início do período de disponibilidade;
- **`fimVigencia`:** término desse período.

A vigência é uma hipótese de detalhamento para representar o cardápio atualizado. Uma opção pode ser reutilizada em vários cardápios, como em períodos diferentes. A relação não duplica a opção a cada publicação.

### 4.10. Pagamento

Representa o pagamento confirmado e registrado na contratação inicial.

- **`valor`:** valor confirmado;
- **`dataHoraConfirmacao`:** momento da confirmação.

Uma tentativa recusada não gera uma instância dessa classe neste modelo. O histórico de tentativas, os dados do cartão e os estornos não são representados.

### 4.11. OperadoraCartao

Representa a organização que autoriza o pagamento com cartão de crédito.

- **`nome`:** identificação da operadora.

Sua presença representa uma relação de negócio com o pagamento. A comunicação técnica com a operadora seria detalhada em outras visões da solução.

### 4.12. Tipos dos atributos

`Texto`, `Inteiro`, `Dinheiro`, `Data` e `DataHora` são tipos conceituais. Não especificam tipos de uma linguagem de programação ou de um banco de dados.

As enumerações agora aparecem explicitamente no desenho:

| Tipo | Valores | Origem |
| --- | --- | --- |
| `CategoriaAlimento` | `PRATO_PRINCIPAL`, `ACOMPANHAMENTO`, `SOBREMESA` | Categorias do enunciado. |
| `SituacaoAssinatura` | `EM_PREENCHIMENTO`, `AGUARDANDO_PAGAMENTO`, `ATIVA` | As duas últimas situações vêm do enunciado. `EM_PREENCHIMENTO` é uma decisão de modelagem para a contratação após a escolha do plano e antes da etapa de pagamento. |
| `SituacaoPedido` | `EM_MONTAGEM`, `APROVADO` | `APROVADO` vem do enunciado. `EM_MONTAGEM` é uma decisão de modelagem para o pedido enquanto a seleção está sendo feita. |

Esses valores cobrem o recorte inicial. Cancelamentos, estornos e o ciclo completo de uma assinatura recorrente continuam fora do escopo.

---

## 5. Associações e Multiplicidades

| Associação | Leitura nos dois sentidos |
| --- | --- |
| **Assinante — Assinatura** | Um assinante pode contratar **zero ou várias assinaturas**. Cada assinatura pertence a **exatamente um assinante**. |
| **Assinante — PreferenciaAlimentar** | Um assinante pode informar **zero ou várias preferências**. Uma preferência pode ser informada por **zero ou vários assinantes**. |
| **Assinatura — PlanoAssinatura** | Cada assinatura adota **exatamente um plano**. Um plano pode ser adotado por **zero ou várias assinaturas**. |
| **Assinatura — EnderecoEntrega (composição)** | Uma assinatura pode ter **zero ou um endereço** durante o preenchimento. Cada endereço representado pertence a **exatamente uma assinatura**. |
| **Assinatura — Pedido** | Uma assinatura pode originar **zero ou um pedido inicial**. Cada pedido pertence a **exatamente uma assinatura**. |
| **Assinatura — Pagamento** | Uma assinatura pode ter **zero ou um pagamento confirmado**. Cada pagamento pertence a **exatamente uma assinatura**. |
| **Pedido — ItemPedido (composição)** | Um pedido pode conter **zero ou vários itens** durante a montagem. Cada item pertence a **exatamente um pedido**. |
| **ItemPedido — OpcaoCardapio** | Cada item seleciona **exatamente uma opção**. Uma opção pode aparecer em **zero ou vários itens de pedido**. |
| **Cardapio — OpcaoCardapio (agregação)** | Um cardápio oferece **uma ou várias opções**. Uma opção pode aparecer em **zero ou vários cardápios**. |
| **PlanoAssinatura — OpcaoCardapio** | Um plano permite **uma ou várias opções**. Uma opção pode ser permitida por **zero ou vários planos**. |
| **OpcaoCardapio — PreferenciaAlimentar** | Uma opção pode atender a **zero ou várias preferências**. Uma preferência pode ser atendida por **zero ou várias opções**. |
| **OperadoraCartao — Pagamento** | Uma operadora pode autorizar **zero ou vários pagamentos**. Cada pagamento tem **exatamente uma operadora** responsável. |

**Por que existem associações opcionais?** O diagrama também representa etapas incompletas do caso de uso. Uma assinatura pode existir antes de o endereço ser preenchido ou de o pagamento ser confirmado. A aprovação acrescenta restrições: assinatura ativa exige endereço, pedido inicial com seleção válida e pagamento confirmado.

O mínimo zero nas preferências permite representar o momento anterior ao preenchimento. Ele não estabelece, sozinho, que a etapa de preferências possa ser ignorada ao concluir a contratação.

Os mínimos de uma opção por cardápio e por plano representam ofertas disponíveis para uso. Cadastros vazios em preparação não foram contemplados.

---

## 6. Agregação, Composição e Associações

### 6.1. Composição: Pedido e ItemPedido

O losango preenchido fica em `Pedido`. Cada `ItemPedido` pertence a exatamente um pedido, registra uma seleção daquele pedido e não possui existência independente. Um pedido em montagem pode estar vazio (`0..*`); para ser aprovado, deve conter ao menos um item e respeitar as regras de seleção.

No modelo conceitual, destruir o pedido implica destruir seus itens ainda contidos. Remover um item não remove a opção do cardápio selecionada, que pode ser utilizada por outros pedidos. Essa regra conceitual não impõe exclusão física de registros de banco de dados.

### 6.2. Composição: Assinatura e EnderecoEntrega

O losango preenchido fica em `Assinatura`. Foi adotada a hipótese de que o endereço é uma cópia exclusiva da contratação. Essa cópia depende da assinatura e não é compartilhada por outra contratação. Destruir a assinatura como objeto conceitual implica destruir a cópia de endereço que a compõe.

A multiplicidade `0..1` permite que a assinatura ainda não tenha endereço durante o preenchimento; a conclusão exige um endereço. Cancelar uma assinatura não significa destruir seu registro ou o histórico. O enunciado não especifica política de descarte.

### 6.3. Agregação compartilhada: Cardapio e OpcaoCardapio

O losango vazio fica em `Cardapio`. Um cardápio reúne uma ou mais opções, mas as opções têm existência independente e podem ser reutilizadas em outros cardápios.

Retirar uma opção de um cardápio ou deixar de utilizar um cardápio não destrói a opção nem a remove dos demais cardápios e pedidos. A multiplicidade `0..*` no lado de Cardapio permite que uma opção esteja temporariamente fora de qualquer cardápio ou faça parte de vários deles.

A agregação é uma decisão para explicitar esse agrupamento compartilhado. A associação simples da versão anterior também era válida; ela apenas não destacava a relação de todo e parte.

### 6.4. Relações que permanecem associações simples

- `Assinante — Assinatura` representa contratação; não estabelece destruição de contratos ao remover um cadastro.
- `Assinatura — PlanoAssinatura` representa a adoção de uma oferta reutilizável.
- `Assinatura — Pedido` e `Assinatura — Pagamento` são vínculos com registros do processo; o enunciado não estabelece dependência de destruição que justifique composição.
- `PlanoAssinatura — OpcaoCardapio` expressa permissão, não propriedade das opções.
- Preferências, opções e operadora mantêm sua existência independente das associações em que participam.

---

## 7. Regras de Negócio e Fluxos Alternativos

### 7.1. Seleção de alimentos

A seleção deve respeitar a quantidade permitida pelo plano. Cada item precisa ter quantidade positiva, e as opções apresentadas devem considerar sua disponibilidade, o plano contratado e as preferências aplicáveis.

Disponibilidade no cardápio, permissão do plano e compatibilidade alimentar são condições diferentes. Uma opção associada a um plano não está necessariamente disponível em um cardápio vigente.

No **FA2 — Quantidade incompatível com o plano**, o sistema informa o limite e solicita o ajuste da seleção. O pedido não pode ser aprovado com uma composição incompatível.

**Ponto em aberto:** o enunciado não define como pratos principais, acompanhamentos e sobremesas se combinam para contar uma refeição. Portanto, não se pode afirmar que a soma das quantidades de todos os itens seja a quantidade de refeições do plano. O modelo registra as seleções, mas não agrupa os componentes em uma classe de refeição completa.

### 7.2. Endereço e espera pelo pagamento

Após o armazenamento do endereço, a assinatura passa para **Aguardando Pagamento**, conforme o passo 23 do fluxo principal.

O enunciado não nomeia as situações anteriores. Para representar o processo incompleto, a revisão adota `EM_PREENCHIMENTO` para a assinatura e `EM_MONTAGEM` para o pedido. São estados inferidos de modelagem, distintos das situações expressamente nomeadas no enunciado.

### 7.3. Pagamento não autorizado

No **FA3 — Pagamento não autorizado**, a assinatura permanece **Aguardando Pagamento**. O assinante pode tentar novamente ou informar outro cartão.

Como `Pagamento` representa apenas confirmações, uma recusa mantém a ausência de pagamento confirmado. Se o assinante desistir, o processo termina sem ativar o plano. Não há uma classe de tentativa nem histórico de recusas neste escopo.

### 7.4. Pagamento confirmado

Após a confirmação da operadora:

1. O pagamento é registrado;
2. A assinatura passa para **Ativa**;
3. O pedido passa para **Aprovado**;
4. O protocolo é gerado;
5. A confirmação apresenta plano, refeições, periodicidade, endereço, previsão da primeira entrega e protocolo.

`PlanoAssinatura.valor`, `Assinatura.valorContratado` e `Pagamento.valor` representam, respectivamente, o preço da oferta, o valor da contratação e o valor confirmado. O enunciado não detalha descontos, acréscimos ou regras de alteração de preço.

### 7.5. Validação do celular

No **FA1 — Código de confirmação inválido**, o sistema permite novas tentativas e, após três tentativas inválidas, encerra a validação daquele código e solicita o envio de um novo.

Essa regra continua pertencendo ao caso de uso. O código e suas tentativas não foram transformados em classes neste recorte do domínio; o diagrama não pretende representar a sequência de autenticação.

---

## 8. Refinamento da Lista de Classes Candidatas

A [lista inicial da wiki](https://github.com/eduhsc7/projeto-de-software/wiki/Lista-de-Classes-Candidatas) reúne substantivos candidatos. O refinamento avalia quais representam classes, atributos, categorias ou conceitos fora do escopo escolhido.

| Candidato ou conceito | Tratamento no diagrama | Justificativa |
| --- | --- | --- |
| `Assinante`, `PlanoAssinatura`, `Assinatura`, `PreferenciaAlimentar`, `EnderecoEntrega`, `Cardapio`, `Pedido` e `Pagamento` | Mantidos como classes. | Representam conceitos com informações e relações próprias no cenário. |
| `PratoPrincipal`, `Acompanhamento` e `Sobremesa` | Reunidos em `OpcaoCardapio`, diferenciados por `categoria`. | O escopo não exige atributos ou responsabilidades específicos que justifiquem três classes distintas. |
| `OperadoraCartaoCredito` | Representada como `OperadoraCartao`. | Nome abreviado para o mesmo conceito de operadora de cartão de crédito. |
| `Protocolo` | Representado por `Assinatura.numeroProtocolo`. | O cenário exige o número de confirmação, sem outras informações ou relações próprias. |
| `CartaoCredito` | Não incluído como classe neste recorte. | Os dados são informados para solicitar autorização; não foi definido um cadastro ou gerenciamento de cartões no domínio modelado. |
| `CodigoConfirmacao` | Não incluído como classe neste recorte. | Representa o mecanismo de validação do celular, tratado no comportamento do caso de uso. |
| Seleção de uma opção com quantidade | Acrescentada como `ItemPedido`. | A quantidade pertence à seleção de uma opção em um pedido específico. |

Essa comparação documenta o refinamento e preserva a lista inicial como registro da identificação de candidatos.

---

## 9. Exemplo de Leitura do Modelo

1. Um **Assinante** informa o celular e conclui sua validação no caso de uso.
2. Ele escolhe um **PlanoAssinatura**. A contratação é representada por uma **Assinatura**, ligada ao assinante e ao plano.
3. O assinante informa suas **PreferenciasAlimentares**. No diagrama, cada uma é uma instância de `PreferenciaAlimentar`.
4. O **Cardapio** apresenta **OpcoesCardapio** disponíveis. Cada opção selecionada é representada em um **ItemPedido**, com sua quantidade, dentro do **Pedido** inicial.
5. O **EnderecoEntrega** é informado e a assinatura passa a aguardar o pagamento.
6. A **OperadoraCartao** autoriza o pagamento. Um **Pagamento** confirmado é registrado para a assinatura.
7. A assinatura torna-se **Ativa**, o pedido torna-se **Aprovado** e a confirmação apresenta protocolo e previsão da primeira entrega.

As classes mostram os conceitos envolvidos nesse exemplo. A ordem das interações pertence ao cenário de uso e ao protótipo.

---

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
