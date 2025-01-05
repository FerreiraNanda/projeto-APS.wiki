# Show do Milhão da OBI - Apresentação 
Este documento apresenta o modelo de projeto de Aplicação Web - Show do Milhão da OBI para apresentação na disciplina de Análise e Desenvolvimento de Sistemas.

Objetivos: Esse projeto será uma aplicação web interativa baseada no famoso game show brasileiro Show do Milhão, com foco no conteúdo educacional da Olimpíada Brasileira de Informática (OBI). O objetivo é criar uma experiência de aprendizado divertida, onde os usuários possam responder às questões do OBI dentro do formato de um jogo de perguntas e respostas com a atmosfera do programa original.

##  Tecnologias Utilizadas

* Front-End: Next.js (15.0.3)
* Back-end: .NET(8.0)
* Banco de Dados: MySQL
* Gerenciamento de Dependências: npm (Node Package Manager)

## Principais Funcionalidades
* **Cadastro e Login de Usuário:** Antes de iniciar o jogo, o usuário deverá realizar um cadastro no sistema, onde serão encontrados nome, e-mail e senha. Após o cadastro, será necessário fazer login.
* **Página do Usuário:** Após o login, o usuário é direcionado para uma página que contém informações sobre as partidas, quantidade de questões respondidas, erros cometidos, acertos, quantidade de ajudas utilizadas e paradas realizadas.
* **Ranking:** Na página de Ranking, é exibido um ranking com os cinco jogadores que possuem maior pontuação.
* **Tela do Jogo:** Nesta página, é exibida a pergunta de partida junto com quatro alternativas para escolha do usuário. A barra lateral de progresso é exibida junto com os botões de "parada" (que permite ao jogador encerrar a partida atual) e "ajuda" (que elimina duas alternativas incorretas).
* **Estatísticas de Questões:** Nessa tela, são exibidas as questões e suas categorias que obtiveram maior número de acertos e erros

## Tipos de Usuários 
* **Jogador**

  * **Funções e Permissões**
    * **Cadastro e Login:** O jogador tem a opção de criar uma conta para acessar o sistema e realizar login para iniciar a sessão.
    * **Página de usuário:** É possível visualizar o histórico de partidas, número de acertos e erros, e acompanhar o progresso individual.
    * **Visualização do Ranking:** O ranking dos cinco melhores jogadores está disponível para consulta, promovendo a competitividade e o incentivo à melhoria contínua.
    * **Início de Partida:** O sistema oferece ao jogador a opção de iniciar uma partida, onde poderá responder a perguntas e utilizar os recursos de ajuda e parada.
    * **Uso das Funcionalidades do Jogo :** Durante o jogo, o jogador conta com a possibilidade de usar a ajuda (eliminando duas alternativas erradas) e a função de parada para interromper a partida e salvar a pontuação atual.

* **Administrador**

  * **Funções e Permissões**
    * **Gerenciamento de Perguntas:** O administrador possui acesso para adicionar ou remover perguntas, garantindo a atualização constante e a adequação do conteúdo ao tema de TI.
    * **Acompanhamento do Ranking:** O administrador pode consultar o ranking dos cinco melhores jogadores para monitorar o desempenho geral dos usuários.
    * **Estatísticas de Questões:** Há acesso a relatórios com estatísticas de desempenho das questões, identificando aqueles com maior número de acertos ou erros, auxiliando na revisão de perguntas e na análise de tópicos que exigem mais atenção.
    * **Remoção de Jogadores Suspeitos:** O administrador tem permissão para excluir contas suspeitas de atividades irregulares, como uso de bots, para manter a integridade do ranking.


