### Projeto Arquitetural
Foi implementado o padrão arquitetural MVC - Model View Controller, pois o framework utilizado para criação do back-end vem com essa arquitetura por padrão na criação do projeto, temos o Service que comunica com o banco, sendo o Model, a View que é a parte do front-end, está localizado na pasta src/html, que comunica com o controller para enviar e receber os dados, e o controller que faz a ponte entre a view do projeto com a parte de model, abaixo podemos ver um diagrama dessa arquitetura utilizada
<p align="center">
  <img src="https://github.com/ViniciusPiresB/music-esof/blob/main/wiki/MVC-arch.png" width="450px" height="350px"/>
</p>

***
### Projeto de Componentes
Foram pensados duas entidades principais para esse sistema, uma de usuário, para realizar login e armazenar algumas informações como nome e sobrenome, e uma outra classe de música, onde seria adicionado alguns atributos como nome, autor, gênero e duração, segue o diagrama dessas duas classes.
<p align="center">
  <img src="https://github.com/ViniciusPiresB/music-esof/blob/main/wiki/class-diagram.png" width="40%"/>
</p>

***
### Propriedades e princípios de projeto
Como o framework utilizado já traz consigo várias ferramentas úteis para gerar CRUDs, traz suporte a injeção de dependências também, foi possível atender todas as expectativas do projeto, já que o princípio maior do projeto é o CRUD das duas entidades principais. É possível ver essas questões em um controller de alguma das duas entidades e no model também.
<p align="center">
  <img src="https://github.com/ViniciusPiresB/music-esof/blob/main/wiki/music-controller.png" width="60%"/>
</p>
<p align="center">
  <img src="https://github.com/ViniciusPiresB/music-esof/blob/main/wiki/music-service.png" width="60%"/>
</p>