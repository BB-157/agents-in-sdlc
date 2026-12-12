---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o GitHub Copilot explora o código, propõe alterações, edita arquivos e executa comandos. Como o trabalho acontece em tempo real na sua máquina, o Copilot Chat no VS Code mostra as chamadas de ferramentas e as edições. Você pode revisar diffs, aceitar ou rejeitar alterações e orientar a conversa sem sair do editor.

Neste exercício, você vai:

- monitorar em tempo real o trabalho do agente de acessibilidade.
- revisar e aceitar as edições propostas.
- orientar o agente durante a sessão para adicionar um alternador para o tema claro.

## Cenário

O agente personalizado de acessibilidade do [Exercício 4][previous-lesson] está implementando o modo de alto contraste. A equipe também pediu um modo claro para pessoas que consideram o tema padrão escuro demais. Em vez de começar uma nova conversa, você ampliará o trabalho na sessão existente.

## Monitore o progresso do Copilot

Na exibição Copilot Chat, você pode acompanhar cada etapa, incluindo arquivos explorados, comandos executados e edições propostas. Cada edição aparece com um diff e controles **Keep** e **Undo**.

1. Volte à exibição Copilot Chat do Exercício 4.
2. Role a conversa para acompanhar as chamadas de ferramentas, leituras e edições de arquivos e comandos do terminal.
3. Para cada diff, selecione **Keep** para aceitar a alteração ou **Undo** para revertê-la.
4. Abra **Files changed** na parte superior do chat para revisar todos os arquivos alterados.

> [!NOTE]
> Se uma ferramenta solicitar permissão, por exemplo, para executar um comando no terminal, o agente aguardará sua aprovação em **Allow**. Aprove somente comandos que você considerar seguros.

5. Aguarde a conclusão do modo de alto contraste e leia o resumo das alterações.

## Oriente o agente para adicionar o modo claro

Como a conversa continua na mesma sessão, o agente mantém o contexto do trabalho anterior, incluindo os componentes alterados, a abordagem de estilo e o padrão de armazenamento local. Agora, você adicionará um alternador para o tema claro:

1. Na entrada do Copilot Chat, envie:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente examinará as alterações existentes e proporá as mudanças para o modo claro.
3. Revise cada diff e selecione **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, como refatorar os alternadores de forma inadequada, interrompa-o com **Stop** e envie uma orientação complementar.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que recomeçar. Peça ajustes específicos, como simplificar o CSS usando variáveis em vez de duplicar seletores; corrija a abordagem, por exemplo, integrando o tema claro ao painel de configurações existente em vez de adicionar um terceiro alternador; ou amplie o escopo para incluir atalhos de teclado para os dois alternadores.

## Revise o conjunto de alterações

Antes de confirmar o trabalho:

1. Abra a exibição **Source Control** no VS Code.
2. Revise todos os arquivos alterados, incluindo componentes Astro, estilos e testes.
3. Examine os diffs e confirme que as práticas de acessibilidade do agente foram seguidas: atributos ARIA, navegação pelo teclado, HTML semântico e persistência no armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel Source Control. Você as publicará na próxima lição.

## Resumo e próximas etapas

Você monitorou e orientou uma sessão em andamento, revisando edições, aceitando ou rejeitando alterações e enviando solicitações complementares sem perder o contexto.

Você aprendeu:

- a monitorar o trabalho de um agente em tempo real.
- a aceitar e rejeitar edições individuais.
- a orientar uma sessão em andamento com prompts complementares.

Na [próxima lição][next-lesson], publique o trabalho de acessibilidade em um pull request e revise as alterações do agente personalizado.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
