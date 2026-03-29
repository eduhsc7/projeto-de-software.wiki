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
## 5. Fluxo Principal (Protótipo)

