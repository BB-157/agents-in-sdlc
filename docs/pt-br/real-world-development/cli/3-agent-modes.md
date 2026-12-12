---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use Plan para acordar uma abordagem, Autopilot para implementar a filtragem de uma issue e Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você começou adicionando uma pequena funcionalidade ao projeto. Alterações maiores exigem um processo mais robusto. O GitHub Copilot CLI foi criado para funcionar com o fluxo existente da organização, ajudando a criar as coisas certas da maneira certa. Esta é a primeira de várias lições em que você seguirá um processo típico de desenvolvimento com agentes: começará por uma issue para criar uma funcionalidade, validará o código e o comportamento e, por fim, fará a mesclagem no projeto.

> [!NOTE]
> Você usará a mesma conversa e branch durante o fluxo da funcionalidade. Normalmente, arquivos diferentes poderiam usar branches ou PRs separados; aqui, o fluxo foi simplificado para destacar os conceitos.

Nesta lição, você vai:

- iniciar uma conversa do Copilot a partir de uma issue do GitHub.
- definir requisitos no modo Plan.
- implementar a funcionalidade no modo Autopilot.
- revisar o código.
- validar manualmente a funcionalidade em um navegador encaminhado.

Nas próximas lições, você atualizará instruções do repositório, personalizará a skill `quality-checks`, adicionará validação MCP, criará um agente de QA e abrirá o PR da funcionalidade.

## Cenário

O catálogo da Tailspin Toys está crescendo e as pessoas precisam filtrar jogos por categoria e editora. A issue do backlog descreve a funcionalidade, mas decisões como combinar categorias precisam ser acordadas antes de escrever código. Use o modo Plan para decidir a abordagem e depois autorize uma implementação delimitada com Autopilot.

## Contexto

O uso de agentes de programação com IA não altera os fundamentos do desenvolvimento. Um fluxo comum é:

1. Começar por uma issue que descreva o trabalho.
2. Planejar o que será criado.
3. Criar e revisar o código.
4. Executar testes.
5. Validar manualmente a funcionalidade.
6. Criar um pull request (PR).
7. Depois da revisão e da integração contínua, mesclar o código.

> [!NOTE]
> Os detalhes variam de acordo com a equipe e a organização, mas muitos fluxos seguem essa sequência.

Esse processo ajuda a garantir que o código gerado por IA atenda aos requisitos e passe pelas mesmas verificações que o código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla o nível de autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar:

- **Interactive**: você e o agente trabalham em conjunto; o agente sugere alterações e aguarda sua orientação.
- **Plan**: o agente cria um plano e não pode editar arquivos do projeto.
- **Autopilot**: o agente trabalha de forma autônoma, escreve código, executa testes e itera até considerar a tarefa concluída.

Comece no modo Plan, revise o plano e depois use Autopilot para implementá-lo.

## Comece pela issue

1. Volte ao Codespace e reinicie-o se estiver parado.
2. Confirme que o PR de avaliações por estrelas foi mesclado.
3. Abra um terminal, se necessário, usando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
4. Atualize `main` e crie uma branch:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para mostrar todas as issues.
8. Use as setas para selecionar **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e voltar à guia **Session**. O prompt começará com `#7` ou um número semelhante, que coloca a issue ou o PR no contexto.

## Planeje a filtragem

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para selecionar Plan. Confirme o indicador **Plan**.
2. Após a referência à issue, envie:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot explorará o projeto e proporá uma abordagem.

3. Durante o planejamento, o Copilot pode perguntar como a filtragem deve funcionar. Responda de acordo com suas preferências; não há respostas erradas.
4. Quando o plano estiver pronto, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandi-lo.
5. Examine o plano e peça revisões se ele não refletir suas decisões.

## Aprove o Autopilot

1. Selecione **Accept plan and build on autopilot (recommended)** ou a opção equivalente na sua versão.
2. Confirme que o indicador mostra **Autopilot**.
3. Acompanhe o Copilot implementar o plano e executar testes.

> [!NOTE]
> A aprovação pode iniciar a implementação imediatamente. Revise o plano primeiro. Se o Copilot relatar dependências ausentes ou conflito de porta, resolva o problema de configuração antes de considerar as verificações concluídas.

## Revise e verifique a implementação

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive. Confirme que o indicador de modo não mostra mais **Plan** nem **Autopilot**.
2. Digite `/diff` e examine a implementação e os testes da filtragem.
3. Compare o resultado com a issue e as decisões de planejamento.
4. Pressione <kbd>Esc</kbd> para sair do diff.
5. Revise as verificações do projeto e peça ao Copilot para corrigir falhas.

## Explore a nova funcionalidade

1. Peça ao Copilot para iniciar o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando a porta `4321` estiver disponível no Codespaces, selecione **Open in Browser**.
3. Teste os filtros de categoria, editora e as combinações acordadas no plano.
4. Confirme que a redefinição e os resultados vazios correspondem à issue e às suas decisões.
5. Volte ao Codespace e peça ao Copilot para parar o servidor.

## Resumo e próximas etapas

Você usou modos de conversa diferentes para criar e revisar a funcionalidade: iniciou uma conversa a partir de uma issue, definiu requisitos no Plan, implementou no Autopilot, revisou o código e validou o comportamento no navegador.

Em seguida, [use instruções personalizadas][next-lesson] para orientar como o código é gerado.

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
