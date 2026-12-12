---
title: "Lição 8 - Crie e mescle o PR da funcionalidade"
description: "Revise filtragem, instruções, atualização da skill, perfil de QA e testes; depois crie um PR e use Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma branch. Revise tudo em conjunto e abra um pull request. Você mesclou o PR de avaliações por estrelas manualmente; desta vez, deixe o **Agent Merge** gerenciar o processo.

> [!NOTE]
> Em geral, a funcionalidade, as instruções, a skill e o agente de QA seriam enviados em alguns PRs separados. Para simplificar o workshop, todo o fluxo de filtragem e qualidade está na mesma conversa e branch.

Nesta lição, você vai:

- conhecer o Agent Merge e como ele automatiza o ciclo de vida da mesclagem.
- inspecionar as alterações e evidências de verificação.
- criar o PR de filtragem.
- habilitar o Agent Merge após a revisão e confirmar a mesclagem.

## Cenário

Durante o fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar a funcionalidade. Agora, a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização de mesclagem sob controle da pessoa desenvolvedora.

## Conheça o Agent Merge

O **Agent Merge** automatiza o trabalho necessário para concluir um pull request. Quando habilitado, o Copilot resolve bloqueios do PR, como verificações de integração contínua (CI) com falha, comentários de revisão e necessidade de rebase. Depois, habilita a mesclagem automática do GitHub quando o repositório permite.

Até agora, você selecionou **Merge pull request** manualmente. Revise o trabalho e confirme que está pronto antes de habilitar o Agent Merge.

## Use o Agent Merge para gerenciar o PR

1. Volte ao Codespace.
2. Abra o diálogo de agente com `/agent`.
3. Selecione **Default** e pressione <kbd>Enter</kbd>.
4. Crie um PR com `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará a integração contínua. Quando as verificações passarem, ele fará a mesclagem.
7. Confirme que o Copilot informa algo semelhante a "PR #14 was squash-merged successfully."

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteção de branch, filas de mesclagem, configurações do repositório ou permissões ausentes. Se houver um bloqueio, leia o motivo e conclua manualmente a mesclagem revisada quando o repositório permitir.

## Resumo e próximas etapas

Você automatizou etapas do processo de desenvolvimento: geração de código, testes e validação e gerenciamento do pull request. Você conheceu o Agent Merge, inspecionou as alterações e evidências, criou o PR de filtragem e autorizou o Agent Merge após a revisão.

Em seguida, [explore outros comandos slash úteis do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar pull requests com Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
