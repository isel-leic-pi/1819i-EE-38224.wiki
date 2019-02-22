### De forma a ser possível executar esta aplicação, estes são os passos necessários a serem realizados:

- instalar ElasticSearch ( garantir que o serviço se encontra ligado)
- instalar NodeJs (versão 6.1.0 preferêncialmente)
- instalar git e fazer **clone** de https://github.com/isel-leic-pi/1819i-EE-38224.git
### Na pasta *Projeto* executar os seguintes comandos:
- ```npm install```
- ```node foca-server```

 (caso falte algum módulo, será apresentado na consola e terá que fazer npm install <nome do módulo>)

### Para testar as funcionalidades:
 1) iniciar o servidor com o seguinte comando **node foca-server** na linha de comandos dentro da pasta Projeto e:
 - no browser, visite a página http://localhost:3000

ou
 - no postman, selecionar o ficheiro **FOCA_SERVICES.postman_collection** e executar os testes com 300ms delay.
