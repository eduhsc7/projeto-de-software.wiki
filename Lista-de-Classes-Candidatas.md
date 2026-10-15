# Classes Candidatas

## Identificação dos conceitos

Os substantivos do cenário orientam a identificação de classes candidatas. Um candidato pode corresponder a uma classe, um atributo, uma categoria ou um conceito fora do escopo.

- Assinante
- PlanoAssinatura
- Assinatura
- PreferenciaAlimentar
- EnderecoEntrega
- Cardapio
- Pedido
- PratoPrincipal
- Acompanhamento
- Sobremesa
- Pagamento
- CartaoCredito
- OperadoraCartaoCredito
- CodigoConfirmacao
- Protocolo

## Representação no modelo de domínio

| Conceito | Representação |
| --- | --- |
| Assinante, PlanoAssinatura, Assinatura, PreferenciaAlimentar, EnderecoEntrega, Cardapio, Pedido, Pagamento e CodigoConfirmacao | Classes com responsabilidades, atributos e relações próprias. |
| PratoPrincipal, Acompanhamento e Sobremesa | Valores de `CategoriaAlimento` em `OpcaoCardapio`. |
| OperadoraCartaoCredito | Classe `OperadoraCartao`. |
| Protocolo | Atributo `Assinatura.numeroProtocolo`. |
| CartaoCredito | Dados utilizados na solicitação à operadora; o gerenciamento de cartões está fora do escopo. |
| Seleção de uma opção em um pedido, com quantidade | Classe `ItemPedido`, parte exclusiva do pedido. |
| Oferta de uma opção em um cardápio específico | Classe `ItemCardapio`, parte exclusiva do cardápio, ligada à opção reutilizável. |

`CodigoConfirmacao` controla o código emitido e suas tentativas inválidas. `Pagamento` representa cada solicitação, incluindo autorizações e recusas. As quantidades pertencem aos itens do pedido, enquanto a opção pertence ao catálogo de alimentos.

[Consultar o Diagrama de Classes de Domínio](https://github.com/eduhsc7/projeto-de-software/wiki/Diagrama-de-Classes-de-Dom%C3%ADnio) · [Página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
