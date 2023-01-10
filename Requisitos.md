# Histórias do projeto
O projeto conta com um total de 8 histórias, voltadas para definição de linguagem de projeto, criar setup inicial, definir entidades presentes no banco de dados, criar operações dessas entidades e consumir essas operações através do frontend, sendo elas:

***

###  Ajustes iniciais do projeto
Essa história teve como objetivo escrever e organizar as histórias iniciais  no backlog, definir o que seria o sistema, definir linguagem e tecnologias a serem utilizadas e criar o repositório no github.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.

***
### Conexão com banco de dados
Foi criado um banco de dados em postgresql e inserido os valores de comunicação com ele através de um arquivo de variável de ambiente, é necessário um banco de dados para rodar a aplicação, foi utilizado um container no docker para criar esse banco, porém um banco instalado na máquina também funciona. Não é necessário configurar o banco criando as entidades pois o ORM utilizado no projeto faz esse processo automaticamente.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente. 
***
### CRUD de usuários
Essa história foi inserida para realizar a criação da entidade de usuário no sistema, com todos os seus atributos e também para criar as operações e rotas de criar e inserir um novo usuário e retornar erro caso haja um e-mail já cadastrado, ver usuários cadastrados caso esteja autenticado, atualizar um usuário caso esteja autenticado, deletar um usuário caso esteja autenticado.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.

***

### CRUD de músicas
Como no CRUD de usuários, foi criado primeiramente a entidade de música, depois as operações e rotas para criar e inserir, ver, alterar e deletar musicas, todas essas funcionalidades necessitam de autenticação para serem realizadas.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.

***

### Possibilidade de autenticação no sistema
Foi criada uma rota na aplicação para autenticação do usuário por meio de JWT Token, onde há uma rota onde são passadas o e-mail e senha de um usuário, caso esteja correto a aplicação retorna um token para o usuário onde pode ser usado para acessar as outras rotas da aplicação através de um header authorization, foi implementado no framework utilizado utilizando estratégias local passport, que são estratégias para verificação de autenticação.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.

***

### Tela de login e cadastro de usuário
Foi criado uma página de formulário para login e cadastro utilizando o HTML, com os campos desse formulário pode ser possível criar um novo usuário utilizando a rota de criação de usuário no back-end utilizando o javascript, após criar um novo usuário foi integrado o frontend de login do usuário com a autenticação do projeto, então quando um usuário insere e-mail e senha válidos e aperta no botão de realizar login, ele é redirecionado para listagem de músicas do projeto.
Essa tarefa foi completamente concluída, a lista de músicas é geral e não específica de um usuário e essa tarefa não foi validade pelo cliente.
***
### Tela para manipular as músicas
Nessa história foi necessário criar uma página para listar todas as músicas existentes no banco de dados através da roda de read, também foi feito botões e campos para inserir uma nova música no banco, para remover uma música de um determinado ID que está listado na tela, cada botão desta página chama sua respectiva rota no backend.
Essa tarefa foi completamente concluída porém não foi validada pelo cliente.