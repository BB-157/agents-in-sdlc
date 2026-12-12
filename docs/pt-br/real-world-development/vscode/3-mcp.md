---
title: "Exercício 3 - Teste sua funcionalidade com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo de agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar a funcionalidade de filtragem com o modo de agente. Antes de abrir um pull request, confirme se ela funciona no navegador. Conecte o **servidor Playwright MCP** para que o Copilot controle um navegador real e teste a funcionalidade. Depois, publique sua branch e abra o PR.

Neste exercício, você vai:

- conhecer o Model Context Protocol (MCP) e como servidores MCP ampliam as ferramentas do Copilot.
- adicionar o servidor Playwright MCP ao workspace.
- pedir ao Copilot para testar a filtragem manualmente no navegador.
- publicar a branch e abrir um pull request.

## O que é o Model Context Protocol (MCP)?

O modo de agente fica mais útil quando alcança ferramentas além do editor. O Model Context Protocol (MCP) é um padrão que permite ao agente se comunicar com ferramentas e serviços externos.

![Diagrama da interação do modo de agente com contexto, LLM e ferramentas, incluindo ferramentas de servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que agentes de IA acessem informações atualizadas por meio de recursos e executem ações em seu nome por meio de ferramentas. Um servidor MCP faz a ponte entre o agente e ferramentas ou serviços externos, gerenciando a comunicação com APIs existentes ou ferramentas locais, como pacotes NPM. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos que o agente pode acessar.

Alguns servidores MCP conhecidos:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: oferece acesso a APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Servidor Playwright MCP](https://github.com/microsoft/playwright-mcp)**: oferece automação de navegador com Playwright.

Há muitos outros servidores MCP. O GitHub mantém um [registro MCP](https://github.com/mcp) para facilitar a descoberta e as contribuições.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência. Revise cuidadosamente o código-fonte, verifique quem os publica e considere as implicações de segurança antes de usá-los. Use apenas servidores confiáveis e tenha cautela ao conceder acesso a recursos ou operações confidenciais.

## Revise a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace.

1. Abra `.vscode/mcp.json` no codespace.
2. Observe o servidor `github` já configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Essa entrada vem do template do projeto e permitiu que o Copilot lesse o backlog na lição anterior. Ela usa o [servidor MCP remoto do GitHub][remote-github-mcp-server], acessado por HTTP e autenticado na primeira utilização.

## Adicione o servidor Playwright MCP

O [servidor Playwright MCP][playwright-mcp-server] fornece ao Copilot um navegador controlável.

1. Em `.vscode/mcp.json`, adicione `playwright` junto com `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

Ao contrário do servidor remoto `github`, `playwright` é local: o VS Code o inicia com `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem uma janela visível, necessário em um codespace sem área de trabalho gráfica.

> [!NOTE]
> O projeto Tailspin Toys já usa Playwright nos testes de ponta a ponta, então o navegador normalmente já está instalado. Se o Copilot informar que não há navegador, peça para executar `npx playwright install chromium` e tente novamente.

## Inicie e confie no servidor

O VS Code inicia servidores MCP sob demanda. Na primeira vez que o Copilot precisar das ferramentas, o VS Code inicia o servidor e pede que você confirme se confia nele.

1. Em `.vscode/mcp.json`, selecione **Start** acima da entrada `playwright` para iniciar o servidor e confirmar a configuração.
2. Se o VS Code perguntar se você confia no servidor, revise a configuração e confirme para iniciá-lo.

Iniciá-lo manualmente é opcional. Se você não fizer isso, o VS Code iniciará o servidor quando o Copilot precisar das ferramentas.

## Teste a funcionalidade de filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot para testar a filtragem:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá um navegador pelo servidor Playwright MCP, executará as etapas e relatará o resultado. Compare o relatório aos critérios de aceitação da issue; se algo não estiver certo, faça perguntas de acompanhamento ou peça correções no código antes de abrir o pull request.

O Playwright MCP usa a [árvore de acessibilidade][playwright-mcp-server] da página, em vez de capturas de tela. O agente avalia elementos estruturados e rotulados, como botões, links e itens de lista, da mesma forma que tecnologias assistivas. Assim, uma verificação funcional rápida também serve como uma verificação básica de acessibilidade.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321`. Se o servidor de desenvolvimento estiver parado, inicie-o antes de enviar o prompt. Na primeira utilização, o Playwright MCP talvez precise baixar um navegador. Se isso ocorrer, peça para executar `npx playwright install chromium` e tente novamente.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publique a branch e crie um pull request

1. No codespace, abra o painel **Source Control** e revise as alterações do Copilot.
2. Prepare-as selecionando o ícone **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.

   ![Painel Source Control com as alterações](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch ao repositório.

## Crie o pull request

Peça ao Copilot para encontrar a issue associada e criar o PR:

1. No painel Copilot Chat, selecione **New Chat**.
2. No seletor de agentes, confirme que **Agent** está selecionado para permitir o uso das ferramentas do GitHub.
3. Envie:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Selecione **Continue** quando necessário para permitir que o Copilot reúna informações e execute operações. Na primeira utilização de uma ferramenta do GitHub, talvez seja necessário autenticar.
5. Quando o Copilot localizar a issue e criar o PR, abra o link para revisá-lo. **Não faça a mesclagem ainda.**

## Resumo e próximas etapas

Você conheceu o MCP e como servidores MCP ampliam as ferramentas do Copilot, adicionou o servidor Playwright MCP, usou-o para testar a filtragem manualmente no navegador e publicou a branch com um pull request.

Em seguida, [crie um agente personalizado][next-lesson] para automatizar tarefas específicas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Playwright MCP da Microsoft][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
