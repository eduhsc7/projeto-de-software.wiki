# Notas de Atualização

## Patch 2026.10.15 — Domínio da Minha Refeição

Novos conceitos chegam ao domínio da Minha Refeição: validação do celular com controle de tentativas, pagamentos com histórico e ofertas vinculadas aos cardápios. Este patch reúne as mudanças no **diagrama de classes de domínio e em sua documentação**.

### Novidades

- **`CodigoConfirmacao` entrou no modelo.** Antes, a validação do celular ficava apenas na descrição do caso de uso. Agora, cada código está ligado a um assinante e possui `valor`, `dataHoraEmissao`, `tentativasInvalidas` e `situacao`. Os estados são `PENDENTE`, `VALIDADO`, `BLOQUEADO` e `SUBSTITUIDO`.
- **`ItemCardapio` entrou em cena.** A agregação direta entre `Cardapio` e `OpcaoCardapio` deu lugar a uma estrutura explícita: cada cardápio publicado compõe **1..*** entradas, e cada entrada oferece **1** opção reutilizável. `ItemPedido` seleciona essa entrada, preservando o contexto da oferta. Uma opção aparece no máximo uma vez no mesmo cardápio.

### Ajustes de regras

- **Validação do celular — FA1.** O contador registra tentativas **inválidas**. Ao atingir três erros, o código é bloqueado; uma nova emissão começa com zero. O modelo admite no máximo um código pendente por assinante. Substituir o código ainda pendente em um reenvio é uma decisão de modelagem, declarada na documentação.
- **Pedido inicial: de `0..1` para `1`.** Cada assinatura passou a ter exatamente **1** pedido inicial, e cada pedido pertence a **1** assinatura. Para sustentar essa multiplicidade, ambos são criados juntos após a confirmação do plano. O pedido começa vazio, em `EM_MONTAGEM`; sua aprovação exige itens e uma seleção válida. A mudança não introduz pedidos recorrentes.
- **Pagamento: de `0..1` confirmação para `0..*` tentativas.** Antes, `Pagamento` representava somente o pagamento confirmado. Agora, cada solicitação possui seu próprio registro, com valor, instante da solicitação, confirmação opcional e situação `EM_ANALISE`, `AUTORIZADO` ou `RECUSADO`.
- **Novas tentativas — FA3.** Uma recusa é preservada e mantém a assinatura em `AGUARDANDO_PAGAMENTO`. Tentar novamente gera outro pagamento. O recorte inicial admite no máximo uma análise em andamento e um pagamento autorizado por assinatura. Após a autorização, não se inicia outra cobrança inicial.
- **Endereço por associação simples.** A composição baseada em uma cópia exclusiva foi retirada. Uma assinatura utiliza **0..1** endereço durante o preenchimento; um endereço pode ser utilizado por **0..*** assinaturas. O endereço é obrigatório ao aguardar pagamento e ao ativar a assinatura. A relação não presume destruição do endereço ao remover uma assinatura.
- **Condições de ativação explícitas.** Uma assinatura `ATIVA` exige endereço, pedido inicial aprovado, exatamente um pagamento autorizado, protocolo e previsão da primeira entrega. As multiplicidades gerais continuam permitindo as etapas de preenchimento.

### Melhorias de apresentação

- **Associações com leitura mais precisa.** A operadora agora **analisa** o pagamento, pois pode autorizar ou recusar. A assinatura **utiliza** um endereço. Os nomes, o sentido de leitura e as multiplicidades aparecem no desenho.
- **Enumerações identificadas.** As cinco enumerações estão marcadas com `«enumeration»`, distinguindo seus valores das classes do domínio. A legenda explica as composições e as restrições complementares.
- **Modelo e histórico em páginas próprias.** A página do diagrama apresenta somente o modelo final e sua explicação. O relato das alterações fica nestas notas, e a imagem não exibe o rótulo de revisão. PNG, SVG e fonte PlantUML continuam disponíveis na página do modelo.

### Limitações conhecidas

- **Recorrência fora deste patch:** geração de pedidos futuros, cobranças recorrentes, cancelamentos e estornos dependem de requisitos adicionais.
- **Contagem de refeições em aberto:** ainda é necessário definir como pratos, acompanhamentos e sobremesas formam uma refeição. Somar todas as unidades selecionadas não foi adotado como regra automática.
- **Endereços após a contratação:** edição e preservação histórica dos dados precisam de detalhamento se esse uso entrar no escopo.
- **Código de confirmação:** o cenário não define prazo de expiração nem quantidade fixa de dígitos; essas regras não foram presumidas.

[Consultar o Diagrama de Classes de Domínio](https://github.com/eduhsc7/projeto-de-software/wiki/Diagrama-de-Classes-de-Dom%C3%ADnio) · [Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
