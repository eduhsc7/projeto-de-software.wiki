# N1 — Análise de Domínio

## 1. Contexto
O presente trabalho tem como objetivo modelar o domínio de um sistema de assinatura semanal de frutas, legumes e verduras, a partir do cenário de caso de uso "Assinar Serviço de Feira".

A modelagem foi realizada seguindo o método de identificação de classes, associações e propriedades a partir da análise do problema.

## 2. Classes Candidatas Refinadas
As classes candidatas foram identificadas a partir da análise do cenário e posteriormente refinadas, removendo elementos redundantes, vagos ou fora do escopo do domínio.

### Lista de Classes

- Assinante
- Assinatura
- PlanoAssinatura
- CestaSemanal
- ItemCesta
- Produto
- Fruta
- Legume
- Verdura
- EnderecoEntrega
- Pagamento
- CartaoCredito
- Protocolo
- CatalogoSemanal

## 3. Dicionário de Classes

### Assinante
Cliente que contrata o serviço de assinatura semanal.

### Assinatura
Representa a contratação do serviço pelo assinante.

### PlanoAssinatura
Define os tipos de planos disponíveis no sistema.

### CestaSemanal
Cesta de produtos montada para a semana.

### ItemCesta
Item individual da cesta, contendo produto e quantidade.

### Produto
Item disponível para compor a cesta.

### Fruta
Tipo de produto da categoria fruta.

### Legume
Tipo de produto da categoria legume.

### Verdura
Tipo de produto da categoria verdura.

### EnderecoEntrega
Endereço onde a cesta será entregue.

### Pagamento
Representa o pagamento da assinatura.

### CartaoCredito
Dados do cartão utilizados no pagamento.

### Protocolo
Identificador gerado ao final da assinatura.

### CatalogoSemanal
Conjunto de produtos disponíveis na semana.

## 4. Diagrama de Classes de Domínio


[Diagrama de Classes de Domínio Link](https://www.plantuml.com/plantuml/uml/XLB1RjGm4BtxAqOvLjggN7D0hPOYLU9GiHBtQJmD8nnF68yvjF19V0K_HjO9E0bQSRBrvitpcpU-JOPgUGWkqBE12IZtdmqyAtN64fsn1O9tZBtYWE09ZW5JeWH-WcNuzJEom05Ed8ncmbrA7D6o8fmcA69mBdtXEE8a0Tsv_SvC-IaRFNGIJ_n2SEDSgIpTqGXU7K178GTKzsDRBkAl5NqC66LJ0eWoq7ICf2oUE_RegNOSAHakzjPA3qP3gHMDhncZxJeVLNms-Vj6hRpNR1jR7wZF0wsHJwH-v_q-UbBgv3wQKZ-_gndFwbEpIabXNBsFFGuK5mVVC8XEPpAqd5RpeHhAKSdppAngKyk_8vbq4ZR4bPHXa5vgMW2ft3_ICod5Zl7CdiS_7Bw__PEHMmBOO4i4Mz3LjJTlcga6pStrzLMptdSBIXZu1Lq55tOvzf-WXMnycR_z0YtqfEZMM25T5NAnKhz62vr4ey5LgBcgFkQPYjzpFeT4SCd3VlajZ99IvWlqkll5RmKgQxlx_yPGbxzexlPTkIM5EftdD4hafrdStLBqUGY_0G00)

[Imagem Diagrama de Classes de Domínio]<img width="1075" height="753" alt="Captura de tela 2026-03-29 182806" src="https://github.com/user-attachments/assets/3fd256df-8d02-467d-99ae-b52ef8d561e9" />


