---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] permitem criar assistentes de IA especializados em tarefas ou domínios do seu fluxo de desenvolvimento. Defina-os em arquivos Markdown na pasta `.github/agents` do repositório, com instruções, práticas recomendadas, padrões de código e conhecimento específico. As equipes podem criar agentes reutilizáveis, como um agente de acessibilidade que aplica as diretrizes [WCAG][wcag], um agente de segurança ou um agente de testes.

Os arquivos de agentes personalizados ficam na pasta `.github/agents` do projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a especialização e as instruções do agente.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] são definidos principalmente em arquivos Markdown e orientam uma IA a executar tarefas. A distinção mais simples é: o **agente personalizado** é o executor; as **skills** são ferramentas.

Agentes personalizados têm sua própria janela de contexto e podem orquestrar skills e outros agentes. Neste laboratório, um agente de acessibilidade revisará o site e poderá usar skills para executar testes ou gerenciar um fluxo de pull request.

> [!NOTE]
> Não há uma única forma correta de criar um agente. Teste e itere para encontrar o que funciona em seu ambiente e nos seus cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Com os agentes personalizados, você explorará:

- como agentes personalizados são definidos.
- como atribuir uma tarefa a um agente personalizado.

## O cenário

A Tailspin Toys quer tornar sua plataforma acessível a todas as pessoas, independentemente de suas capacidades ou preferências visuais. Pessoas usuárias relataram que o tema escuro é difícil de ler devido ao contraste insuficiente. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado.

Como a acessibilidade é crítica, você quer implementar esse recurso o mais rápido possível. Para isso, usará um agente personalizado.

## Revise o agente personalizado de acessibilidade

Um agente de acessibilidade já foi criado para você.

1. Abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com os campos `name` e `description`.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Examine as seções sobre responsabilidades, práticas recomendadas de acessibilidade, exemplos de HTML, CSS e JavaScript e erros comuns.

## Crie e atribua uma issue

A página de agentes é o centro de controle para trabalhar com agentes: nela, você pode atribuir tarefas ao agente de nuvem do Copilot, monitorar o trabalho e fornecer orientações adicionais. Atribua a ele uma tarefa para criar o modo de alto contraste.

1. Acesse seu repositório.
2. Selecione a guia **Issues** e, em seguida, **New issue**.
3. Selecione **Blank issue**.
4. Defina **Title** como `Add high contrast mode to website`.
5. Defina **Description** como:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

6. Selecione **Create**.
7. À direita, selecione **Assign to Copilot** e escolha **Accessibility agent** na lista de agentes personalizados.

    ![Atribuição do agente de nuvem com o agente personalizado Accessibility selecionado](../../../_images/ex5-select-custom-agent.png)

8. Selecione **Assign**. O Copilot começará a trabalhar em segundo plano.

## Resumo e próximas etapas

Você conheceu os [agentes personalizados][custom-agents], assistentes especializados que permitem transformar a experiência e os padrões da equipe em orientações reutilizáveis para o Copilot.

Você aprendeu:

- como agentes personalizados são definidos.
- como atribuir uma tarefa a um agente personalizado.

Enquanto o Copilot implementa o modo de alto contraste, [monitore e oriente a sessão do agente][next-lesson] pelo centro de controle.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar-se para usar agentes personalizados na organização][org-custom-agents]
- [Preparar-se para usar agentes personalizados na empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
