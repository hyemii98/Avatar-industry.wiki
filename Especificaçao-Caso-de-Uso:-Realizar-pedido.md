# Caso de Uso: Realizar pedido
* Nome: André Franco Raineri
* TIA: 32163681

## Realizar pedido

* Atores principal: Cliente
* Atores secundário: Prestador de serviço
* Nome: Realizar pedido
* Descrição: Cliente envia um pedido para o Prestador de serviço
* Complexidade: Baixa
* Regras de negócio: Não possui
* Pré-condições: Cadastro do cliente na plataforma, cadastro do serviço, selecionar serviço
* Pós-condições: o pedido foi confirmado
* Ponto de inclusão: Nenhum
* Ponto de extensão: Pesquisar por prestadores de serviço

## Fluxo Principal
1. O Atores Principal escolhe a opção de Realizar pedido.
2. O sistema pede a confirmação do pedido.
3. O Atores Principal confirma o pedido.
4. O sistema informa o Prestador de serviço.
5. O Atores Secundário aceita o pedido.
6. O sistema informa a confirmação ao Atores Principal
7. O sistema retorna para o pesquisar produto.
## Fluxo alternativo1
31. O Atores Principal nega o pedido.
32. O sistema retorna para o pesquisar produto.
## Fluxo alternativo2
51. O Atores Secundário nega o pedido.
52. O sistema informa a negaça ao Atores Principal
53. O sistema retorna para o pesquisar produto.