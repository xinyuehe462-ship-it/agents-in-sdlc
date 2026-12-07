---
title: "Lição 2 - Adicionar avaliações por estrelas: uma melhoria rápida"
description: "Inicie sua primeira sessão de agente no aplicativo GitHub Copilot, faça uma pequena alteração nos cards de jogos e mescle-a como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Agora que você conheceu o espaço de trabalho e usou uma conversa rápida, é hora de iniciar uma **sessão de agente** e fazer sua primeira alteração no projeto. Você começará com algo pequeno: os dados dos jogos já incluem uma avaliação por estrelas, mas os cards da página inicial ainda não a exibem. Peça ao agente para mostrar a avaliação, revise a alteração e faça o merge como seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma sessão de agente e conhecer sua estrutura;
- pedir ao agente que faça uma alteração pequena e específica no projeto;
- revisar a alteração na visualização de diff do espaço de trabalho;
- executar o aplicativo localmente e confirmar a alteração no navegador;
- abrir e mesclar seu primeiro pull request.

## Cenário

Cada jogo da Tailspin Toys pode ter uma avaliação por estrelas, que já aparece na página de detalhes do jogo. Os cards da página inicial, porém, mostram apenas o título, a categoria, a editora e a descrição. Como exercício inicial, você pedirá ao agente que exiba em cada card a avaliação existente — uma alteração pequena e independente, ideal para sua primeira sessão.

## Como funciona uma sessão

Uma **sessão** é uma conversa com um agente executada em um espaço de trabalho isolado. Cada sessão tem seu próprio **worktree Git e branch**, o que permite executar várias sessões ao mesmo tempo — uma para adicionar uma funcionalidade e outra para corrigir um bug, por exemplo — sem conflito entre alterações. As sessões aparecem na barra lateral, agrupadas por repositório; selecione uma para alternar para ela.

Em uma sessão, você verá a **conversa** com o agente, a **atividade das ferramentas** durante a exploração e edição de arquivos e a lista de **arquivos alterados** com seus diffs.

## Inicie uma sessão e solicite a alteração

Vamos iniciar uma nova sessão para explorar o projeto e implementar a funcionalidade. Durante a [configuração do aplicativo][prior-lesson], você adicionou o projeto a partir do repositório do GitHub. Agora, criaremos uma sessão para esse repositório.

1. Abra ou volte ao aplicativo GitHub Copilot.
2. Na parte superior da barra lateral, selecione **+** para iniciar uma sessão.
3. Selecione `tailspin-toys` como repositório.
4. Abaixo do campo de prompt, escolha uma **nova árvore de trabalho** e o modo **Interactive**. Use este prompt:

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. Pressione <kbd>Enter</kbd> para enviar o prompt.

O aplicativo Copilot começa criando um novo worktree, uma cópia isolada do projeto. Em seguida, explora o projeto, localiza os arquivos que precisam ser alterados e cria o código necessário. Você adicionou uma funcionalidade com o aplicativo Copilot.

## Revise o diff

Todas as alterações geradas por IA devem ser revisadas antes do merge, mesmo as pequenas. Vamos examinar as alterações no aplicativo Copilot.

1. No canto superior direito, selecione **Toggle review panel**. No painel que abrir, selecione **Changes** para ver os arquivos alterados e seus diffs.

    ![Barra de ferramentas superior do aplicativo GitHub Copilot, com uma seta para o botão Toggle review panel à direita de Create PR](../../../_images/app-2-review-panel.png)

2. Você deverá ver código adicionado a `GameCard.astro`, o arquivo usado para exibir os detalhes dos jogos. Deve ser semelhante ao exemplo: um bloco pequeno que mostra a avaliação quando disponível e usa `No rating yet` quando `starRating` é `null`.

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Como todas as ferramentas de IA generativa, o Copilot é probabilístico, não determinístico. O código exato pode variar, mas deve ser semelhante.

## Verifique as alterações

Revise os resultados das verificações automatizadas do agente antes de abrir o navegador. Confirme que os testes cobrem tanto `starRating` numérico quanto a alternativa `null`. Uma dependência ausente ou uma verificação ignorada não significa aprovação; revise qualquer pedido de instalação antes de aprová-lo.

Não basta ler o código e presumir que ele funciona. Vamos pedir ao Copilot para abrir o site em um canvas de navegador integrado ao aplicativo.

> [!TIP]
> Um canvas é um widget interativo disponível dentro do aplicativo Copilot. Você explorará canvases personalizados e criará um mais adiante; por enquanto, usará o canvas de navegador integrado.

1. Use este prompt para pedir ao Copilot que inicie o aplicativo e abra a página no canvas de navegador:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. Em alguns instantes, o aplicativo será iniciado e uma janela do navegador aparecerá dentro do aplicativo Copilot.
3. Confirme que os cards com avaliação exibem o valor de zero a cinco.
4. Quando terminar, peça ao Copilot que encerre o servidor de desenvolvimento e feche o canvas:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Abra e mescle seu primeiro pull request

Você criou a funcionalidade. Agora, abra um pull request (PR) para mesclar o código na base existente.

1. No canto superior direito, selecione **Create PR**.
2. Se solicitado, selecione **Sign in with your browser** e siga as instruções de autenticação.
3. Se o Copilot explicar que a política do repositório exige uma issue correspondente antes da criação do PR, confirme que ele deve seguir esse processo.
4. O Copilot criará o PR.
5. Selecione o indicador **PR** acima da conversa para abrir o PR no painel de revisão. Revise-o conforme necessário.
6. Quando estiver tudo pronto, selecione **Ready to merge**.
7. Na nova janela, selecione **Merge pull request** para mesclar o PR.

## Resumo e próximos passos

Parabéns! Você entregou sua primeira alteração com o aplicativo GitHub Copilot. Nesta lição, você:

- iniciou uma sessão de agente e conheceu sua estrutura;
- orientou o agente a fazer uma alteração pequena e específica nos cards;
- revisou a alteração na visualização de diff do espaço de trabalho;
- executou o aplicativo e confirmou a avaliação por estrelas no navegador;
- abriu o PR 1, revisou as verificações e fez o merge explicitamente.

Em seguida, você [começará pela issue de filtragem e usará os modos Plan e Autopilot][next-lesson] para criar uma funcionalidade maior.

## Recursos

- [Trabalhar com sessões de agente no aplicativo GitHub Copilot][agent-sessions]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]
- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#instale-e-configure-o-aplicativo-github-copilot
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
