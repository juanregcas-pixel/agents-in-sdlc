---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Explore os modos de agente: use Plan para definir uma abordagem, Autopilot para criar a filtragem a partir de uma issue e Interactive para revisar e verificar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Começamos adicionando um pequeno recurso ao projeto, mas mudanças maiores exigem um processo mais robusto. O aplicativo GitHub Copilot foi criado para se integrar ao fluxo de trabalho da organização e ajudar a desenvolver as soluções certas da maneira certa. Nesta e nas próximas lições, você seguirá um processo típico de desenvolvimento com agentes: partirá de uma issue para criar um recurso, verificará o código e o comportamento e, por fim, fará merge no projeto.

> [!NOTE]
> Você usará a mesma sessão durante todo o fluxo do recurso. Normalmente, haveria sessões ou PRs diferentes para os diversos tipos de arquivo, mas faremos esse atalho para manter o foco nos conceitos principais.

Nesta lição, você vai:

- iniciar uma nova sessão de agente a partir de uma issue do GitHub.
- definir os requisitos no modo **Plan**.
- implementar o recurso no modo **Autopilot**.
- revisar o código.
- validar manualmente o recurso em um canvas de navegador.

Ao continuar o trabalho, você atualizará as instruções do repositório, personalizará a skill `quality-checks`, adicionará validação com MCP, criará um agente de QA e abrirá a PR do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam filtrar os jogos por categoria e editora. A issue do backlog descreve o recurso, mas detalhes como combinar categorias precisam ser definidos antes de começar a programar. Use o modo Plan para decidir esses pontos e, em seguida, autorize uma implementação delimitada com o Autopilot.

## Contexto

Adicionar agentes de programação com IA ao fluxo não muda os fundamentos — na verdade, torna-os ainda mais importantes. A maioria das pessoas desenvolvedoras segue um processo semelhante:

1. Abrir uma issue registrada com detalhes do trabalho.
2. Criar um plano do que será desenvolvido.
3. Desenvolver e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente a nova funcionalidade.
6. Criar uma pull request (PR).
7. Depois da revisão do código e da aprovação da integração contínua, fazer merge.

> [!NOTE]
> Os detalhes variam conforme a equipe e a organização, mas a maioria dos processos segue esse padrão.

Seguir essa abordagem garante que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de revisão que o código escrito manualmente.

## Modos de sessão

O **modo de sessão** controla o nível de autonomia do agente. Você pode selecioná-lo no menu abaixo do campo do prompt e alterá-lo a qualquer momento:

- **Interactive**: você e o agente trabalham juntos. O agente sugere mudanças e aguarda sua orientação antes de continuar.
- **Plan**: o agente cria um plano primeiro. Você revisa e aprova o plano antes de o agente executá-lo.
- **Autopilot**: o agente trabalha de forma autônoma — escreve código, executa testes e itera sem aguardar sua orientação.

Comece no modo Plan, revise o plano e depois use o Autopilot para implementá-lo.

## Inicie uma sessão a partir da issue

Antes de começar, confirme que a PR de avaliações por estrelas foi integrada e que sua `main` local está atualizada.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório Tailspin Toys e, em seguida, **Issues** na navegação superior do repositório. Abra a issue existente **Allow users to filter games by category and publisher**. Não é necessário criar outra issue.
2. Selecione **New session** e escolha uma **new working tree** baseada na `main` atualizada.

    ![Visualização da issue no aplicativo GitHub Copilot com uma seta apontando para o botão New session](../../../_images/app-new-session-from-issue.png)

3. Confirme que a issue está anexada à sessão e selecione **Plan** no seletor de modo.

> [!NOTE]
> Se Node.js ou npm não forem encontrados, peça ao agente para executar `node --version` e `npm --version`. Se os comandos funcionarem no terminal, mas não na sessão, verifique o PATH ou a configuração do gerenciador de versões do aplicativo e feche-o completamente antes de abri-lo novamente. Tente novamente a operação e as verificações que falharam; não reinstale npm apenas porque o agente não o encontrou.

## Planeje o recurso de filtragem

O planejamento permite revisar a abordagem antes que o Copilot escreva código. Como você começou pela issue, o Copilot já tem a solicitação como contexto. Envie:

```plaintext
Build this feature.
```

Responda às perguntas do Copilot e compare o plano com os critérios de aceitação da issue. Confirme que ele abrange a filtragem por categoria e editora, controles acessíveis, alterações no acesso a dados e testes. Discuta qualquer comportamento que não esteja claro, como combinar várias categorias ou o que acontece quando nenhum jogo corresponde aos filtros.

O plano deve incluir lint, testes unitários, testes E2E e verificação de tipos usando as ferramentas existentes do projeto. Mantenha o escopo na implementação e nos testes da filtragem; você criará a PR depois de concluir o fluxo de qualidade. Peça alterações no plano antes de aprová-lo e mantenha à mão a URL da issue e os esclarecimentos acordados para a validação posterior.

## Aprove explicitamente o Autopilot

Quando estiver satisfeito com o plano, selecione **Approve and implement this plan** ou a opção equivalente da sua versão. Confirme o modo ativo em vez de presumir que a aprovação o alterou. O indicador deve mostrar **Autopilot**.

O Copilot começará a implementação. Ele seguirá o plano, gerará código e executará testes de forma iterativa.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente, portanto revise o plano primeiro. Se o Copilot informar que faltam dependências ou que há um conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas. Interrompa apenas os servidores iniciados por você.

## Revise e verifique a implementação

Assim como qualquer outro código, o código gerado precisa ser revisado antes do merge.

1. Abra **Changes** e inspecione a implementação da filtragem e os testes.
2. Compare o resultado com a issue e os esclarecimentos aprovados, incluindo combinações de categorias e editoras. Confirme que as mudanças seguem as instruções do repositório.
3. Inspecione os resultados de lint, testes unitários, testes E2E e verificação de tipos. Uma verificação ignorada não conta como aprovação.
4. Resolva as falhas e execute novamente as verificações afetadas antes de aceitar a implementação. A configuração E2E do Playwright compila e serve uma pré-visualização e pode reutilizar um servidor local; confirme que o servidor testado pertence a esta worktree, não a uma lição anterior.

## Explore a nova funcionalidade

O código parece bom, mas será que funciona? Inicie o aplicativo como antes e abra o site em um canvas de navegador.

1. Use este prompt para pedir ao Copilot que inicie o aplicativo e abra a página no canvas:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. Em alguns instantes, o aplicativo será iniciado e uma janela do navegador será aberta dentro do aplicativo Copilot.
3. Selecione uma categoria e confirme os resultados. Limpe o filtro e selecione uma editora para confirmar os resultados correspondentes.
4. Combine filtros de categoria e editora e compare os resultados com a issue e o plano aprovado. Se várias categorias forem compatíveis, verifique o comportamento combinado acordado.
5. Teste uma combinação sem jogos correspondentes e confira o estado vazio. Limpe ou redefina os filtros e confirme que a lista completa volta a aparecer.
6. Quando terminar, peça ao Copilot para parar o servidor iniciado nesta sessão:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Mantenha esta sessão para as próximas lições

Ainda não crie nem integre a PR da filtragem. Mantenha esta sessão, worktree e branch para as Lições 4 a 8. Na próxima lição, você aplicará instruções personalizadas ao código de filtragem e, em seguida, adicionará as melhorias da skill e do agente de QA antes de criar e integrar a PR combinada na Lição 8. Depois de parar o servidor, você pode deixar a sessão inativa e retomá-la na próxima lição.

## Resumo e próximos passos

Você usou diferentes modos de agente para desenvolver e revisar um recurso. Nesta lição, você:

- iniciou uma nova sessão de agente a partir de uma issue do GitHub.
- definiu os requisitos no modo **Plan**.
- implementou o recurso no modo **Autopilot**.
- revisou o código.
- validou manualmente o recurso em um canvas de navegador.

Em seguida, você aprenderá mais sobre a geração de código e como seguir práticas documentadas, [usando instruções personalizadas][next-lesson].

## Recursos

- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
