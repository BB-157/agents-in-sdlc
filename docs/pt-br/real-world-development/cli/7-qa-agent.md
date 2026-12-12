---
title: "Lição 7 - Crie e use um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar a filtragem no navegador. Agora, combine esses recursos em um agente personalizado com um processo de QA definido.

Nesta lição, você vai:

- explorar como um agente personalizado usa instruções, skills e ferramentas MCP.
- criar e inspecionar um perfil reutilizável de garantia de qualidade.
- selecionar o agente de QA e revisar as conclusões com base na issue de filtragem.

## Cenário

A Tailspin Toys quer revisar requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir um pull request. Um agente personalizado pode coordenar esse processo e gerar um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot, definida em um perfil Markdown. O perfil descreve a finalidade, as instruções e as ferramentas disponíveis. Neste workshop, você definirá a função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

As personalizações têm funções diferentes: as instruções do repositório descrevem os padrões da equipe; a skill `quality-checks` reúne verificações repetíveis; o Playwright MCP oferece ferramentas de navegador; e o perfil de QA orienta o Copilot a avaliar requisitos e relatar resultados. O perfil não substitui esses recursos nem exige outra conversa.

## Crie o perfil de QA

Antes de abrir o PR da funcionalidade, peça ao Copilot para criar um perfil reutilizável de QA, com as verificações e os limites que deve respeitar.

1. Volte ao Codespace e confirme que a conversa de filtragem está no modo Interactive.
2. Peça ao agente padrão:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecione o perfil

Revise o perfil antes de usar o novo agente para garantir que ele capturou o processo e os limites desejados.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. `description` é obrigatório; `name` é opcional, mas fornece um nome de exibição claro.
3. Confirme que o perfil começa pelos requisitos, segue as instruções, executa a skill `quality-checks` e usa Playwright MCP.
4. Confirme que o agente apresenta evidências, pede autorização antes de alterar código de implementação e não confirma alterações nem abre PRs.
5. Se faltar alguma responsabilidade ou limite, peça ao agente padrão para revisar o perfil.

## Execute o QA com base na issue

O Copilot CLI carrega agentes do projeto no início da conversa. Retome a conversa de filtragem e selecione QA para usar a issue e as decisões de planejamento existentes.

1. Ative o agente:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como o agente acabou de ser criado, ele talvez não apareça na lista. O comando acima o ativará.

2. Peça ao agente:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Leia o relatório quando o agente concluir.

## Resumo e próximas etapas

Você criou uma função especialista reutilizável e revisou o trabalho dela. Você explorou como um agente personalizado usa instruções, skills e ferramentas MCP, criou e inspecionou um perfil de QA e analisou os resultados com base na issue.

Agora você tem a implementação, a atualização da skill, o perfil de QA, os testes e o relatório de verificação prontos para revisão. Em seguida, [reúna tudo no PR da funcionalidade e use Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
