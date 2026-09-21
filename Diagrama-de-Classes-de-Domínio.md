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

```mermaid
classDiagram
direction TB

class Assinante {
    celular: Texto
}

class PreferenciaAlimentar {
    descricao: Texto
}

class PlanoAssinatura {
    nome: Texto
    quantidadeRefeicoes: Inteiro
    periodicidadeEntrega: Texto
    valor: Dinheiro
}

class Assinatura {
    status: SituacaoAssinatura
    valorContratado: Dinheiro
    numeroProtocolo: Texto
    previsaoPrimeiraEntrega: Data
}

class EnderecoEntrega {
    logradouro: Texto
    numero: Texto
    complemento: Texto
    bairro: Texto
    cidade: Texto
    uf: Texto
    cep: Texto
}

class Pedido {
    status: SituacaoPedido
}

class ItemPedido {
    quantidade: Inteiro
}

class OpcaoCardapio {
    nome: Texto
    categoria: CategoriaAlimento
}

class Cardapio {
    inicioVigencia: Data
    fimVigencia: Data
}

class Pagamento {
    valor: Dinheiro
    dataHoraConfirmacao: DataHora
}

class OperadoraCartao {
    nome: Texto
}

Assinante "1" -- "0..*" Assinatura : contrata
Assinante "0..*" -- "0..*" PreferenciaAlimentar : informa
Assinatura "0..*" -- "1" PlanoAssinatura : adota
Assinatura "1" -- "0..1" EnderecoEntrega : define
Assinatura "1" -- "0..1" Pedido : origina pedido inicial
Assinatura "1" -- "0..1" Pagamento : tem pagamento confirmado

Pedido "1" *-- "0..*" ItemPedido : contém
ItemPedido "0..*" -- "1" OpcaoCardapio : seleciona

Cardapio "0..*" -- "1..*" OpcaoCardapio : oferece
PlanoAssinatura "0..*" -- "1..*" OpcaoCardapio : permite
OpcaoCardapio "0..*" -- "0..*" PreferenciaAlimentar : atende

OperadoraCartao "1" -- "0..*" Pagamento : autoriza

note for Assinatura "Protocolo e previsão são opcionais durante a contratação."
note for Pedido "Pedido aprovado exige seleção válida e pagamento confirmado."
note for ItemPedido "Quantidade deve ser maior que zero."
note for OpcaoCardapio "Categoria: prato principal, acompanhamento ou sobremesa."
```

O bloco Mermaid é o fonte editável do diagrama. As notas junto às classes registram condições que complementam os atributos e as multiplicidades.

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

O **losango preenchido** junto de `Pedido` indica composição com `ItemPedido`. As **caixas de notas** contêm explicações ou restrições; elas não representam novas classes. As cores dependem do tema de visualização e não acrescentam significado à notação.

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

O protocolo e a previsão podem estar ausentes enquanto o processo está incompleto. Devem estar disponíveis na confirmação final, conforme o cenário.

### 4.5. EnderecoEntrega

Representa o destino informado para a contratação.

- **`logradouro`, `numero`, `complemento`, `bairro`, `cidade`, `uf` e `cep`:** dados que descrevem o local de entrega.

Esses campos são um detalhamento de modelagem; o enunciado exige o endereço, mas não enumera todos os seus componentes. O complemento pode não se aplicar a determinado endereço.

Cada objeto de endereço está ligado a uma assinatura. Duas contratações podem ter endereços com dados iguais sem compartilhar o mesmo objeto nesse modelo.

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

As três categorias compartilham os atributos necessários neste escopo. Como o enunciado não exige atributos ou responsabilidades distintos para cada uma, elas foram representadas por um atributo de categoria.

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

`SituacaoAssinatura`, `SituacaoPedido` e `CategoriaAlimento` indicam conjuntos de valores do domínio. O enunciado fornece **Aguardando Pagamento** e **Ativa** para a assinatura, **Aprovado** para o pedido e as três categorias de alimentos. O ciclo completo de estados não foi especificado.

---

## 5. Associações e Multiplicidades

| Associação | Leitura nos dois sentidos |
| --- | --- |
| **Assinante — Assinatura** | Um assinante pode contratar **zero ou várias assinaturas**. Cada assinatura pertence a **exatamente um assinante**. |
| **Assinante — PreferenciaAlimentar** | Um assinante pode informar **zero ou várias preferências**. Uma preferência pode ser informada por **zero ou vários assinantes**. |
| **Assinatura — PlanoAssinatura** | Cada assinatura adota **exatamente um plano**. Um plano pode ser adotado por **zero ou várias assinaturas**. |
| **Assinatura — EnderecoEntrega** | Uma assinatura pode ter **zero ou um endereço** durante o preenchimento. Cada endereço representado pertence a **exatamente uma assinatura**. |
| **Assinatura — Pedido** | Uma assinatura pode originar **zero ou um pedido inicial**. Cada pedido pertence a **exatamente uma assinatura**. |
| **Assinatura — Pagamento** | Uma assinatura pode ter **zero ou um pagamento confirmado**. Cada pagamento pertence a **exatamente uma assinatura**. |
| **Pedido — ItemPedido** | Um pedido pode conter **zero ou vários itens** durante a montagem. Cada item pertence a **exatamente um pedido**. |
| **ItemPedido — OpcaoCardapio** | Cada item seleciona **exatamente uma opção**. Uma opção pode aparecer em **zero ou vários itens de pedido**. |
| **Cardapio — OpcaoCardapio** | Um cardápio oferece **uma ou várias opções**. Uma opção pode aparecer em **zero ou vários cardápios**. |
| **PlanoAssinatura — OpcaoCardapio** | Um plano permite **uma ou várias opções**. Uma opção pode ser permitida por **zero ou vários planos**. |
| **OpcaoCardapio — PreferenciaAlimentar** | Uma opção pode atender a **zero ou várias preferências**. Uma preferência pode ser atendida por **zero ou várias opções**. |
| **OperadoraCartao — Pagamento** | Uma operadora pode autorizar **zero ou vários pagamentos**. Cada pagamento tem **exatamente uma operadora** responsável. |

**Por que existem associações opcionais?** O diagrama também representa etapas incompletas do caso de uso. Uma assinatura pode existir antes de o endereço ser preenchido ou de o pagamento ser confirmado. A aprovação acrescenta restrições: assinatura ativa exige endereço, pedido inicial com seleção válida e pagamento confirmado.

O mínimo zero nas preferências permite representar o momento anterior ao preenchimento. Ele não estabelece, sozinho, que a etapa de preferências possa ser ignorada ao concluir a contratação.

Os mínimos de uma opção por cardápio e por plano representam ofertas disponíveis para uso. Cadastros vazios em preparação não foram contemplados.

---

## 6. Composição entre Pedido e ItemPedido

A relação entre `Pedido` e `ItemPedido` usa **composição**, indicada pelo losango preenchido no lado de `Pedido`.

Um item descreve uma seleção feita em um pedido específico. Ele tem pertencimento exclusivo e não possui existência independente desse pedido. No modelo conceitual, a destruição do pedido implica a destruição dos itens que ainda o compõem; isso não define uma política de exclusão física de registros de implementação.

`OpcaoCardapio`, por outro lado, é compartilhável entre pedidos. Remover um item não remove a opção do cardápio nem os itens de outros pedidos que a selecionam.

As demais relações usam associações simples. Não foi atribuída a elas a mesma dependência de ciclo de vida dos itens.

---

## 7. Regras de Negócio e Fluxos Alternativos

### 7.1. Seleção de alimentos

A seleção deve respeitar a quantidade permitida pelo plano. Cada item precisa ter quantidade positiva, e as opções apresentadas devem considerar sua disponibilidade, o plano contratado e as preferências aplicáveis.

Disponibilidade no cardápio, permissão do plano e compatibilidade alimentar são condições diferentes. Uma opção associada a um plano não está necessariamente disponível em um cardápio vigente.

No **FA2 — Quantidade incompatível com o plano**, o sistema informa o limite e solicita o ajuste da seleção. O pedido não pode ser aprovado com uma composição incompatível.

**Ponto em aberto:** o enunciado não define como pratos principais, acompanhamentos e sobremesas se combinam para contar uma refeição. Portanto, não se pode afirmar que a soma das quantidades de todos os itens seja a quantidade de refeições do plano. O modelo registra as seleções, mas não agrupa os componentes em uma classe de refeição completa.

### 7.2. Endereço e espera pelo pagamento

Após o armazenamento do endereço, a assinatura passa para **Aguardando Pagamento**, conforme o passo 23 do fluxo principal.

O enunciado não nomeia a situação anterior da assinatura nem todas as situações intermediárias do pedido. Elas não foram inventadas no diagrama.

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

## 10. Correspondência com o Enunciado

| Parte do caso de uso | Elementos relacionados |
| --- | --- |
| Passos 1 a 4 e FA1: celular e validação | `Assinante.celular`; regra de validação descrita no caso de uso, sem classe para o código. |
| Passos 5 e 6: apresentação e escolha do plano | `PlanoAssinatura`, `Assinatura` e associação “adota”. |
| Passos 7 a 9: preferências alimentares | `PreferenciaAlimentar` e associação com `Assinante`. |
| Passos 10 a 18 e FA2: escolha dos alimentos | `Cardapio`, `OpcaoCardapio`, `Pedido`, `ItemPedido` e restrições de compatibilidade e quantidade. |
| Passo 19: composição completa do pedido | `Pedido` e seus `ItemPedido`, cada um relacionado a uma `OpcaoCardapio`. |
| Passos 20 a 22: endereço | `EnderecoEntrega` e associação com `Assinatura`. |
| Passos 23 a 28 e FA3: pagamento | `Assinatura.status`, `Pagamento` e `OperadoraCartao`. Os dados do cartão e as tentativas recusadas não são classes do modelo. |
| Passo 29: atualização das situações | `Assinatura.status` e `Pedido.status`. |
| Passos 30 a 32: protocolo e confirmação | `Assinatura.numeroProtocolo`, `previsaoPrimeiraEntrega` e informações relacionadas ao plano, ao pedido e ao endereço. |

---

## 11. Hipóteses e Pontos a Detalhar

- **Várias assinaturas por assinante:** adotou-se `0..*`, pois o enunciado não estabelece limite de contratações por pessoa.
- **Uma contratação inicial por recorte:** os limites `0..1` de pedido e pagamento não representam toda a recorrência futura do serviço.
- **Endereço por contratação:** cada objeto de endereço pertence a uma assinatura; não há uma agenda de endereços compartilhados.
- **Cardápio com vigência:** as datas foram acrescentadas para expressar disponibilidade por período. A gestão de versões do cardápio não está detalhada.
- **Compatibilidade por associações:** os vínculos entre opções, planos e preferências são decisões conceituais para representar a filtragem. A combinação de múltiplas preferências precisa de regras adicionais.
- **Condições do plano:** quantidade e periodicidade estão no plano. Histórico de alterações e personalização por assinatura exigiriam detalhamento adicional.
- **Contagem de refeições:** permanece em aberto a regra que relaciona unidades de pratos, acompanhamentos e sobremesas à quantidade de refeições contratada.
- **Estados intermediários e tentativas:** o ciclo completo de situações, os registros de recusas e as cobranças recorrentes não foram especificados.

**Base da modelagem:** enunciado do Projeto de Software do 2º semestre de 2026, cenário “Assinar Plano de Refeições”, incluindo o fluxo principal e os fluxos alternativos FA1, FA2 e FA3. As hipóteses acima distinguem as decisões de modelagem dos requisitos expressamente descritos.

---

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
