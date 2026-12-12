---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Muitas organizações enfrentam dívida técnica: problemas de segurança não resolvidos, código legado que precisa de atualização ou solicitações que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele cria um pull request de rascunho para revisão por uma pessoa. Assim, você pode delegar tarefas repetitivas, acelerar o desenvolvimento e se concentrar em questões mais abrangentes.

Neste exercício, você explorará:

- como personalizar o ambiente de geração de código.
- como garantir que as operações sejam realizadas com segurança.
- a importância de delimitar claramente as issues.
- como atribuir issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver parte da dívida técnica. A documentação da primeira versão do site está ausente; como primeira etapa, a equipe quer comentários TSDoc em todas as funções exportadas.

A equipe de design também quer facilitar a descoberta de jogos. A página de detalhes de cada jogo deve mostrar outros títulos da mesma categoria para que as pessoas continuem explorando. Por enquanto, a equipe precisa de algo que possa usar para testes de aceitação da experiência. Esse trabalho está bloqueado, mas há issues de prioridade maior.

Esses são exemplos de tarefas que podem ser adiadas. O agente de nuvem do Copilot pode executá-las de forma assíncrona enquanto você trabalha em outras tarefas; depois, você revisa os resultados.

## Conheça o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) executa tarefas em segundo plano, de forma semelhante a uma pessoa desenvolvedora. Você pode, por exemplo, [atribuir uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request de rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode acompanhar a sessão durante ou depois da execução. Quando a solução estiver pronta para revisão, o Copilot marcará você no pull request.

## A importância de instruções bem delimitadas

O GitHub Copilot não elimina a necessidade de pensar. Até tarefas aparentemente simples têm complexidades; por isso, [delimite cuidadosamente o trabalho do agente de nuvem][cloud-agent-best-practices]. Trate-o como uma pessoa parceira de programação: trabalhe por etapas, aprenda, experimente e adapte. Os fundamentos do desenvolvimento de software continuam os mesmos.

## Instruções personalizadas neste repositório

Em lições anteriores, você conheceu as instruções personalizadas e como elas orientam o Copilot. Se já concluiu o exercício prático sobre instruções personalizadas, você viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para examiná-lo. Antes de atribuir trabalho ao agente de nuvem, leia os arquivos de instruções do repositório, sem editá-los, para depois identificar seus efeitos.

Abra os arquivos a seguir na interface web do GitHub ou em um codespace que já esteja em execução:

- `.github/copilot-instructions.md` — examine **Code standards**, principalmente as expectativas para convenções de TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que aplica as instruções a arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao agente de nuvem, observe se o pull request inclui comentários TSDoc, segue as convenções de TypeScript e contém cabeçalhos de comentários. Essas orientações vêm dos arquivos de instruções; a lição sobre revisão dos PRs retomará esse tópico.

## Configure o ambiente de desenvolvimento do agente

Criar código normalmente exige um ambiente específico e scripts de configuração, independentemente de quem esteja trabalhando. O agente de nuvem executa essas tarefas de forma semelhante a uma pessoa engenheira de software.

O agente de nuvem usa [GitHub Actions][github-actions] para preparar o ambiente. Você pode personalizá-lo com um [fluxo de configuração][setup-workflow] no arquivo `.github/workflows/copilot-setup-steps.yml`, executado antes do início do trabalho. Isso dá ao agente acesso às ferramentas e dependências necessárias. O fluxo deste laboratório já foi configurado para instalar Node.js e dependências, baixar navegadores para testes de ponta a ponta e preparar o banco de dados SQLite migrado e preenchido da aplicação Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões mínimas necessárias para *suas etapas*. O Copilot receberá um token próprio para as operações dele.
    permissions:
      # Para clonar o repositório durante a configuração, por exemplo, para instalar dependências, você precisa da permissão `contents: read`. Se não clonar o repositório nas etapas de configuração, o Copilot fará isso automaticamente depois que elas forem concluídas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do front-end/aplicativo - Node.js (o aplicativo inteiro agora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migre e preencha o banco de dados SQLite local para que compilações e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo segue o formato dos outros fluxos de trabalho do GitHub:

- Ele contém um único job, `copilot-setup-steps`, executado no GitHub Actions antes de o Copilot começar a trabalhar no pull request.
- O gatilho `workflow_dispatch` permite executar o fluxo manualmente na guia **Actions** para testá-lo.

## Adicione documentação

Muitos projetos têm documentação desatualizada ou inexistente. Essa dívida técnica reduz a produtividade e dificulta a manutenção e a integração de pessoas novas à equipe. O Copilot pode criar documentação em segundo plano, e você revisará o trabalho em uma lição futura.

1. Em uma nova guia do navegador, acesse seu repositório no github.com.
2. Selecione **Issues** e, em seguida, **New issue** para abrir a caixa de diálogo de nova issue.
3. Selecione **Blank issue**.
4. Defina **Title** como `Code lacks documentation`.
5. Defina **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. Selecione **Create** para criar a issue.
7. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

    ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

8. Selecione **Assign**.

    ![Detalhes da atribuição do Copilot](../../../_images/ex4-assign-copilot-details.png)

9. Selecione a guia **Pull Requests** e abra o novo pull request, com título semelhante a `[WIP]: Code lacks documentation`. Se ele ainda não aparecer, aguarde um ou dois minutos e atualize a janela do navegador.
10. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

> [!NOTE]
> A lista de tarefas pode levar alguns minutos para aparecer no PR. O Copilot está preparando o ambiente por meio do fluxo de trabalho descrito anteriormente, analisando o projeto e definindo uma abordagem.

11. Revise a lista e as tarefas que serão concluídas.
12. Role a linha do tempo do pull request e procure uma atualização indicando que o Copilot começou a trabalhar na issue.
13. Selecione **View session**.

    ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a página para ver o indicador de status atualizado.

14. Acompanhe a sessão ao vivo e veja como o Copilot explora o código, entende o estado do projeto, planeja a abordagem e cria código.

O trabalho pode levar alguns minutos. Um dos objetivos do agente de nuvem é executar tarefas de forma assíncrona para que você possa se concentrar em outras atividades. Aproveite essa possibilidade: atribua outra tarefa ao agente e continue desenvolvendo.

## Adicione uma seção de jogos relacionados

O agente de nuvem permite dividir o trabalho: enquanto ele implementa uma funcionalidade, você pode se concentrar em outra tarefa.

1. Volte ao repositório no github.com.
2. Selecione **Issues** e **New issue** para abrir a caixa de diálogo de nova issue.
3. Selecione **Blank issue** para usar o template em branco.
4. Defina **Title** como `Show related games on the game details page`.
5. Defina **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

6. Selecione **Create** para criar a issue.
7. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

    ![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

8. Selecione **Assign**.

Logo depois, você deverá ver o emoji 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando nela.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot está trabalhando diligentemente na segunda solicitação. Assim como uma pessoa engenheira de software, o agente de nuvem não precisa de acompanhamento constante; revise o trabalho quando estiver concluído. Agora, volte sua atenção para a criação e o uso de agentes personalizados.

## Resumo e próximas etapas

Você explorou o [agente de nuvem do GitHub Copilot][copilot-agents]. Ele executa issues de forma assíncrona para ajudar a resolver dívida técnica, criar funcionalidades ou migrar código entre frameworks.

Você aprendeu:

- a personalizar o ambiente de geração de código.
- a garantir que operações sejam realizadas com segurança.
- a delimitar issues.
- a atribuir issues ao Copilot.

Enquanto o agente trabalha, você pode criar e usar agentes personalizados. O agente de nuvem também pode usar [servidores MCP][cloud-agent-mcp] e instruções personalizadas.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
