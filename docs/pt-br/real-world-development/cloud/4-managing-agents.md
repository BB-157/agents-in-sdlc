---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nas últimas lições, você pediu ao agente de nuvem do Copilot para executar três tarefas de melhoria da experiência e adicionar funcionalidades. Embora o agente trabalhe de forma assíncrona e autônoma, é importante acompanhar essas tarefas.

Há várias ferramentas para gerenciar as tarefas atribuídas ao agente de nuvem, incluindo a [página de agentes][agents-page] no GitHub.com. Nesse centro de controle, você vê as tarefas com pull requests abertos, examina as operações executadas e orienta uma sessão em andamento.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do agente de nuvem.
- orientar uma sessão em andamento para solicitar outra funcionalidade.

## Cenário

Depois de atribuir ao agente a criação de um modo de alto contraste, a equipe percebeu que também seria útil adicionar um modo claro. Como o agente já estava atualizando o estilo do site e adicionando alternadores, você orientará o trabalho para incluir os dois modos.

## Revise as tarefas do agente de nuvem do Copilot

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Examine as tarefas nas áreas principal e lateral. Você deve encontrar as tarefas que atribuiu, incluindo:
   - atualização da documentação da base de código.
   - geração de APIs para modificar jogos.
   - adição do modo de alto contraste ao site.
3. Selecione uma tarefa em andamento e examine as operações executadas, como obter o código, configurar o ambiente e os servidores MCP e concluir a tarefa.

> [!NOTE]
> As etapas exibidas variam de acordo com o estado do trabalho e a abordagem do Copilot.

4. Observe também o painel de pull request à direita, que mostra o PR e os arquivos alterados.

## Oriente o agente de nuvem

Peça ao Copilot para incluir um alternador para o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão que está implementando o modo de alto contraste. O título varia de acordo com o nome usado pelo Copilot e o estado atual do trabalho.

    ![Sessão de acessibilidade no centro de controle](../../../_images/ex6-accessibility-session.png)

2. Aguarde até que a sessão conclua a configuração e comece o trabalho.
3. Na caixa de diálogo **Steer active session while Copilot is working**, envie este prompt:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Tarefa do agente de nuvem com a caixa de diálogo de orientação destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece a solicitação e a incorpora ao trabalho.

## Deixe o Copilot trabalhar

O Copilot incorporará a solicitação atualizada depois de concluir a etapa em andamento. Isso pode levar alguns minutos; aproveite para refletir sobre o que aprendeu.

## Resumo e próximas etapas

Você explorou a página de agentes do Copilot, o centro de controle para acompanhar e orientar tarefas do agente de nuvem. Nela, você acompanha tarefas ativas e concluídas, revisa o trabalho e redireciona sessões em andamento.

Você aprendeu:

- a monitorar tarefas do agente de nuvem no centro de controle.
- a redirecionar uma sessão em andamento para solicitar outra funcionalidade.

Em seguida, [itere sobre os pull requests do Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
