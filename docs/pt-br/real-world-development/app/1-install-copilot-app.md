---
title: "Lição 1 - Instalar o aplicativo GitHub Copilot"
description: "Instale o aplicativo GitHub Copilot, conecte o repositório criado a partir do modelo, conheça o espaço de trabalho e experimente uma conversa rápida."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

O **[aplicativo GitHub Copilot][about-copilot-app]** é um aplicativo para desktop voltado ao desenvolvimento com agentes. Criado com base no GitHub Copilot CLI, ele se integra ao GitHub para que repositórios, branches e pipelines de CI funcionem desde o início. O aplicativo foi projetado para fluxos de trabalho em que você orienta vários agentes em paralelo — cada um em seu próprio espaço de trabalho isolado — e automatiza tarefas repetitivas. Com o Node.js instalado e a cópia do projeto pronta, instale o aplicativo e conecte o repositório.

Nesta lição, você vai:

- instalar o aplicativo GitHub Copilot e entrar na sua conta;
- adicionar o projeto ao aplicativo usando o repositório do GitHub;
- conhecer o espaço de trabalho e o backlog criado pelo modelo;
- experimentar uma conversa rápida sobre o próprio aplicativo.

## Cenário

Sua equipe está adotando agentes de IA para trabalhar em um backlog crescente. O aplicativo Copilot oferece um único lugar para orientar esse trabalho: selecionar issues, executar agentes, revisar alterações e mesclar pull requests. Nesta lição, você instalará e conectará o aplicativo e aprenderá a iniciar uma conversa sobre o projeto.

> [!NOTE]
> É necessário ter um plano elegível do Copilot: Copilot Free, Copilot Student ou um plano pago (Pro, Pro+, Business ou Enterprise). No Copilot Business ou Enterprise, o administrador precisa manter habilitada a política **GitHub Copilot app**.

## Instale e configure o aplicativo GitHub Copilot

Para usar o aplicativo GitHub Copilot, primeiro instale-o. Há versões para Windows, macOS e Linux. Vamos instalar o aplicativo, autenticar e adicionar o repositório Tailspin Toys.

1. Em um navegador, abra a [página inicial do aplicativo GitHub Copilot][download-app].
2. Baixe o aplicativo para sua plataforma e instale-o conforme as instruções da página.
3. Abra o aplicativo.
4. Selecione **Sign in to GitHub** e siga as instruções para entrar com uma conta do GitHub.com ou do GHE.com. Se você usar o GitHub Enterprise Cloud com residência de dados, selecione **GitHub Enterprise Cloud** e informe seu host `*.ghe.com` quando solicitado.

   Se usar o GitHub Enterprise Server, conclua primeiro a integração com sua conta na nuvem. Em seguida, abra **Settings**, selecione **Accounts**, selecione **Add account** e escolha **GitHub Enterprise Server**. Siga as instruções para autorizar o aplicativo no navegador, conforme descrito no [guia de entrada do Enterprise Server][ghes-sign-in].

5. Se a integração oferecer a seleção de repositórios, selecione o repositório Tailspin Toys criado a partir do modelo. Você também pode ignorar essa etapa e adicionar o projeto depois.
6. Escolha um tema quando solicitado e conclua a configuração.
7. Procure seu repositório em **Sessions**, na barra lateral. Se ele já estiver listado, não é necessário adicioná-lo novamente.
8. Se o repositório ainda não estiver conectado, selecione **+** ao lado de **Sessions** para criar uma sessão e, em seguida, selecione **Add GitHub repository**. Informe o proprietário e o nome do repositório anotados na lição de pré-requisitos.
9. Confirme que o repositório aparece na barra lateral. No layout usado aqui, pastas de repositório, como `tailspin-toys`, ficam agrupadas em **Sessions**, com as sessões correspondentes abaixo de cada repositório.

## Conheça o espaço de trabalho

Com o projeto conectado, conheça as áreas da barra lateral:

- **New** — inicia uma nova sessão de conversa com o Copilot.
- **Pull requests** — mostra seus pull requests por meio da integração nativa com o GitHub. Navegue, filtre, confira o status de CI e revise PRs sem sair do aplicativo.
- **Issues** — mostra suas issues. Navegue e filtre a lista ou inicie uma sessão a partir de uma issue.
- **Automations** — tarefas de agente salvas, executadas em uma agenda ou sob demanda. Elas ajudam a gerenciar listas de tarefas, manutenção regular do projeto e outras atividades repetitivas. O resumo as sugere como próximo passo; elas não são um exercício adicional.
- **Customize** — adiciona recursos ao aplicativo Copilot, como servidores MCP, plug-ins e skills. Você usará esta área para configurar o MCP do Playwright.
- **Chats** — conversas rápidas para perguntas e ideias que não precisam de branch ou espaço de trabalho próprio. A seção aparece depois da primeira conversa. Se não estiver visível, selecione **+** ao lado de **Sessions** para iniciar uma conversa.
- **Sessions** — agrupa pastas de repositório e sessões de agentes. Selecione o nome do repositório, como `tailspin-toys`, para abrir a visualização do repositório ou selecione uma sessão para voltar à conversa. Cada sessão tem seu próprio espaço de trabalho isolado, permitindo executar várias ao mesmo tempo sem conflito. Você iniciará a primeira sessão ao adicionar avaliações por estrelas.

Você conhecerá melhor o espaço de trabalho ao longo do workshop.

> [!TIP]
> Em caso de dúvida, pergunte ao Copilot. Se não souber como fazer algo ou se algo é possível, peça orientação ao Copilot.

### Encontre o backlog criado pelo modelo

Quase todo projeto tem um backlog, e a Tailspin Toys não é exceção. Vamos explorar as issues criadas quando você usou o modelo.

1. Em **Sessions**, selecione a pasta do repositório Tailspin Toys, não uma sessão individual. Depois, na navegação superior do repositório, selecione **Issues**.
2. Procure estas issues pelo título, sem presumir seus números:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecione uma issue para ler os detalhes. Cada issue também pode iniciar uma sessão de agente. Você começará pela issue de filtragem depois de fazer uma pequena alteração inicial.

> [!NOTE]
> As listas de **Issues** e **Pull requests** são filtradas automaticamente para mostrar apenas itens dos repositórios adicionados ao aplicativo Copilot. Para ver itens de outros repositórios, adicione-os ao aplicativo.

## Experimente uma conversa rápida

Uma boa maneira de conhecer o aplicativo é perguntar sobre o próprio aplicativo. Uma **conversa rápida** permite fazer uma pergunta ou trocar ideias sem criar branch ou worktree, ideal para dúvidas pontuais que não precisam de uma sessão.

1. Na barra lateral, selecione **+** ao lado de **Chats** para abrir uma conversa. Se **Chats** ainda não estiver visível, selecione **+** ao lado de **Sessions** para iniciar a primeira conversa; **Chats** aparecerá depois.
2. Pergunte como funcionam as sessões do aplicativo:

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. Leia a resposta na visualização da conversa. Cada sessão usa seu próprio worktree Git isolado, o que permite executar vários agentes em paralelo sem conflito entre alterações. Você pode continuar a conversa ou começar outra quando quiser.

## Resumo e próximos passos

Parabéns! Você instalou o aplicativo GitHub Copilot, conectou o projeto e explorou o espaço de trabalho. Você aprendeu a:

- instalar o aplicativo e entrar no GitHub;
- adicionar um projeto usando seu repositório do GitHub;
- conhecer o espaço de trabalho e localizar o backlog criado pelo modelo em **Issues**;
- usar uma conversa rápida para fazer uma pergunta pontual.

Em seguida, você [iniciará sua primeira sessão de agente][next-lesson] para mostrar avaliações por estrelas nos cards de jogos.

## Recursos

- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Primeiros passos com o aplicativo GitHub Copilot][getting-started]
- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
