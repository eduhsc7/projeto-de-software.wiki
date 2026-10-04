# Diagramas de Sequência

## Minha Refeição — implementação Java

Estes diagramas mostram as interações da **implementação Java de console** no [commit `a5fbcef`](https://github.com/eduhsc7/projeto-de-software/tree/a5fbcefcad48769ef09a8d7d6dc324141eae1004), analisada em **04/10/2026**. O fluxo está dividido em três partes consecutivas para facilitar a leitura.

As chamadas correspondem às classes e operações existentes no código. A implementação ainda não realiza todas as regras descritas no [modelo de domínio](https://github.com/eduhsc7/projeto-de-software/wiki/Diagrama-de-Classes-de-Dom%C3%ADnio) e no [protótipo](https://github.com/eduhsc7/projeto-de-software/wiki/Prot%C3%B3tipo-%E2%80%90-Diagrama-de-Telas): os serviços de SMS e pagamento são simulações locais.

## 1. Identificação e validação do celular

O usuário informa o celular e o código. `Main` coordena as telas, o controlador e o serviço de SMS. Um código válido permite seguir para a seleção; um código inválido encerra a execução na primeira tentativa, conforme o código atual.

![Diagrama de sequência: identificação e validação do celular](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

## 2. Seleção de plano, produtos e endereço

Após a validação, o sistema apresenta os planos e produtos, recebe a seleção e obtém o endereço de entrega. As informações são mantidas em memória; a assinatura ainda não foi criada.

IDs numéricos de plano inexistentes fazem a solicitação se repetir. Na seleção de produtos, IDs inexistentes são ignorados e IDs repetidos repetem o produto na lista. A lista de planos é exibida antes do laço de leitura do ID. Ainda não há validação de limites de refeições nem preferências alimentares nesta implementação.

![Diagrama de sequência: seleção de plano, produtos e endereço](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

## 3. Pagamento e confirmação da assinatura

O sistema recebe os dados de pagamento e executa a validação simulada. Em caso de aprovação, cria os objetos de assinante e assinatura, gera o protocolo, tenta salvar os dados em CSV e apresenta a confirmação. Em caso de recusa, encerra o fluxo sem criar a assinatura.

O repositório captura `IOException` e apenas imprime a mensagem de erro. Por isso, **a confirmação pode aparecer mesmo quando a gravação do CSV falha**. O diagrama preserva esse comportamento existente.

![Diagrama de sequência: pagamento e confirmação da assinatura](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

## Convenções e verificação

- Cada linha de vida representa um participante; `Main` representa o contexto de sua operação estática `main`.
- Setas contínuas representam chamadas; setas tracejadas representam respostas.
- `alt` indica alternativas, `loop` indica repetição e `ref` conecta as partes do cenário.
- As notas distinguem regras implementadas, simulações e limitações do código.
- Diagramas produzidos em PlantUML, renderizados localmente e conferidos por análise estática dos fontes e inspeção visual. Não representam resultados de testes de execução.

---

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
