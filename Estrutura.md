Este projecto esta dividido em duas partes, Front-End e Back-End

## BACK-END:

* **FOCA-SERVER**

Esta componente é responsável por iniciar o servidor e por iniciar as dependências para os outros módulos.
Este servidor utiliza um servidor web baseado em endpoints.
* **FOCA-SERVICES**

o foca-services é responsável por coordenar os acessos ás camadas de dados e implementar a lógica de negócio.
* **FOCA-DB**

embora este módulo seja somente responsável pela implementação dos métodos para acesso à base de dados e por retorno dos objetos do domínio , esta implementação contém alguma lógica de negócio erradamente.
* **FOOTBALL-DATA**

metodos de pesquisa na web api
* **FOCA-WEB-API**

criação as rotas a serem executadas pelo servidor
* **AUTH.JS**

implementação dos comandos de signup, login e logout
* **AUTH-WEB-API**

criação de rotas para comandos de signup, login e logout

##  FRONT-END:

A componente de front-end está localizada na pasta **app** e contém as seguintes sub-categorias:
1) **IMG**

 pasta com imagens a ser usadas na aplicação

2) **JS**

pasta de controlo entre input do utilizador e resposta por parte da aplicação
3) **VIEWS**

representação grafica de cada funcionalidade da aplicação
* **ENTRY**

controlo da navegação na pagina
* **HOME** 

pagina principal 
* **COMPETITIONS**

pesquisa de competições
* **TEAMSFROMLEAGUE**

pesquisa de competições por id
* **GROUPS**

criar/editar grupos e inserir/remover equipas de um grupo (1) 
* **MATCHES**

visualizar jogos das equipas de um grupo entre duas datas (1)


 

>(1)É necessário estar "logado" para visualizar