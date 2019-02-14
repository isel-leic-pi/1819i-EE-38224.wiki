

Neste Projecto foi pedido para criarmos uma aplicação Servidor Cliente que tem como objectivo a criação e manipulação de grupos de equipas de futebol que são fornecidas através do site www.futebol-data.org, para isso criamos a seguinte aplicação com a estrutura:

Estrutura da aplicação

FOCA

Com isto, o Utilizador apenas terá de interagir com a interface cliente onde cada iteração será traduzida nas seguintes rotas:

Rotas API

É possivel testar a aplicação através do [POSTMAN](https://www.getpostman.com/), importando a nossa colecção e variáveis globais e executando os comandos, pela ordem em que estão, ou correndo os testes unitários.


ÉPOCA ESPECIAL

Relativamente á época especial, não só foram efetuadas todas as alterações pedidas como também foram adicionadas várias melhorias a nível do tratamento de erros e a nível do mock.
Foram adicionados ao POSTMAN testes para verificar duplicação de inserção de grupos, de cópia de grupos e de edição de grupos para validar os nomes duplicados.

**(os testes do postman convém serem corridos com 300ms delay pois os resultados não estão a ser verificados pelo _refresh)**
