## Configuração da rede

Esse é um exemplo de rede simples blockchain, composta somente por:
* 1 Peer
* 1 Orderer
* 1 CA

Há tbm um único arquivo chaincode.js com 3 transações.
Criação de um asset Lote. Transferencia de um asset Lote. E query de um asset Lote.

## Iniciar a rede

Tenha certeza que instalou todas as dependencias do Hyperledger Fabric:
https://hyperledger-fabric.readthedocs.io/en/latest/install.html

Execute o comando:
`./start.sh 'escolhaUmNomeParaOChaincode'` 