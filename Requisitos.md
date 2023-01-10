## Histórias do projeto
O projeto conta com um total de 8 histórias, voltadas para definição de linguagem de projeto, criar setup inicial, definir entidades presentes no banco de dados, criar operações dessas entidades e consumir essas operações através do frontend, sendo elas:

***
* Ajustes iniciais do projeto <br><br>
Essa história teve como objetivo escrever e organizar as histórias iniciais  no backlog, definir o que seria o sistema, definir linguagem e tecnologias a serem utilizadas e criar o repositório no github.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.
***
* CRUD de usuários<br><br>
Essa história foi inserida para realizar a criação da entidade de usuário no sistema, com todos os seus atributos e também para criar as operações e rotas de criar e inserir um novo usuário e retornar erro caso haja um e-mail já cadastrado, ver usuários cadastrados caso esteja autenticado, atualizar um usuário caso esteja autenticado, deletar um usuário caso esteja autenticado.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.
***
* CRUD de músicas<br><br>
Como no CRUD de usuários, foi criado primeiramente a entidade de música, depois as operações e rotas para criar e inserir, ver, alterar e deletar musicas, todas essas funcionalidades necessitam de autenticação para serem realizadas.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.
***
* Possibilidade de autenticação no sistema<br><br>
Foi criada uma rota na aplicação para autenticação do usuário por meio de JWT Token, onde há uma rota onde são passadas o email e senha de um usuário, caso esteja correto a aplicação retorna um token para o usuário onde pode ser usado para acessar as outras rotas da aplicação através de um header authorization, foi implementado no framework utilizado utilizando estratégias local passport, que são estratégias para verificação de autenticação.
Essa tarefa foi completamente concluida porém não foi validada pelo cliente.
***
* Tela de login e cadastro de usuário<br><br>