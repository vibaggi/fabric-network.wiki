### Não usar o start.sh

O `./start.sh` é usado para subir uma rede pela primeira vez. Caso modifique seu chaincode e execute novamente o `./start.sh` ele irá reiniciar a rede (destruindo os containers e subindo-os novamente). Em outras palavras, todos os dados gravados no blockchain será destruido.

## Usando o updateChain.sh

O sheellscript `./updateChain.sh 1.1` irá copiar os arquivos da pasta chaincode e fará update do container cliFabric. Em seguida irá instalar a nova versão e fará um upgrade do chaincode. Em seguida será feito um invoke e o novo chaincode estará rodando no peer.

Observe que o 1.1 em `./updateChain.sh 1.1` é o numero da versão do chaincode que deve-se ser definido. O controle da versão devera ser feita por sí mesmo. Não poderá usar uma versão já criada. A versão 0 é a inicial criada pelo `./start.sh` 
