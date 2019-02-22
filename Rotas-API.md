 **Rotas de comandos da API do Servidor**




* **GET COMPETITIONS**

PEDIDO:

   - **Método:** GET
   - **Path:** /competitions

RESPOSTA:

**StatusCode: 200(OK)**

**StatusCode: 503(ES down)**

* **GET http://<span/>localhost:3000/competitions**

Comando que obtém todas as Competições existentes na API Futebol-data, retornando uma array de objectos cujo cada objecto tem os campos id, name e description.

* **GET TEAMS BY COMPETITION ID**

PEDIDO:

   - **Método:** GET
   - **Path:** /competitions/{{competitionId}}/teams
   - **Parâmetros:** {{competitionId}} - id da competição

RESPOSTA:

**StatusCode: 200**
  
**StatusCode: 503**

* **GET http://<span/>localhost:3000/competitions/{{competitionId}}/teams**
    
Comando que adquire, de acordo com um id passado como parâmetro, todas as equipas existentes numa competição retornando um objecto com um campo count que representa o numero de equipas na competição e um array de objectos cujo cada tem os campos id, name e founded.  

* **CREATE GROUP**

PEDIDO:

   - **Método:** POST
   - **Path:** /foca/groups
   - **Query String:** ?name={{groupName}}&description={{groupDescription}}
   - **Query:** {{groupName}}- nome do grupo, {{groupDescription}}- descrição do grupo
   - **Content-Type:** application/json
   - **Body:** objeto Group

RESPOSTA:

**StatusCode: 201**

**StatusCode: 409(group already exists)**  

**StatusCode: 503**

* **http://localhost:3000/foca/groups?name={{groupName}}&description={{groupDescription}}**

Comando que irá criar um grupo no servidor ElasticSearch passando no body o objeto a ser inserido, retornando um objecto com o id gerado para o grupo criado, caso o status code seja 201. 
 
* **GET GROUP BY ID**

PEDIDO:

   - **Método:** GET
   - **Path:** /foca/groups/{{groupId}}
   - **Parâmetros:** {{groupId}} - id do grupo

RESPOSTA:

**StatusCode: 200**

**StatusCode: 404(not found)**  

* **GET  http://<span/>localhost:3000/foca/groups/{{groupId}}**

Comando que, recebendo um id, retorna um grupo especifico representado por um objeto com os campos id, name, description e um array com todas as equipas.

* **CREATE GROUP COPY**

PEDIDO:

   - **Método:** GET
   - **Path:** /foca/groups/{{groupId}}/copy/{{newGroupName}}
   - **Parâmetros:** {{groupId}} - id do grupo , {{newGroupName}} - nome do novo grupo
   - **Content-Type:** application/json
   - **Body:** objeto Group

RESPOSTA:

**StatusCode: 201**

**StatusCode: 404**

**StatusCode: 409**

**StatusCode: 503**


* **GET  http://<span/>localhost:3000/foca/groups/{{groupId}}/copy/{{newGroupName}}**

Comando que, recebendo um id, retorna um grupo que contém a informação do grupo a ser copiado mas com nome e id diferentes. (o mesmo user não pode ter grupos com o mesmo nome)

* **GET GROUPS**

PEDIDO:

   - **Método:** GET
   - **Path:** /foca/groups

RESPOSTA:

**StatusCode: 200**

**StatusCode: 503**

* **GET  http://<span/>localhost:3000/foca/groups**

Comando que retorna todos os grupos presentes no ElasticSearch referentes ao user, retornando um objecto que contém um array com esses mesmo grupos.

* **EDIT GROUP**

PEDIDO:

   - **Método:** PUT
   - **Path:** /foca/groups/{{groupId}}
   - **Parâmetros:** {{groupId}} - id do grupo
   - **Query String:** ?name={{newGroupName}}&description={{newGroupDescription}}
   - **Query:** {{newGroupName}}- nome do novo grupo, {{newGroupDescription}}- descrição do novo grupo
   - **Content-Type:** application/json
   - **Body:** objeto Group

RESPOSTA:

**StatusCode: 200**

**StatusCode: 404**

**StatusCode: 409**

**StatusCode: 503**

* **PUT  http://<span/>localhost:3000/foca/groups/{{groupId}}?name={{newGroupName}}&description={{newGroupDescription}}**

Comando que edita a informação de grupo em especifico, recebendo o id do grupo , nome e descrição novos retornando um objecto com id do grupo que foi editado.

* **INSERT TEAM IN GROUP**

PEDIDO:

   - **Método:** POST
   - **Path:** /foca/groups/{{groupId}}/competition/{{competitionId}}/team/{{teamId}}
   - **Parâmetros:** {{groupId}} - id do grupo, {{competitionId}} - id da competição,  {{teamId}} - id da equipa

RESPOSTA:

**StatusCode: 200**

**StatusCode: 404**

**StatusCode: 409**

* **POST  http://<span/>localhost:3000/foca/groups/{{groupId}}/competition/{{competitionId}}/team/{{teamId}}**

Comando que adiciona uma equipa, recebendo o id do grupo, id da competição e o id da equipa. 
Sendo que o servidor acede ao site futebol data fazendo internamente o comando que retorna as equipas todas de acordo com a competição usando id de competição recebido, de seguida filtra de acordo com o id da equipa recebido e finalmente adiciona ao grupo de acordo com o id do mesmo recebido. 


* **REMOVE TEAM FROM GROUP**

PEDIDO:

   - **Método:** DELETE
   - **Path:** /foca/groups/{{groupId}}/team/{{teamId}}
   - **Parâmetros:** {{groupId}} - id do grupo, {{teamId}} - id da equipa

RESPOSTA:

**StatusCode: 200**

**StatusCode: 503**

* **DELETE  http://<span/>localhost:3000/foca/groups/{{groupId}}/team/{{teamId}}**

Comando que remove uma equipa recebendo o id da equipa e o id do grupo cujo a mesma pertence, retornando id da equipa que foi removida.  

* **GET ALL GAMES BETWEEN TWO DATES**

PEDIDO:

   - **Método:** GET
   - **Path:** /foca/Groups/{{groupId}}/matches
   - **Parâmetros:** {{groupId}} - id do grupo
   - **Query String:** ?dateFrom={{dateFrom}}&dateTo={{dateTo}}
   - **Query:** {{dateFrom}}- data inicial, {{dateTo}}- data final

RESPOSTA:

**StatusCode: 200**

**StatusCode: 404**

* **GET http://<span/>localhost:3000/foca/Groups/{{groupId}}/matches?dateFrom={{dateFrom}}&dateTo={{dateTo}}**

Comando que mostra informação de jogos de todas a equipas de um grupo entre duas datas, no formato YYYY-MM-DD e cujo o intervalo na exceda dois anos, escolhidas pelo utilizador. O servidor começa por obter as equipas do grupo de acordo com o id passado, de seguida é feito um pedido ao futebol-data para obter os jogos de todas equipas desse grupo, finalmente os jogos são ordenados cronologicamente e retornados no formato de array de objectos cujo cada objecto tem os campos id que corresponde ao id do jogo, competition que corresponde a competição do qual o jogo faz parte, hometeam corresponde a equipa que joga em casa, awayteam corresponde a equipa que joga fora, date corresponde a data do jogo e status corresponde a estado do jogo que pode ser SCHEDULED, LIVE, IN_PLAY, PAUSED, FINISHED, POSTPONED, SUSPENDED e CANCELED.    

**ROTAS AUTH API**

* **SIGNUP**

PEDIDO:

   - **Método:** POST
   - **Path:** /auth/signup
   - **Content-Type:** application/json
   - **Body:** objeto User

RESPOSTA:

**StatusCode: 201**

**StatusCode: 400**

**StatusCode: 409**

* **POST http://<span/>localhost:3000/foca/auth/signup**

Comando cujo o intento é adicionar um novo utilizador à base de dados ElasticSearch com o index "localhost:9200/users", recebendo no objecto Json os campos Fullname, Username e Password, mas caso exista um user com a mesma informação, o pedido fica invalido.

* **LOGOUT**

PEDIDO :

   - **Método:** POST
   - **Path:** /auth/logout

RESPOSTA:

**StatusCode:200**

* **POST http://<span/>localhost:3000/foca/auth/logout**

Comando que, como o nome indica, faz logout do user apagando a sua informação da sessão e dos cookies utilizando o modulo Passport.

* **LOGIN**

PEDIDO:

   - **Método:** POST
   - **Path:** /auth/login
   - **Content-Type:** application/json
   - **Body:** objeto User

RESPOSTA:

**StatusCode: 200**

**StatusCode: 401**

**StatusCode: 404**

* **POST http://<span/>localhost:3000/foca/auth/login**

Comando cujo o propósito é colocar a informação do utilizador caso este exista na base de dados, para isso recebemos username e password e verificamos se o mesmo se encontra autenticado. Se sim, fazemos login usando passport, caso contrário retornamos uma mensagem de erro.  


