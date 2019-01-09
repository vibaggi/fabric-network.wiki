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
`./start.sh chainv1` 

### Testar a rede

Se não houver problemas de instalação, podemos testar a rede com a pasta Application.
vá até a paste e execute no shell: `npm install`
Após a instalação já podemos executar os arquivos node.

Primeiro é necessário criar um adm
`node enrollAdm.js`

Depois crie um usuário
`node registerUser.js`

Para inserir um asset:
`node issue.js`

Para fazer um trade de um asset:
`node tradeLote.js`

Para fazer uma consulta:
`node query.js`

Perceba que todos os arquivos são estáticos. Para alterar os dados de um asset que queira inserir, por exemplo, você deve inserir manualmente no código.
