Este projecto esta dividido em duas partes, Front-End e Back-End

## BACK-END:

* **FOCA-SERVER**

Esta componente é responsável por iniciar o servidor e por iniciar as dependências para os outros módulos.
Este servidor utiliza um servidor web baseado em endpoints.
* **foca-services** -> Implementação dos serviços disponíveis pela aplicação
* **foca-db** -> metodos de ligação a base de dados
* **football-data** -> metodos de pesquisa na web api
* **foca-web-api** -> criação as rotas a serem executadas pelo servidor
* **auth.js** -> implementação dos comandos de signup, login e logout
* **auth-web-api**-> criação de rotas para comandos de signup, login e logout

##  Front-End:
* **img**
 pasta com imagens a ser usadas na aplicação

* **js**
pasta de controlo entre input do utilizador e resposta por parte da aplicação

* **entry**
controlo da navegação na pagina
* **home** 
pagina principal 
* **competitions**
pesquisa de competições
* **teamsFromLeague**
pesquisa de competições por id
* **groups**
criar/editar grupos e inserir/remover equipas de um grupo (1) 
* **matches**
visualizar jogos das equipas de um grupo entre duas datas (1)

* **views**
representação grafica de cada funcionalidade da aplicação
 

>(1)É necessário estar "logado" para visualizar