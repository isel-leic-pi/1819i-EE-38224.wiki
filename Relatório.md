

Neste Projecto foi pedido criar uma aplicação Servidor Cliente que tem como objectivo a criação e manipulação de grupos de equipas de futebol que são fornecidas pelo site www.futebol-data.org através de uma interface web (hipermédia),que fornece acesso a algumas das funcionalidades deste site, fazendo para esse efeito uso da versão 2.0 da sua Web API.
O processo de desenvolvimento desta aplicação envolveu 4 fases que envolveram vários ciclos de refactoring de forma a dar resposta ás funcionalidades pretendidas. 

Estrutura da aplicação:

**FOCA**

Com isto, o Utilizador apenas terá de interagir com a interface cliente onde cada iteração será traduzida nas seguintes rotas:

**Rotas API**

É possivel testar a aplicação através do [POSTMAN](https://www.getpostman.com/), importando a nossa colecção e variáveis globais e executando os comandos, pela ordem em que estão, ou correndo os testes unitários.


**ÉPOCA ESPECIAL**

Relativamente á época especial, não só foram efetuadas todas as alterações pedidas como também foram adicionadas várias melhorias a nível do tratamento de erros e a nível do mock.
Foram adicionados ao POSTMAN testes para verificar duplicação de inserção de grupos, de cópia de grupos e de edição de grupos para validar os nomes duplicados.

**(os testes do postman convém serem corridos com 300ms delay pois os resultados não estão a ser verificados pelo _refresh)**
