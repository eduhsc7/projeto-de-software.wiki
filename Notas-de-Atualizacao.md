# Notas de Atualização

## Patch 2026.11.15 — Entrega 4: Implementação em Java e Persistência CSV

Tradução completa do **Diagrama de Sequência Completo (`10-sequencia-completa.png`)** e do **Diagrama de Classes de Projeto (`diagrama-classes-projeto.png`)** em uma implementação prática em **Java** para o cenário **Assinar Plano de Refeições**.

- **Correspondência 1 para 1 com os modelos UML:** implementação integral dos pacotes `boundary` (`TelaIdentificacao`, `TelaContratacao`, `TelaPagamento`), `controller` (`AssinaturaController`), `collection` (`Assinantes`, `Assinaturas`, `Planos`, `PreferenciasAlimentares`, `Cardapios`, `EnderecosEntrega`), `service` (`ProcessadorSMS`, `ProcessadorProtocolo`, `OperadoraCartao`) e `entity` (todas as entidades, tipos de dados e enumerações).
- **Fluxo Principal e Fluxos Alternativos (FA1, FA2 e FA3):** realização das 15 telas no terminal do VS Code, incluindo bloqueio na 3ª tentativa inválida e substituição de código pendente em **FA1**, validação de vigência/permissão/compatibilidade/limite de pratos principais e ajuste de itens no resumo em **FA2**, e registro de tentativa recusada e repetição de pagamento em **FA3**.
- **Persistência em arquivos CSV:** gravação e leitura automática na pasta `dados/` (`assinantes.csv`, `codigos_confirmacao.csv`, `planos.csv`, `preferencias_alimentares.csv`, `cardapios.csv`, `itens_cardapio.csv`, `enderecos_entrega.csv`, `assinaturas.csv`, `pedidos.csv`, `itens_pedido.csv`, `entregas.csv` e `pagamentos.csv`).
- **Documentação na Wiki, Repositório e Vídeo Explicativo:** publicação da página [Implementação em Java](https://github.com/eduhsc7/projeto-de-software/wiki/Implementacao-em-Java), `README.md` com instruções de execução no VS Code e [Vídeo Explicativo no YouTube](https://youtu.be/xIyOvPayKi8).

---

## Patch 2026.11.09.2 — Versão completa como apresentação principal

A sequência completa de **Assinar Plano de Refeições**, com o fluxo principal e FA1 a FA3 na mesma imagem, passa a ser a apresentação principal da wiki.

- **Versão principal:** a página do cenário, a página de diagramas e a navegação inicial destacam `10-sequencia-completa.png`, acompanhada das classes de projeto revisadas e da rastreabilidade.
- **Alternativa preservada:** a versão original em três partes e suas classes de projeto continuam disponíveis em [Alternativa original](https://github.com/eduhsc7/projeto-de-software/wiki/Versoes-do-Diagrama-de-Sequencia#alternativa-original).
- **Ordem de apresentação:** a página de versões mostra primeiro a sequência completa e depois a alternativa original. Os links anteriores continuam válidos, e a apresentação em duas imagens fica disponível para consulta.

---

## Patch 2026.11.09.1 — Alternativa original e sequência integral

A página [Versões do diagrama de sequência](https://github.com/eduhsc7/projeto-de-software/wiki/Versoes-do-Diagrama-de-Sequencia) reúne duas opções de visualização do cenário **Assinar Plano de Refeições**.

- **Versão original preservada:** os três diagramas de identificação, seleção e pagamento mantêm o estado do commit `7f1d6a6`, de 23 de outubro de 2026. As classes de projeto originais acompanham esse conjunto como referência histórica.
- **Versão completa em uma imagem:** `10-sequencia-completa.png` integra o fluxo principal e FA1 a FA3, com linhas de vida contínuas, numeração das mensagens e fragmentos UML no mesmo desenho. Ela usa as responsabilidades e classes de projeto revisadas.
- **Navegação:** a página inicial, a página de diagramas e o cenário apontam para a comparação. A apresentação com principal completo e alternativos em duas imagens continua disponível.
- **Fontes editáveis:** os arquivos PlantUML e SVG acompanham as imagens nos diretórios de recursos da wiki.

---

## Patch 2026.11.09 — Fluxo principal completo e responsabilidades de projeto

O cenário **Assinar Plano de Refeições** passa a apresentar o fluxo principal completo em um único diagrama de sequência e os fluxos alternativos juntos em outro. A visão de toda a contratação, da identificação à confirmação, é preservada sem divisão em diagramas por etapa.

- **Fluxo principal contínuo:** `08-sequencia-principal.png` reúne a contratação bem-sucedida, cobrindo as 15 telas do protótipo. Os estímulos do ator deixam claro o objetivo de negócio de cada interação.
- **Alternativos reunidos:** `09-sequencia-alternativos.png` contém FA1, FA2 e FA3, com código inválido e bloqueio, ajuste da seleção e recusa de pagamento. Seus pontos de entrada e retorno se relacionam ao principal.
- **Criação distribuída:** o controlador coordena as solicitações, e a criação fica nas coleções e nos objetos responsáveis. As coleções passam a se chamar `Assinantes`, `Assinaturas`, `Planos`, `PreferenciasAlimentares`, `Cardapios` e `EnderecosEntrega`; o processamento de SMS e protocolo fica com `ProcessadorSMS` e `ProcessadorProtocolo`.
- **Primeira entrega explícita:** `Entrega` registra endereço e previsão da primeira entrega. `Assinatura.primeiraEntrega` tem multiplicidade `0..1`; `/endereco` e `/previsaoPrimeiraEntrega` são derivados desse vínculo. O cenário não introduz entregas recorrentes. `OpcaoCardapio` continua representando o produto oferecido.
- **Estados e dados completos:** o principal ilustra o cadastro de um novo assinante; um cadastro existente é reutilizado. A confirmação da seleção é guardada no pedido e precisa ser refeita após um ajuste válido; a vigência da oferta é verificada pelo cardápio. `ConfirmacaoContratacao` leva à tela todos os dados apresentados após a autorização.
- **Consistência entre visões:** participantes, mensagens, métodos e relacionamentos do diagrama de classes acompanham as responsabilidades das sequências. A rastreabilidade passa a distinguir fluxo principal e alternativos.
- **Navegação da wiki:** a página do cenário, a página inicial e a página `Diagramas-de-Sequencia` apontam para os dois diagramas atuais. A URL dessa página e as âncoras `#3-diagramas-de-sequência` e `#3-diagrama-de-sequência` continuam válidas.

[Consultar os diagramas de sequência](https://github.com/eduhsc7/projeto-de-software/wiki/Cenario-Assinar-Plano-de-Refeicoes#3-diagrama-de-sequência).

---

## Patch 2026.10.23 — Entrega 3: projeto

Adequação ao checklist de autoavaliação da Entrega 3 (diagramas de sequência e de classes de projeto).

- **Nova seção do cenário:** a página [Cenário de uso: Assinar Plano de Refeições](https://github.com/eduhsc7/projeto-de-software/wiki/Cenario-Assinar-Plano-de-Refeicoes) reúne cenário (fluxo principal e FA1 a FA3), protótipo, sequências, diagrama de classes de projeto e rastreabilidade.
- **Sequências em nível de projeto:** as mensagens passaram a ser operações com parâmetros, tipos e retornos. Entraram coleções (`RepositorioAssinantes`, `RepositorioAssinaturas`, `Catalogo`) e serviços (`ServicoSMS`, `GeradorProtocolo`); o controlador coordena e as entidades executam as regras.
- **Diagrama de classes de projeto:** novo, com operações, visibilidade, navegabilidade, composições, agregações e dependências derivadas das sequências.
- **Quantidade de refeições:** decisão de modelagem — uma refeição corresponde a uma unidade de prato principal. `Pedido.calcularTotalRefeicoes` e `PlanoAssinatura.permiteQuantidade` verificam o limite do plano (FA2). Substitui a limitação "contagem de refeições em aberto" dos patches anteriores.
- **Validação do código:** a regra das três tentativas foi transferida para `CodigoConfirmacao.validar`, que devolve a situação do código.

---

## Patch 2026.10.15.1 — Diagramas em sincronia

A jornada de contratação passa a usar as mesmas regras em todas as suas visões. Este patch abrange os diagramas da wiki, o storyboard, sua apresentação e os textos de apoio.

### Ajustes de regras

- **Sequências no nível do cenário.** Os três diagramas deixam de retratar o comportamento da implementação Java de outubro e passam a representar interações conceituais coerentes com o domínio. A página identifica esse nível; o código da aplicação não foi alterado.
- **Validação do celular — FA1.** Saída na primeira falha substituída por controle de três erros por código, bloqueio, reenvio, substituição do código pendente e emissão de uma nova instância com contador próprio.
- **Assinatura e pedido no momento certo.** Ambos são criados na confirmação do plano, antes do pagamento, em `EM_PREENCHIMENTO` e `EM_MONTAGEM`.
- **Seleção com contexto — FA2.** Entram preferências, vigência do cardápio, `ItemCardapio`, opções permitidas pelo plano, quantidades positivas e seleção não vazia. O resumo pode ser ajustado; itens desmarcados são removidos e quantidades da mesma entrada são consolidadas.
- **Endereço e previsão.** A sequência associa o endereço e registra a previsão da primeira entrega antes de colocar a assinatura em `AGUARDANDO_PAGAMENTO`.
- **Pagamento com novas tentativas — FA3.** Cada solicitação gera um `Pagamento` próprio, analisado pela operadora. Recusas são preservadas e permitem nova tentativa ou desistência. A autorização aprova o pedido, ativa a assinatura e permite apresentar protocolo e previsão.

### Correções no storyboard

- **Navegação conectada:** a seta entre “06 Acompanhamentos” e “07 Sobremesas” alcança a etapa seguinte.
- **Pratos sem contagem ambígua:** “3 de 5 refeições selecionadas” dá lugar a “3 opções de pratos selecionadas”. A regra de composição de uma refeição continua dependendo do enunciado.
- **Tela 12 recuperada:** “Aguardando pagamento” usa seu quadro próprio, com endereço armazenado, status e botão “Ir para pagamento”. A tela 13 mantém o formulário de cartão.
- **PowerPoint em conjunto:** a apresentação disponível na wiki contém as mesmas correções de seta e texto. Seus oito slides, a sequência das quinze telas e o estilo original foram preservados.
- **Explicações das telas:** a confirmação do plano explicita a criação de assinatura e pedido; a autorização descreve o registro da tentativa. A página aponta para os fluxos alternativos nas sequências.

### Interface e documentação

- **Uma opção por imagem:** abaixo dos diagramas e telas fica somente **“Abrir PNG em tamanho original”**. Os links de SVG e fonte foram retirados da página do domínio. Os arquivos editáveis permanecem como recursos de manutenção da wiki.
- **Formato preservado:** continuam os três PNGs de sequência, com a mesma divisão de fases, numeração, cores, linhas de vida e fragmentos UML. O texto das mensagens foi distribuído para melhorar a leitura.
- **Classes candidatas contextualizadas:** a lista de conceitos foi preservada e recebeu uma correspondência com classes, atributos, categorias e conceitos fora do escopo do domínio.
- **Navegação da wiki:** o link de classes candidatas foi preenchido, o título “Diagramas UML” acompanha o nível das sequências e a seção do repositório ganhou seu destino. O item de vídeo foi mantido como texto, sem link vazio.
- **Histórico em seu lugar:** as páginas dos diagramas apresentam o modelo e sua explicação; o relato desta sincronização fica nestas notas.

### Limitações conhecidas

- A implementação Java precisa de trabalho próprio para realizar todas as interações conceituais. Este patch não modifica nem testa o código da aplicação.
- As telas mostram o caminho feliz. Reenvio de código, ajustes de seleção e recusas são tratados pelos fragmentos alternativos das sequências.
- Recorrência, prazo e tamanho do código e composição exata de uma refeição dependem de requisitos específicos; não foram inventadas regras para esses pontos.

---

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
- **Modelo e histórico em páginas próprias.** A página do diagrama apresenta somente o modelo final e sua explicação. O relato das alterações fica nestas notas, e a imagem não exibe o rótulo de revisão. Naquela publicação, a página oferecia PNG, SVG e fonte PlantUML; a opção de visualização foi simplificada no patch 2026.10.15.1.

### Limitações conhecidas

- **Recorrência fora deste patch:** geração de pedidos futuros, cobranças recorrentes, cancelamentos e estornos dependem de requisitos adicionais.
- **Contagem de refeições em aberto:** ainda é necessário definir como pratos, acompanhamentos e sobremesas formam uma refeição. Somar todas as unidades selecionadas não foi adotado como regra automática.
- **Endereços após a contratação:** edição e preservação histórica dos dados precisam de detalhamento se esse uso entrar no escopo.
- **Código de confirmação:** o cenário não define prazo de expiração nem quantidade fixa de dígitos; essas regras não foram presumidas.

[Consultar o Diagrama de Classes de Domínio](https://github.com/eduhsc7/projeto-de-software/wiki/Diagrama-de-Classes-de-Dom%C3%ADnio) · [Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
