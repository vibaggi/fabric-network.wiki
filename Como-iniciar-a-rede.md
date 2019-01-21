## Configuração da rede

Esse é um exemplo de rede simples blockchain, composta somente por:
* 1 Peer
* 1 Orderer
* 1 CA

Há tbm um único arquivo chaincode.js com 3 transações.
Criação de um asset Lote. Transferencia de um asset Lote. E query de um asset Lote.

Não é necessário alterar qualquer arquivo.

## Iniciar a rede

Tenha certeza que instalou todas as dependencias do Hyperledger Fabric:
https://hyperledger-fabric.readthedocs.io/en/latest/install.html

Execute o comando:
`./start.sh` 

### Testar a rede

Se não houver problemas de instalação, podemos testar a rede com a pasta rest-api.
vá até a pasta e execute no shell: `npm install`
Em seguida iniciar o `npm start`.

Será iniciado um servidor no localhost:3000 por padrão. O rest-api foi projetado para o chaincode existente. Caso modifique o chaincode deverá criar/alterar a rest-api.
Você pode usar o postman para fazer a chamada para o rest-api.

