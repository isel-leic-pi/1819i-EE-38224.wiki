

Rotas de comandos da API do Servidor

    GET http://localhost:3000/competitions

Comando que vai buscar todas as Competições existentes no site Futebol-data, retornando uma array de objectos cujo cada objecto tem os campos id, name e description.

    GET http://localhost:3000/competitions/{{competitionId}}/teams

Comando que adquire, de acordo com um id passado como parâmetro, todas as equipas existentes numa competição retornando um objecto com um campo count que representa o numero de equipas na competição e um array de objectos cujo cada tem os campos id, name e founded.

    POST http://localhost:3000/foca/groups?name={{groupName}}&description={{groupDescription}}

Comando que irá criar um grupo no servidor ElasticSearch passando como parâmetros groupname (nome do grupo) e groupDescription (Descrição do grupo), retornando um objecto com o id gerado para o grupo recém-criado.

    GET http://localhost:3000/foca/groups/{{groupId}}

Comando que, recebendo um id, retorna um grupo especifico representado por um objecto que terá toda a informação, ou seja, campos id, name, description e um array com todas as equipas.

    GET http://localhost:3000/foca/groups/{{groupId}}/copy/{{newGroupName}}

Comando que, recebendo um id de grupo, retorna um novo grupo com a informação do especificado por groupId, mas com um novo id e nome.

    GET http://localhost:3000/foca/groups

Comando que retorna todos os grupos criados, retornando um objecto com um array com todos os objectos group cujo o conteúdo já foi referido no comando anterior.

    PUT http://localhost:3000/foca/groups/{{groupId}}?name={{newGroupName}}&description={{newGroupDescription}}

Comando que edita a informação de grupo em especifico, recebendo o id do grupo , nome e descrição novos retornando um objecto com id do grupo que foi editado.

    POST http://localhost:3000/foca/groups/{{groupId}}/competition/{{competitionId}}/team/{{teamId}}

Comando que adiciona uma equipa, recebendo o id do grupo, id da competição e o id da equipa. Sendo que o servidor acede ao site futebol data fazendo internamente o comando que retorna as equipas todas de acordo com a competição usando id de competição recebido, de seguida filtra de acordo com o id da equipa recebido e finalmente adiciona ao grupo de acordo com o id do mesmo recebido.

    DELETE http://localhost:3000/foca/groups/{{groupId}}/team/{{teamId}}

Comando que remove uma equipa recebendo o id da equipa e o id do grupo cujo a mesma pertence, retornando id da equipa que foi removida.

    GET http://localhost:3000/foca/Groups/{{groupId}}/matches?dateFrom={{dateFrom}}&dateTo={{dateTo}}

Comando que mostra informação de jogos de todas a equipas de um grupo entre duas datas, no formato YYYY-MM-DD e cujo o intervalo na exceda os dois anos, escolhidas pelo utilizador. O servidor começa por ir buscar a equipas todas do grupo de acordo com o id passado, de seguida o e feito um pedido ao futebol-data para ir buscar os jogos de todas equipas desse grupo, finalmente os o jogos são ordenados cronologicamente e retornados no formato de array de objectos cujo cada objecto tem os campos id que corresponde ao id do jogo, competition que corresponde a competição do qual o jogo faz parte, hometeam corresponde a equipa que joga em casa, awayteam corresponde a equipa que joga fora, date corresponde a data do jogo e status corresponde a estado do jogo que pode estar SCHEDULED, LIVE, IN_PLAY, PAUSED, FINISHED, POSTPONED, SUSPENDED e CANCELED.

ROTAS AUTH API

    POST http://localhost:3000/foca/auth/signup

Comando cujo o intento é adicionar um novo utilizador a base de dados ElasticSearch com o index "localhost:9200/users", recebendo no objecto Json os campos Fullname, Username e Password, mas caso exista um user com a mesma informação, o pedido fica invalido.

    POST http://localhost:3000/foca/auth/logout

Comando que, como o nome indica, faz logout do user apagando a sua informação da sessão e dos cookies utilizando o modulo Passport.

    POST http://localhost:3000/foca/auth/login

Comando cujo o propósito eu colocar a informação do utilizador caso este exista na base de dados, para isso nos recebemos username e password e verificamos se o mesmo se encontra autenticado, se sim fazemos um login usando passport, caso contrario retornamos uma mensagem de erro.
