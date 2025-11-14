DIO Token – Implementação de Token ERC-20 em Solidity

Este projeto implementa um token compatível com o padrão ERC-20, chamado DIO Token, desenvolvido em Solidity (versão ^0.8.0).
O objetivo é demonstrar o funcionamento interno de um contrato inteligente ERC-20, incluindo controle de saldo, transferência de tokens, permissões e eventos.

- Sobre o Token

Nome: DIO Token

Símbolo: DIO

Decimais: 18

Total Supply: 10 Tokens (convertidos em wei com ether)

Distribuição Inicial: Todo o suprimento é atribuído ao endereço que faz o deploy do contrato.

- Funcionalidades Implementadas

Este contrato segue a interface padrão IERC20, oferecendo:

- Informações (Getters)

totalSupply() → Retorna a quantidade total de tokens emitidos.

balanceOf(address) → Retorna o saldo de um endereço.

allowance(owner, spender) → Retorna a quantidade de tokens autorizada para gasto por terceiros.

- Funções Principais

transfer(address, uint256)
Envia tokens do remetente para outro endereço.

approve(address, uint256)
Autoriza um endereço a gastar uma quantidade específica de tokens.

transferFrom(address, address, uint256)
Permite que um endereço autorizado transfira tokens em nome do proprietário.

- Eventos

Transfer

Approval

Esses eventos são essenciais para monitoramento em dApps, block explorers e logs on-chain.

- Como funciona internamente

O contrato utiliza:

mapping(address => uint256) para armazenar saldos.

mapping(address => mapping(address => uint256)) para controlar permissões de gasto (allowance).

Operações seguras utilizando require para validar saldos e permissões.