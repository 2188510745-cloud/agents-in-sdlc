---
title: "Lição 1 - Instale o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e inicie uma conversa rápida."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento com agentes. Baseado no GitHub Copilot CLI, ele se integra ao GitHub para que seus repositórios, branches e pipelines de CI funcionem desde o início. Foi criado para fluxos de trabalho em que você orienta vários agentes em paralelo — cada um em seu espaço de trabalho isolado — em vez de fazer todo o trabalho por conta própria e automatiza tarefas repetitivas. Com o Node.js instalado e sua cópia do projeto pronta, o próximo passo é instalar o aplicativo e conectar o repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta.
- adicionar o projeto ao aplicativo a partir do repositório no GitHub.
- conhecer o espaço de trabalho, incluindo o backlog criado pelo modelo.
- iniciar uma conversa rápida para conhecer o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: escolher issues, executar agentes, revisar alterações e fazer merge de pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou qualquer plano pago (Pro, Pro+, Business ou Enterprise). No Copilot Business ou Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instale e configure o aplicativo GitHub Copilot

Para usar o aplicativo GitHub Copilot, o primeiro passo é instalá-lo. Há versões para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar a conta e adicionar o repositório Tailspin Toys.

1. Em um navegador, abra a [página do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o seguindo as instruções da página.
3. Abra o aplicativo depois da instalação.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou do GHE.com. Se você usa o GitHub Enterprise Cloud com residência de dados, selecione **GitHub Enterprise Cloud** e digite o nome de host `*.ghe.com` quando solicitado.

   Se você usa o GitHub Enterprise Server, conclua primeiro a integração com sua conta na nuvem. Em seguida, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme descrito no [guia de entrada no Enterprise Server][ghes-sign-in].

5. Se o processo inicial oferecer a seleção de repositório, selecione o repositório Tailspin Toys que criou a partir do modelo. Você também pode pular essa etapa e adicionar o projeto depois.
6. Escolha um tema quando solicitado e conclua a configuração inicial.
7. Procure seu repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, em seguida, selecione **Add GitHub repository**. Use o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme se o repositório aparece na barra lateral. No layout usado aqui, pastas de repositórios, como `tailspin-toys`, ficam agrupadas em **Sessions**, com as sessões individuais abaixo de cada repositório.

## Conheça o espaço de trabalho

Com o projeto conectado, conheça o aplicativo. A barra lateral organiza o espaço de trabalho em algumas áreas:

- **New** — permite iniciar uma nova sessão de chat com o Copilot.
- **Pull requests** — exibe seus pull requests por meio da integração nativa do aplicativo com o GitHub. Você pode navegar e filtrar os PRs, verificar o status de CI e revisá-los sem sair do aplicativo.
- **Issues** — exibe suas issues pela mesma integração. Você pode navegar e filtrar as issues e iniciar uma sessão a partir de uma delas.
- **Automations** — tarefas salvas de agentes que são executadas conforme uma agenda ou sob demanda. Elas são úteis para gerenciar listas de tarefas, manutenção regular do projeto e outras atividades repetitivas. O resumo apresenta essas automações como próximo passo, não como outro exercício do workshop.
- **Customize** — permite adicionar ao aplicativo Copilot funcionalidades como servidores MCP, plug-ins e skills. Você usará esta opção para configurar o Playwright MCP.
- **Chats** — conversas rápidas para perguntas e ideias que não precisam de uma branch nem de um espaço de trabalho próprio. Esta seção aparece depois que você inicia o primeiro chat. Se não estiver visível, selecione **+** ao lado de **Sessions** para iniciar um chat.
- **Sessions** — agrupa as pastas dos repositórios e as sessões de agente. Selecione o nome de um repositório, como `tailspin-toys`, para abrir a visualização dele, ou selecione uma sessão abaixo do repositório para voltar à conversa. Cada sessão é executada em seu próprio espaço de trabalho isolado, permitindo trabalhar em várias ao mesmo tempo sem conflito entre alterações. Você iniciará sua primeira sessão ao adicionar as avaliações por estrelas.

À medida que avançar pelo workshop, você conhecerá melhor o espaço de trabalho.

> [!TIP]
> Em caso de dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se não tiver certeza de que é possível, peça orientação ao Copilot.

### Encontre o backlog criado pelo modelo

É difícil encontrar um projeto sem backlog, e a Tailspin Toys não é exceção. Vamos explorar o backlog criado quando você usou o modelo.

1. Em **Sessions**, na barra lateral, selecione a pasta do repositório Tailspin Toys, e não uma sessão individual abaixo dela. Em seguida, selecione **Issues** na navegação superior do repositório.
2. Localize estas issues pelo título, sem presumir que os números serão iguais:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão de agente. Você começará pela issue de filtragem depois de fazer uma pequena alteração inicial.

> [!NOTE]
> As listas de **Issues** e **Pull requests** são filtradas automaticamente para exibir somente itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de outros repositórios, adicione-os ao aplicativo.

## Inicie uma conversa rápida

Uma ótima maneira de conhecer o aplicativo é perguntar sobre o próprio aplicativo — e uma **conversa rápida** é perfeita para isso. Com ela, você pode fazer uma pergunta ou trocar ideias sem criar uma branch nem uma worktree. É ideal para uma pergunta rápida e descartável, sem precisar de uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir um novo chat. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar seu primeiro chat. A seção **Chats** aparecerá depois.
2. Pergunte ao aplicativo como as sessões funcionam:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na visualização da conversa. Você verá que cada sessão é executada em uma worktree isolada do Git — isso permite executar vários agentes em paralelo sem conflito entre alterações. Você pode continuar a conversa ou iniciar outro chat quando quiser.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou seu projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar na sua conta do GitHub.
- adicionar um projeto a partir do repositório no GitHub.
- conhecer o espaço de trabalho e localizar o backlog criado pelo modelo em **Issues**.
- usar uma conversa rápida para fazer uma pergunta simples.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] e exibirá uma avaliação por estrelas nos cards dos jogos.

## Recursos

- [Introdução ao aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
