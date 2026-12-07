---
title: "Lição 8 - Criar e mesclar o PR da funcionalidade"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes em conjunto; depois, crie um PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações das instruções e da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora, você revisará tudo em conjunto e abrirá um pull request. Você fez o merge do PR das avaliações por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Em geral, separaríamos a funcionalidade, as atualizações das instruções e da skill e o agente de QA em alguns PRs. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma sessão e branch e incluiremos o trabalho inteiro neste PR.

Nesta lição, você vai:

- conhecer o Agent Merge e como ele automatiza o ciclo de vida do merge;
- inspecionar o PR completo da funcionalidade e as evidências de verificação;
- autorizar o Agent Merge somente depois da revisão e confirmar o merge do PR.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora, a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização de merge sob o controle da pessoa desenvolvedora.

## Conheça o Agent Merge

O **Agent Merge** automatiza o trabalho necessário para integrar um pull request no aplicativo GitHub Copilot. Quando você o habilita, a sessão do aplicativo lê o PR e resolve o que está impedindo o merge — corrige verificações de integração contínua (CI) que falharam, responde a comentários de revisão e faz rebase quando necessário — e faz o merge assim que o GitHub permite. O processo é executado em segundo plano, continua mesmo que o aplicativo seja reiniciado e é desativado quando o PR é mesclado.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode cuidar desse processo, mas ainda precisa de autorização explícita para editar código e fazer merge. Revise as ações permitidas e o trabalho antes de conceder permissão para fazer merge.

## Use o Agent Merge para gerenciar o PR

Com todo o código criado e revisado, vamos deixar o Agent Merge gerenciar o PR.

1. No seletor de agentes, selecione **Default agent**.
2. Selecione a seta ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Selecionar a opção no menu, por si só, não inicia a operação.

O processo do Agent Merge começa. Ele vai:

- criar o pull request com título e descrição;
- incluir a issue relacionada na descrição se a sessão tiver sido iniciada a partir de uma issue;
- fazer rebase ou resolver possíveis conflitos com a branch de destino;
- acompanhar o processo de CI para confirmar que todas as verificações passaram;
- acompanhar comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e fazer alterações para resolvê-los;
- opcionalmente, fazer merge automático do PR quando tudo estiver aprovado.

Vamos permitir que o Agent Merge também faça o merge do PR quando todas as verificações forem aprovadas.

5. Antes de conceder permissão para fazer merge, revise o diff do PR e as evidências de verificação.
6. Selecione a seta ao lado de **Agent Merge**.
7. Confirme que a opção **Merge pull request** está marcada.
8. Peça explicitamente ao agente para fazer o merge:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Acompanhe o processo e resolva quaisquer impedimentos informados. Antes de continuar, confirme que o status do PR é **Merged**. A permissão de merge habilitada ou um agente em execução não confirma que o merge foi concluído.

> [!IMPORTANT]
> O Agent Merge não ignora proteções do repositório nem permissões ausentes. Resolva esses impedimentos antes de continuar.

## Resumo e próximos passos

Você automatizou várias etapas do desenvolvimento: geração, teste e validação do código e, agora, o processo do pull request. Nesta lição, você:

- conheceu o Agent Merge e como ele automatiza o ciclo de vida do merge;
- inspecionou o PR completo da funcionalidade e as evidências de verificação;
- autorizou o Agent Merge somente após a revisão e confirmou que o PR foi mesclado.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma maneira mais rica de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
