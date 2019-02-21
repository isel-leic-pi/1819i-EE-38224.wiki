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

Implementa métodos para acesso á API do football-data e retorna objetos do domínio.
* **FOCA-WEB-API**

Implementa as rotas a serem executadas pelo servidor e fornece os parâmetros necessários à camada de serviço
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

representação gráfica de cada funcionalidade da aplicação
* **ENTRY**

controlo da navegação na página, nesta componente é contruída a página a ser apresentada ao utilizador.
* **HOME** 

pagina inícial
* **COMPETITIONS**

pesquisa de competições
* **TEAMSFROMLEAGUE**

pesquisa de equipas para a competição com id especificado
* **GROUPS**

Este componente permite criar,editar e copiar grupos e inserir/remover equipas de um grupo (1)
Nesta fase do trabalho fica também sujeita a diversas restrições que impedem a insersão de equipas iguais no mesmo grupo e a existência de grupos com o mesmo nome, seja a criar, editar ou copiar.
 
* **MATCHES**

visualizar jogos das equipas de um grupo entre duas datas (1)


 

>(1)É necessário estar "logado" para visualizar