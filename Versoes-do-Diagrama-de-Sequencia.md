# Versões do diagrama de sequência

A **versão principal** do cenário **Assinar Plano de Refeições** reúne o fluxo principal e FA1 a FA3 em uma única imagem. A versão original em três partes permanece disponível como alternativa histórica.

| Versão | Organização | Classes correspondentes |
| --- | --- | --- |
| [Versão principal completa](#versão-principal-completa) | Fluxo principal e FA1 a FA3 na mesma imagem | Classes de projeto revisadas |
| [Alternativa original](#alternativa-original) | Identificação, seleção e pagamento em três diagramas | Classes originais de 23 de outubro de 2026 |

<a id="2-versão-completa-em-uma-imagem"></a>

## Versão principal completa

Esta versão reúne toda a contratação, da identificação à confirmação, e integra **FA1 — código inválido**, **FA2 — seleção incompatível** e **FA3 — pagamento recusado** nos pontos em que ocorrem. As linhas de vida e a numeração das mensagens percorrem a mesma interação. Os fragmentos UML mostram alternativas, opções e repetições dentro do desenho.

O modelo conserva as responsabilidades revisadas: o controlador coordena; as coleções e entidades criam os objetos sob sua responsabilidade; as regras ficam nos objetos do domínio. As operações correspondem às classes de projeto atuais.

![Sequência completa de Assinar Plano de Refeições com fluxo principal e FA1 a FA3 na mesma imagem](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/10-sequencia-completa.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/10-sequencia-completa.png)

### Classes de projeto revisadas

![Classes de projeto correspondentes à sequência completa revisada](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

<a id="1-versão-original-em-três-partes"></a>

## Alternativa original

Este conjunto preserva o estado de **23 de outubro de 2026**, anterior à revisão de responsabilidades, no commit `7f1d6a6`. Ele serve como referência histórica, com os nomes, mensagens e decisões de projeto daquela versão. Para conferir suas operações, use as classes originais apresentadas abaixo; as classes revisadas pertencem à versão completa.

### Identificação e validação do celular

![Sequência original 1: identificação e validação do celular](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/05-sequencia-validacao.png)

### Plano, preferências, seleção e endereço

![Sequência original 2: plano, preferências, seleção e endereço](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/06-sequencia-selecao.png)

### Pagamento e confirmação

![Sequência original 3: pagamento e confirmação](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/07-sequencia-pagamento.png)

### Classes de projeto originais

![Classes de projeto da versão original de 23 de outubro de 2026](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto-original.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto-original.png)

Os arquivos-fonte PlantUML e as versões SVG ficam em `assets/diagramas-sequencia` e `assets/diagramas-projeto` no repositório da wiki.

### Apresentação anterior em duas imagens

Para consulta, permanecem disponíveis os arquivos da apresentação revisada anterior: [fluxo principal completo](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/08-sequencia-principal.png) e [fluxos alternativos FA1 a FA3](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/09-sequencia-alternativos.png).

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
