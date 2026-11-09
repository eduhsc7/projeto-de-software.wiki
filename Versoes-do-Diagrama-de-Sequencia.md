# Versões do diagrama de sequência

O cenário **Assinar Plano de Refeições** possui duas alternativas para comparação: o conjunto original em três partes e a versão revisada com o fluxo principal e FA1 a FA3 integrados em uma única imagem.

| Alternativa | Organização | Classes correspondentes |
| --- | --- | --- |
| [1. Versão original](#1-versão-original-em-três-partes) | Identificação, seleção e pagamento em três diagramas | Classes originais de 23 de outubro de 2026 |
| [2. Versão completa](#2-versão-completa-em-uma-imagem) | Fluxo principal e FA1 a FA3 na mesma imagem | Classes de projeto revisadas |

## 1. Versão original em três partes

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

## 2. Versão completa em uma imagem

Esta versão reúne toda a contratação, da identificação à confirmação, e integra **FA1 — código inválido**, **FA2 — seleção incompatível** e **FA3 — pagamento recusado** nos pontos em que ocorrem. As linhas de vida e a numeração das mensagens percorrem a mesma interação. Os fragmentos UML mostram alternativas, opções e repetições dentro do desenho.

O modelo conserva as responsabilidades revisadas: o controlador coordena; as coleções e entidades criam os objetos sob sua responsabilidade; as regras ficam nos objetos do domínio. As operações correspondem às classes de projeto atuais.

![Sequência completa de Assinar Plano de Refeições com fluxo principal e FA1 a FA3 na mesma imagem](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/10-sequencia-completa.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-sequencia/10-sequencia-completa.png)

### Classes de projeto revisadas

![Classes de projeto correspondentes à sequência completa revisada](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

[Abrir PNG em tamanho original](https://raw.githubusercontent.com/wiki/eduhsc7/projeto-de-software/assets/diagramas-projeto/diagrama-classes-projeto.png)

Os arquivos-fonte PlantUML e as versões SVG ficam em `assets/diagramas-sequencia` e `assets/diagramas-projeto` no repositório da wiki.

A apresentação revisada com [principal completo e alternativos em imagens separadas](https://github.com/eduhsc7/projeto-de-software/wiki/Cenario-Assinar-Plano-de-Refeicoes#3-diagramas-de-sequência) continua disponível junto com o cenário, o protótipo e a rastreabilidade.

[← Voltar à página inicial](https://github.com/eduhsc7/projeto-de-software/wiki)
