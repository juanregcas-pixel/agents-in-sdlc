---
title: "Lição 1 - Instalar o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e experimente um chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desenvolvimento orientado por agentes. Criado com base no GitHub Copilot CLI, ele se integra nativamente ao GitHub; assim, seus repositórios, branches e pipelines de CI funcionam imediatamente. O aplicativo foi projetado para fluxos em que você orienta vários agentes em paralelo — cada um em um espaço de trabalho isolado — em vez de fazer todo o trabalho por conta própria, e automatiza tarefas repetitivas. Com o Node.js instalado e sua cópia do projeto pronta, instale o aplicativo e conecte o repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta.
- adicionar o projeto ao aplicativo pelo repositório do GitHub.
- conhecer o espaço de trabalho, incluindo o backlog criado pelo modelo.
- experimentar um chat rápido para saber mais sobre o aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: selecionar issues, executar agentes, revisar alterações e fazer merge de pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou um plano pago (Pro, Pro+, Business ou Enterprise). Se você usa o Copilot Business ou o Copilot Enterprise, o administrador deve manter habilitada a política **GitHub Copilot app**.

## Instale e configure o aplicativo GitHub Copilot

O aplicativo está disponível para Windows, macOS e Linux. Vamos instalá-lo, autenticar a conta e adicionar o repositório Tailspin Toys.

1. Em um navegador, abra a [página do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo após a instalação.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, escolha **GitHub Enterprise Cloud** e informe o nome de host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, primeiro conclua a integração com sua conta na nuvem. Depois, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme o [guia de entrada no Enterprise Server][ghes-sign-in].

5. Se durante a integração for oferecida a seleção de repositório, escolha o repositório Tailspin Toys criado a partir do modelo. Você também pode pular essa etapa e adicionar o projeto depois.
6. Quando solicitado, escolha um tema e conclua a integração.
7. Procure o repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, em seguida, selecione **Add GitHub repository**. Informe o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme que o repositório aparece na barra lateral. No layout usado aqui, pastas de repositório, como `tailspin-toys`, ficam agrupadas em **Sessions**, com sessões individuais abaixo de cada repositório.

## Conheça o espaço de trabalho

Com o projeto conectado, conheça as áreas da barra lateral:

- **New** — inicia uma nova sessão de chat com o Copilot.
- **Pull requests** — exibe as pull requests por meio da integração nativa com o GitHub. Você pode procurar e filtrar PRs, verificar o estado da CI e revisá-las sem sair do aplicativo.
- **Issues** — exibe as issues. Você pode procurá-las, filtrá-las e iniciar uma sessão a partir de uma issue.
- **Automations** — reúne tarefas de agente salvas que são executadas em uma agenda ou sob demanda. Elas ajudam a gerenciar listas de tarefas, a manutenção regular do projeto e outras atividades repetitivas. A recapitulação apresenta esses recursos como próximos passos, não como outro exercício do workshop.
- **Customize** — permite adicionar recursos e funções ao aplicativo Copilot na forma de servidores MCP, plugins, skills e outros componentes. Você usará essa área para configurar o MCP do Playwright.
- **Chats** — reúne conversas leves para perguntas e brainstorming que não precisam de uma branch ou espaço de trabalho próprios. Essa seção aparece depois do primeiro chat. Se não estiver visível, selecione **+** ao lado de **Sessions** para iniciar um chat.
- **Sessions** — agrupa pastas de repositórios e sessões de agentes. Selecione um repositório, como `tailspin-toys`, para abrir a visualização do repositório, ou selecione uma sessão abaixo dele para voltar à conversa. Cada sessão é executada em seu próprio espaço de trabalho isolado, permitindo executar várias ao mesmo tempo sem conflitos. Você iniciará a primeira sessão ao adicionar avaliações por estrelas.

Ao longo do workshop, você explorará o espaço de trabalho.

> [!TIP]
> Na dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se algo é possível, peça orientação ao Copilot.

### Localize o backlog criado pelo modelo

Quase todo projeto tem um backlog, e a Tailspin Toys não é exceção. Vamos explorar o backlog criado quando você criou a cópia a partir do modelo.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório Tailspin Toys, não uma sessão individual abaixo dela. Em seguida, selecione **Issues** na navegação superior do repositório.
2. Localize estas issues pelo título, em vez de presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler seus detalhes. Cada issue também serve como ponto de partida para uma sessão de agente. Você começará pela issue de filtragem depois de concluir uma alteração rápida.

> [!NOTE]
> As listas em **Issues** e **Pull requests** são filtradas automaticamente para mostrar somente itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de outros repositórios, adicione-os ao aplicativo.

## Experimente um chat rápido

Uma boa maneira de conhecer o aplicativo é perguntar sobre o *próprio aplicativo*. Um **chat rápido** é ideal para fazer perguntas ou trocar ideias sem criar uma branch ou worktree, ou seja, sem precisar de uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir um novo chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar seu primeiro chat; **Chats** aparecerá depois disso.
2. Pergunte como funcionam as sessões do aplicativo:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na visualização da conversa. Cada sessão é executada em seu próprio git worktree isolado, o que permite executar vários agentes em paralelo sem conflitos entre as alterações. Você pode continuar a conversa ou iniciar um novo chat a qualquer momento.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou o projeto e explorou o espaço de trabalho. Aprendeu a:

- instalar o aplicativo e entrar no GitHub.
- adicionar um projeto pelo repositório do GitHub.
- conhecer o espaço de trabalho e localizar o backlog em **Issues**.
- usar um chat rápido para fazer uma pergunta breve.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e a usará para exibir uma avaliação por estrelas nos cartões dos jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
