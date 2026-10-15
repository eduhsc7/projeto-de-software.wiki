# Diagramas de Sequência

## Minha Refeição — Assinar Plano de Refeições

Estes diagramas representam as **interações conceituais do cenário de contratação**, em três partes consecutivas: validação do celular, seleção e endereço, pagamento e confirmação. Os estados, vínculos e restrições correspondem ao [Diagrama de Classes de Domínio](https://github.com/eduhsc7/projeto-de-software/wiki/Diagrama-de-Classes-de-Dom%C3%ADnio).

As mensagens descrevem responsabilidades do cenário. Telas, `AssinaturaController` e `ServicoSMS` são participantes de colaboração desta visão; as entidades representam os conceitos do negócio. Essa escolha de nível não afirma que as mensagens sejam métodos já implementados em Java. O [storyboard](https://github.com/eduhsc7/projeto-de-software/wiki/Prot%C3%B3tipo-%E2%80%90-Diagrama-de-Telas) apresenta as telas do caminho feliz; os fragmentos de alternativa e repetição também mostram os fluxos FA1, FA2 e FA3.

## 1. Identificação e validação do celular

O usuário informa o celular e solicita um código. Cada emissão cria um `CodigoConfirmacao` ligado ao assinante, em `PENDENTE` e com zero tentativas inválidas. Um código correto libera a escolha do plano.

No **FA1**, cada erro incrementa o contador. O terceiro erro bloqueia aquele código e exige uma nova emissão, com seu próprio contador. Solicitar reenvio enquanto o código está pendente coloca o anterior em `SUBSTITUIDO`. Há no máximo um código pendente por assinante; códigos bloqueados ou substituídos não são reativados.

![Diagrama de sequência: identificação e validação do celular](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

## 2. Seleção de plano, alimentos e endereço

Após a validação do celular, a confirmação do plano cria conjuntamente a `Assinatura` em `EM_PREENCHIMENTO` e seu `Pedido` inicial em `EM_MONTAGEM`. A assinatura tem exatamente um pedido inicial, mesmo enquanto ele está vazio.

O assinante informa preferências e escolhe entradas de um cardápio vigente, organizadas em pratos principais, acompanhamentos e sobremesas. Cada `ItemCardapio` oferece uma `OpcaoCardapio`; cada `ItemPedido` seleciona uma entrada e registra sua quantidade positiva. A seleção deve ser não vazia, compatível com o plano e com as preferências.

No **FA2**, uma seleção incompatível exige ajuste. Ao mudar a seleção, os itens do pedido são sincronizados: entradas desmarcadas são removidas, e as selecionadas são criadas ou têm sua quantidade atualizada. A mesma entrada aparece em um único item, com quantidade consolidada. A regra de composição de uma refeição depende do enunciado; não se soma automaticamente prato, acompanhamento e sobremesa como refeições independentes.

Depois da confirmação do resumo, são registrados o endereço e a previsão da primeira entrega. O endereço é associado à assinatura, que passa a `AGUARDANDO_PAGAMENTO`; o pedido permanece `EM_MONTAGEM` até a autorização do pagamento.

![Diagrama de sequência: seleção de plano, alimentos e endereço](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

## 3. Pagamento e confirmação da assinatura

Com a assinatura em `AGUARDANDO_PAGAMENTO`, cada solicitação cria um `Pagamento` em `EM_ANALISE`, com o valor contratado e a data da solicitação, ligado à assinatura e à operadora responsável.

No **FA3**, uma recusa fica registrada como `RECUSADO`. A assinatura continua aguardando pagamento e o pedido continua em montagem. O usuário pode tentar novamente, usar outro cartão ou encerrar o fluxo. Uma nova tentativa cria outro pagamento e preserva as recusas anteriores.

Em caso de autorização, são preenchidos a situação `AUTORIZADO` e o instante da confirmação. O pedido passa a `APROVADO`; o protocolo é registrado e a assinatura passa a `ATIVA`. A confirmação apresenta plano, itens e quantidades, periodicidade, endereço, previsão da primeira entrega e protocolo.

Há no máximo um pagamento em análise e um autorizado por assinatura neste recorte inicial. A autorização encerra a cobrança inicial. A assinatura e seu pedido já existem quando o pagamento é solicitado.

![Diagrama de sequência: pagamento e confirmação da assinatura](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

## Como ler os diagramas

- Cada linha de vida representa um participante ou um objeto do cenário. As entidades são identificadas por papel e classe.
- Setas contínuas representam solicitações; setas tracejadas representam respostas. O envio de SMS é representado por uma mensagem assíncrona.
- `alt` apresenta alternativas, `loop` indica repetição, `opt` mostra um caminho opcional e `ref` referencia outra parte da interação.
- `«create»` indica a criação de uma instância. Nos laços de emissão de código e tentativa de pagamento, cada iteração cria um objeto distinto.
- As notas registram precondições, resultados e restrições. Telas agrupadas em uma linha de vida correspondem às etapas da mesma fase do storyboard.

| Parte | Condição de entrada | Resultado para continuar |
| --- | --- | --- |
| Validação | Celular informado. | Código validado; plano ainda não contratado. |
| Seleção | Celular validado. | Assinatura aguardando pagamento, com pedido inicial, seleção válida, endereço e previsão. |
| Pagamento | Contratação pronta para cobrança. | Assinatura ativa e pedido aprovado após autorização; em caso de desistência após recusa, contratação sem ativação. |

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
