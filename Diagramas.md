# Diagramas de Casos de Uso

## Cadastrar Usuário 

**Descrição:** O sistema permite ao usuário fornecer suas informações para criar uma conta. Após validar os dados, registra as informações no banco e confirma o cadastro.

**Objetivo:** Permitir que o usuário crie uma conta no sistema fornecendo nome de usuário, e-mail e senha.

**Ator Principal**
* **Usuário:** Representa qualquer pessoa que deseja criar uma conta no sistema.

**Fluxo Principal**

1. O usuário acessa a interface de cadastro do sistema.

2. O sistema exibe campos para entrada de dados: 
   * Nome de usuário; 
   * E-mail;
   * Senha.
3. O usuário preenche os campos requisitados.

4. O sistema realiza as seguintes validações:
   * Verifica se o nome de usuário não está vazio.
   * Verifica se o e-mail é válido e único (não cadastrado anteriormente).
   * Verifica se a senha atende aos critérios de segurança (por exemplo, ao menos 8 caracteres, incluindo letras, números e símbolos).

5. Se todos os dados forem válidos:
   * O sistema salva o nome de usuário, e-mail e senha (armazenada como hash) no banco de dados.
   * Exibe uma mensagem de sucesso ao usuário: "Cadastro realizado com sucesso!"

6. O sistema direciona o usuário para a página de login.

**Fluxos Alternativos**

**Nome de Usuário Inválido**

1. O usuário deixa o campo de nome de usuário vazio.
2. O sistema exibe a mensagem de erro: "O campo Nome de Usuário é obrigatório."

**E-mail Inválido**

1. O e-mail fornecido está em formato inválido (ex.: "email@invalido").
2. O sistema exibe a mensagem de erro: "Insira um e-mail válido."

**E-mail Já Cadastrado**

1. O e-mail informado já existe no banco de dados.
2. O sistema exibe a mensagem: "O e-mail já está cadastrado. Use outro ou recupere sua senha."

**Senha Inválida**

1. A senha fornecida não atende aos critérios de segurança.
2. O sistema exibe a mensagem de erro: "A senha deve ter pelo menos 8 caracteres, incluindo letras, números e símbolos."

**Erro no Sistema**

1. Ocorre uma falha no banco de dados ou na comunicação com o servidor.
2. O sistema exibe a mensagem: "Não foi possível realizar o cadastro. Tente novamente mais tarde."

**Resultados Esperados:**

  * Um novo usuário será registrado no sistema e poderá fazer login.
  * O banco de dados terá registrado os dados do usuário.

## Tela do Jogo

**Descrição:** Este caso de uso detalha as interações do jogador com a interface principal do jogo, onde ocorre a jogabilidade. Nessa tela, o jogador visualiza a pergunta atual, escolhe uma das cinco alternativas como resposta, e tem opções adicionais como "ajuda" e "parada".

**Objetivo:**

Proporcionar ao jogador uma experiência de jogo interativa, onde ele possa:

* Responder perguntas para acumular pontos.
* Utilizar ajudas estratégicas para eliminar duas respostas incorretas.
* Encerrar voluntariamente a partida para salvar os pontos conquistados.

**Atores**

* **Usuário (Jogador):** Pessoa que interage com a tela para jogar.
* **Sistema:** Responsável por exibir perguntas, validar respostas, e atualizar o progresso da partida.

**Fluxo Principal**

1. O jogador acessa a Tela do Jogo após o login.

2. O sistema exibe a pergunta atual, juntamente com cinco alternativas de resposta.

3. O jogador escolhe uma das alternativas:

  * Se a resposta estiver correta:

    * O sistema registra a resposta como correta.
    * O jogador avança para a próxima pergunta.

  * Se a resposta estiver incorreta:

    * O sistema registra a resposta como incorreta.
    * A partida é encerrada.

4. Durante o jogo, o jogador pode:

    * **Usar Ajuda:** Elimina duas alternativas incorretas.
    * **Parar o Jogo:** Encerrar voluntariamente a partida, salvando a pontuação atual.

5. O sistema exibe o progresso do jogador na barra lateral e atualiza as estatísticas de pontuação.

**Fluxos Alternativos**

**1. Usar Ajuda**

* O jogador opta por usar a função de "ajuda".
* O sistema remove duas alternativas incorretas e atualiza a interface.
* O jogador escolhe uma das alternativas restantes.

**2. Parar Partida**

* O jogador opta por encerrar a partida.
* O sistema salva o progresso e exibe a pontuação final.
* O jogador é redirecionado à página de resultados.

**3. Falha na Conexão**

* Ocorre uma falha de conexão durante a partida.
* O sistema salva o progresso atual.
* Exibe uma mensagem: "Sua partida foi pausada devido a problemas de conexão. Retorne para continuar."

**Resultados Esperados:**

   * O progresso do jogador é salvo (respostas, pontos, ajudas utilizadas, etc.).
   * Caso o jogador decida parar a partida, a pontuação final será registrada.
   * Caso o jogador finalize o jogo incorretamente, a partida será considerada encerrada com erro.


## Página de Usuário

**Descrição:** Este caso de uso descreve as interações do jogador com sua página de perfil, onde ele pode visualizar estatísticas detalhadas sobre seu desempenho no jogo, bem como editar informações pessoais, como nome e foto de perfil.


**Objetivo:** Permitir que o jogador visualize estatísticas detalhadas sobre seu desempenho e personalize seu perfil, promovendo uma experiência mais interativa e pessoal.

**Atores**

* **Usuário (Jogador):** Pessoa que consulta as informações de desempenho e atualiza dados pessoais.

* **Sistema:** Responsável por exibir as informações solicitadas e aplicar as alterações realizadas pelo jogador.

**Fluxo Principal**

1. O jogador acessa a Página do Usuário após o login.

2. O sistema exibe as seguintes informações:

   * Total de partidas jogadas.
   * Total de questões respondidas.
   * Total de partidas paradas.
   * Total de ajudas utilizadas.
   * Total de respostas erradas.
   * Maior prêmio obtido.

3. O jogador visualiza as informações na página.

4. Caso deseje, o jogador pode:

   * Editar o nome.
   * Alterar a foto de perfil.
   * Salvar as alterações feitas.

5. O sistema atualiza os dados no banco de dados e confirma a alteração.

**Fluxos Alternativos**

**1. Falha na Conexão**

* Ocorre uma falha de conexão enquanto o jogador acessa a página.

   * O sistema exibe uma mensagem de erro: "Não foi possível carregar suas informações. Tente novamente mais tarde."

**2. Dados Inválidos no Perfil**

* O jogador tenta salvar um nome inválido (exemplo: caracteres especiais ou muito curto).

   * O sistema exibe uma mensagem de erro: "O nome inserido não é válido. Por favor, tente novamente."
   * O jogador corrige as informações e tenta novamente.

**Resultados Esperados:**

* As estatísticas visualizadas são registradas como exibidas no sistema.
* Alterações no nome e na foto de perfil são aplicadas e armazenadas no banco de dados.

## Ranking do Jogo 

**Descrição:** Este caso de uso detalha como o jogador interage com a página de ranking para visualizar os cinco melhores jogadores (com base nos prêmios acumulados) e iniciar uma nova partida configurando o tipo e o nível das questões antes de começar.

**Objetivo:** 

* Exibir os cinco jogadores com maior prêmio acumulado.
* Permitir ao jogador configurar e iniciar uma nova partida diretamente da página de ranking.

**Atores**
* **Usuário (Jogador):** Pessoa que consulta o ranking e inicia uma nova partida.
* **Sistema:** Responsável por exibir o ranking, listar os tipos e níveis de questões, e iniciar a partida configurada.

**Fluxo Principal**

1. O jogador acessa a Página de Ranking.

2. O sistema exibe:

  * Tabela com os cinco jogadores de maior prêmio acumulado.

    * Colunas: Nome e Prêmio Acumulado.

3. O jogador visualiza o ranking.

4. O jogador clica no botão "Iniciar Jogo".

5. O sistema exibe as opções para configuração da partida:

* Modalidade das Questões:

  * Nível Júnior.
  * Nível 1.
  * Nível 2.

* Tipo de Questão

  * Diversas.
  * Ordenação.
  * Agrupamento.

6. O jogador seleciona o tipo e nível desejados e confirma a configuração.

7. O sistema valida a seleção e inicia a partida com as configurações escolhidas.

**Fluxos Alternativos**

**1. Falha ao Carregar Ranking**

  * O sistema não consegue acessar os dados do ranking.
  * O sistema exibe uma mensagem: "Não foi possível carregar o ranking. Tente novamente mais tarde."
  * O jogador pode iniciar o jogo sem consultar o ranking.

**2. Configuração Inválida**

  * O jogador tenta iniciar o jogo sem selecionar o tipo ou nível das questões.
  * O sistema exibe a mensagem: "Por favor, selecione o tipo e o nível das questões para iniciar a partida."
  * O jogador corrige e tenta novamente.

**3. Cancelar Configuração**

  * O jogador decide cancelar o início da partida durante a configuração.
  * O sistema retorna à página de ranking sem iniciar a partida.

**Resultados Esperados**

* A partida é iniciada com as configurações escolhidas pelo jogador.
* O sistema registra a configuração e associa à nova partida.

## Redefinição de Senha

**Descrição:** Este caso de uso descreve o processo de redefinição de senha para os usuários que esqueceram ou desejam alterar sua senha de acesso ao sistema.

**Objetivo:** Permitir ao usuário redefinir sua senha de forma segura e recuperar o acesso ao sistema. 

**Atores**

* **Usuário (Jogador):** Pessoa que deseja redefinir sua senha.
* **Sistema:** Responsável por enviar o e-mail de recuperação e validar o processo de redefinição.
* **Servidor de E-mail:** Responsável por entregar o e-mail com o link de redefinição ao usuário.

**Fluxo Principal**

1. O usuário acessa a tela de login.

2. O usuário clica no botão "Esqueci minha senha".

3. O sistema redireciona o usuário para a tela de recuperação de senha.

4. O usuário insere seu e-mail de cadastro no campo apropriado e confirma a ação.

5. O sistema valida o e-mail informado:

   * Caso o e-mail seja válido e registrado, o sistema envia um e-mail de recuperação com um link de redefinição.

6. O usuário recebe o e-mail e clica no link fornecido.

7. O sistema redireciona o usuário para a tela de redefinição de senha.

8. O usuário insere uma nova senha, confirma a nova senha, e finaliza o processo.

9. O sistema valida a nova senha (cumprindo os critérios de segurança) e salva a alteração.

10. O sistema exibe uma mensagem de sucesso: "Senha redefinida com sucesso."

11. O usuário é redirecionado para a tela de login e pode realizar login com a nova senha.

**Fluxos Alternativos**

**1. E-mail Inválido ou Não Cadastrado**

* O usuário informa um e-mail inválido ou que não está cadastrado.
* O sistema exibe uma mensagem de erro: "E-mail não encontrado. Por favor, tente novamente."
* O usuário insere um e-mail válido e tenta novamente.

**2. Link de Redefinição Expirado**

* O usuário tenta usar um link de redefinição que já expirou.
* O sistema exibe uma mensagem de erro: "Este link expirou. Solicite um novo link para redefinir sua senha."
* O usuário retorna à tela de recuperação e solicita um novo link.

**3. Nova Senha Inválida**

* O usuário insere uma nova senha que não cumpre os critérios de segurança (ex.: muito curta, sem caracteres especiais).
* O sistema exibe uma mensagem: "A senha deve ter pelo menos 8 caracteres, incluindo letras, números e símbolos. Por favor, tente novamente."
* O usuário corrige e insere uma senha válida.

**Resultados Esperados**

* A senha é redefinida com sucesso.
* O usuário pode utilizar a nova senha para realizar login.

# Diagramas de Sequências
## Cadastrar Usuário
![Diagrama sem nome (1)-Page-1 drawio](https://github.com/user-attachments/assets/55a5ecc5-950a-45ca-97f8-89a047625bc7)

## Tela do Jogo
![Diagrama sem nome (1)-Página-2 drawio](https://github.com/user-attachments/assets/9839543d-857f-4ab5-9dfa-b1507100f84a)

## Página de Usuário
![Diagrama sem nome (1)-Página-3 drawio](https://github.com/user-attachments/assets/0e6737cf-4e40-4940-a416-8982fc9c86ca)

## Ranking do Jogo
![Diagrama sem nome (1)-Página-4 drawio](https://github.com/user-attachments/assets/ce32bc77-7535-4248-bf90-d9f395e5dd91)

## Redefinição de Senha
![Diagrama sem nome (1)-Página-5 drawio](https://github.com/user-attachments/assets/c21823f8-ed94-4f80-9ee1-8b2a0c079fb6)

# Diagrama de Classes

## Cadastrar Usuário
![classes (2)-Page-1 drawio](https://github.com/user-attachments/assets/12403c21-015e-4703-a461-54d4aab1d368)

## Tela do Jogo
![classes (2)-Página-2 drawio](https://github.com/user-attachments/assets/2cad4ba5-6002-4e4f-89df-3afae24bc022)

## Página de Usuário
![classes (2)-Página-3 drawio](https://github.com/user-attachments/assets/febd63fa-3ab6-4935-b1ef-d1878f7f0647)

## Ranking do Jogo
![classes (2)-Página-4 drawio](https://github.com/user-attachments/assets/cb657018-2798-47b3-a2fb-303de86616f3)

## Redefinição de Senha
![classes (2)-Página-5 drawio](https://github.com/user-attachments/assets/b0f51076-f9ae-481a-8ec6-dce23f6f1c76)

# Arquitetura da Aplicação

![show do milhao obi-Página-2 drawio](https://github.com/user-attachments/assets/7d5e4165-417d-44f7-883a-863cf2e8447f)

