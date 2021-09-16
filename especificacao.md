# Escopo do Trabalho

O projeto se constitui no desenvolvimento de uma aplicação web completa com módulo servidor e módulo cliente. 

# Apresentação

## Contexto

A busca por inovação é um desafio permanente das empresas que desejam alcançar um bom lugar no mercado. Neste sentido, encontrar formas para promover a discussão e o desenvolvimento de soluções inovadoras é uma das principais atividades que contribuem com esse objetivo. É nesse ponto que entra o Hackathon.

Os Hackathons fazem sucesso em empresas de diferentes setores, inclusive no projeto atual do qual faço parte é realizado esse tipo de evento, com o intuito de exercitar a criatividade, estimular brainstormings, criação de novos projetos e capacitar colaboradores. Em um desses eventos realizado anteriormente foi desenvolvido um jogo de RPG de mesa online, no entanto não foi completamente finalizado, faltando criar a interface web para o gerenciamento dos jogadores.

Desta forma, a proposta para este projeto é o desenvolvimento da aplicação web com gerenciamento de players, finalizando então o projeto de jogo de RPG de mesa online desenvolvido anteriormente.

![Lean Canvas](https://github.com/gisabernardess/venture/blob/main/.github/lean-canvas.png)

O objetivo da aplicação web é proporcionar para os jogadores de RPG de mesa online um dashboard exclusivo, mostrando todos os jogos criados e todos dos quais estão participando. Além de disponibilizar um perfil público de player e guias de jogo.

## Público alvo

Homens e mulheres, de 16 a 34 anos, sem exigência de formação, que gostam de jogos eletrônicos (computadores e/ou celulares), considerados jogadores casuais. Aquele que joga despretensiosamente, ou seja, joga apenas para se divertir, sem preocupações e pretensões complexas. Alguém que não precisa se preocupar se o jogo foi zerado, se os troféus foram conquistados, ou se ganhou. Preferência por relaxar e aproveitar, independentemente se teve ou não progressão no jogo.

## Requisitos

### Requisitos Funcionais (RF)

* RF01 - O sistema deve permitir a qualquer usuário, cadastrado ou não, visualizar perfis públicos de players através de um link.
* RF02 - O sistema deve permitir aos usuários efetuar login com a possibilidade do registro de novo usuário de forma autônoma por pessoas que ainda não estão cadastradas.
* RF03 - O sistema deve permitir controlar o acesso às diversas funcionalidades a partir dos perfis de usuários como, por exemplo, os seguintes: administrador, moderador e player.
* RF04 - O sistema deve permitir ao usuário acessar um dashboard exclusivo e visualizar todos os jogos criados e todos dos quais está participando.
* RF05 - O sistema deve permitir ao usuário acessar o jogo para jogar.
* RF06 - O sistema deve permitir ao usuário editar um perfil público de player.
* RF07 - O sistema deve permitir ao usuário participar das discussões no fórum.
* RF08 - O sistema deve permitir ao administrador e moderador cadastrar players.
* RF09 - O sistema deve permitir ao moderador criar/editar/remover guias de jogo.
* RF10 - O sistema deve permitir ao moderador banir um player por um período conforme sua conduta no fórum.
* RF11 - O sistema deve permitir ao administrador editar/remover um player.
* RF12 - O sistema deve permitir ao administrador fazer gerenciamento de permissões.
* RF13 - O sistema deve permitir ao administrador obter a relação de players cadastrados por semana.
* RF14 - O sistema deve permitir ao administrador obter a relação de players ativos por semana. 
* RF15 - O sistema deve permitir ao administrador obter a relação de players cadastrados por mês.
* RF16 - O sistema deve permitir ao administrador obter a relação de players banidos por má conduta.
* RF17 - O sistema deve permitir ao administrador obter a relação de visitantes na página inicial.

### Requisitos Não-Funcionais (RNF)

* RNF01 - O sistema deve ser 100% compatível com a web, utilizando navegadores (browsers) como clientes e servidores web como ambiente de provimento da aplicação e armazenamento de dados.
* RNF02 - A interface do sistema deve apresentar nível avançado de adaptação a dispositivos móveis, sendo corretamente apresentada em tablets e celulares, além de desktops.
* RNF03 - O sistema deve apresentar a integração com servidores de autenticação baseado em OAuth para o registro de novos usuários.
* RNF04 - A senha dos usuários deve ser armazenada criptografada.
* RNF05 - O sistema deve apresentar pelo menos um instrumento de navegação principal que dá acesso a todas as funcionalidades que o sistema provê.
* RNF06 - O sistema deve ser estruturado com pelo menos 4 entidades para as quais devem ser fornecidas telas de cadastro completas cumprindo os seguintes itens:
 * A tela deve oferecer todas as operações de CRUD (Create/Retrieve/Update/Delete);
 * A tela deve oferecer funcionalidade de exportação de dados em formato Excel ou PDF;
 * Nos campos do cadastro que estão associados a outras entidades do sistema, deve ser fornecido um mecanismo de lookup dos dados da outra entidade, além da possibilidade de se informar o respectivo código da entidade associada.
* RNF07 - O sistema deve apresentar pelo menos uma funcionalidade de cadastro de duas entidades associadas (mestre/detalhe) em uma mesma tela.
* RNF08 - O sistema deve apresentar pelo menos outras quatro funcionalidades adicionais. Cada funcionalidade adicional deve ser tratada em uma tela distinta das demais. 
* RNF09 - O sistema deve apresentar pelo menos uma funcionalidade que apresente as estatísticas do sistema de forma gráfica em que sejam mostrados pelo menos 5 indicadores.
* RNF10 - O sistema deve ser desenvolvido com:
 * Front End: linguagem de programação JavaScript, em conjunto com ECMAScript e TypeScript. Uso da biblioteca de interfaces React.js e o framework Next.js;
 * Back End: linguagem de programação Node.js, em conjunto com ECMAScript e TypeScript. Uso do framework Adonis.js;
 * Banco de Dados: Uso do banco de dados objeto relacional Postgres;
 * Deploy: Front end na Vercel, Back end e banco de dados na Heroku.
* RNF11 - Para o desenvolvimento do sistema, não poderá ser utilizada uma plataforma pronta de gestão de sites de conteúdos como Wordpress, Drupal, Joomla ou similares.

### Regras de Negócio (RN)

* RN01 - Não é permitido cadastrar mais de um usuário com o mesmo e-mail.
* RN02 - Não é permitido cadastrar usuário sem e-mail.
* RN03 - A senha do usuário deve ser no mínimo 8 caracteres.
* RN04 - O usuário precisa estar autenticado na aplicação para acessar o dashboard.

### Limitações e Restrições (LR)

* LR01 - A interface do sistema não oferecerá nível avançado de adaptação a navegadores (browsers) Internet Explorer em qualquer versão.

# Modelagem

## Diagrama de casos de uso

O diagrama de casos de uso oferece uma visão global dos casos de uso e dos atores que dele participam.

![Use Cases](https://github.com/gisabernardess/venture/blob/main/.github/use-cases.png)

## Atores

* Administrador - Sem exigência de formação, conhecimento de informática variando do básico ao avançado.
* Moderador - Sem exigência de formação, criador de conteúdo com conhecimento de informática variando do básico ao avançado.
* Player - Sem exigência de formação, de 16 a 34 anos, com variados níveis de conhecimento de jogos eletrônicos, jogador casual.
* FAD - Sistema externo, jogo de RPG de mesa online, faz integração com a aplicação web para criação e/ou participação em um jogo.

## Detalhamento dos casos de uso

Nesta seção, cada caso de uso deve ser detalhado. Esse detalhamento deve incluir uma descrição do caso de uso, a lista de atores que participam do caso de uso, as pré e pós-condições e os fluxos de eventos (básico, alternativo, de exceção, sub-fluxos, etc.).

## Projeto de Interface

Você pode visualizar o layout do projeto na versão [web](https://www.figma.com/file/n0HOpITD6ktjuBjSr5R8Eb/Venture?node-id=0%3A1). Necessário ter uma conta Figma para acessá-lo.

## Diagrama de classes

Apresente o diagrama de classes da aplicação web, descrevendo, sucintamente, as classes e as relações entre elas.

# Projeto

## Arquitetura de Software

A aplicação adotará o uso do modelo de Single Page Applications (SPA). Uma das maiores vantagens desse modelo, é a renderização ser no lado do cliente e retira carga do servidor que tem muito o que fazer e pouca folga e procura economizar nele passando o trabalho pesado para o cliente que sempre tem muita folga, ajudando inclusive reduzir chances de ataques serem bem sucedidos. Há redução de tráfego até o servidor e isso obviamente é muito bom, especialmente partes que são sempre iguais simplesmente não trafegam mais.

Além disso, o SPA é extremamente bom para sites responsivos e ainda oferece uma melhor experiência para o usuário, pois o mesmo não terá que ver a página recarregando completamente inúmeras vezes.

Embora SPA tenha suas desvantagens, existem muitas razões para querer usar. Não é à toa que é o modelo de aplicações front-end mais utilizado da atualidade. E o legal é que como se trata de JavaScript, a comunidade por trás disso é gigantesca.

![Software Architecture](https://github.com/gisabernardess/venture/blob/main/.github/software-architecture.png)

## Arquitetura da Informação

A informação da aplicação é primeiramente visualizada em uma Landing Page (LP) - uma página estruturada com o objetivo de converter visitantes em usuários cadastrados no sistema.

Usuário cadastrado e logado é possível então realizar a navegação entre as funcionalidades disponíveis no sistema.

![Information Architecture](https://github.com/gisabernardess/venture/blob/main/.github/information-architecture.png)

## Testes

Apresente os planos de testes (testes de software, testes heurísticos ou testes de usabilidade) além dos registros de testes realizados em sua aplicação Web. (Módulo B - Sprint 1)
