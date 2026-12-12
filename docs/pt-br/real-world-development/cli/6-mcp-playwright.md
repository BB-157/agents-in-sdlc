---
title: "Lição 6 - Valide a funcionalidade com Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar a filtragem no navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escrever código envolve mais do que apenas programar. É necessário trabalhar com dados, serviços externos e automações adicionais disponíveis para o Copilot. Os servidores MCP ampliam o Copilot CLI com ferramentas e serviços.

Nesta lição, você vai:

- conhecer o Model Context Protocol (MCP) e como o Copilot CLI o usa.
- adicionar o servidor Playwright MCP, se ainda não estiver disponível.
- pedir ao agente para controlar um navegador e explorar a funcionalidade de filtragem.

## Cenário

Testes unitários e de ponta a ponta são importantes, mas validar alterações na interface exige interagir com ela. Com o Playwright MCP, o Copilot pode usar o site como uma pessoa usuária e verificar o comportamento.

## O que é o Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem em tempo real com ferramentas e serviços externos, obtenham informações atualizadas e executem ações em seu nome.

Um servidor MCP faz a ponte entre o agente e essas ferramentas e recursos. Exemplos:

- **[Servidor MCP do GitHub][github-mcp]**: acesso a APIs para gerenciar repositórios, issues e pull requests.
- **[Servidor Playwright MCP][playwright-mcp-server]**: automação de navegador com Playwright.

Há muitos outros servidores MCP. O GitHub mantém um [registro MCP][mcp-registry] para facilitar a descoberta e as contribuições.

> [!CAUTION]
> Trate servidores MCP como qualquer dependência. Revise o código-fonte, verifique quem os publica e avalie as implicações de segurança antes de usar um servidor.

## Adicione o servidor Playwright MCP

Se o Playwright MCP ainda não estiver disponível, adicione-o para que o Copilot possa interagir com o site.

> [!NOTE]
> Se o Playwright MCP já estiver configurado no Copilot CLI, ignore estas etapas e continue.

1. Volte ao Codespace.
2. No Copilot CLI, digite:

   ```plaintext
   /mcp add
   ```

3. Para o nome, digite `playwright` e pressione <kbd>Tab</kbd>.
4. Confirme o tipo de servidor **STDIO** com <kbd>Enter</kbd> e pressione <kbd>Tab</kbd>.
5. No diálogo **Command**, digite:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Salve o novo servidor com <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux).
7. Pressione <kbd>Esc</kbd> para sair do diálogo MCP.

## Peça ao Copilot para explorar a funcionalidade com Playwright

Peça ao Copilot para usar o servidor MCP e validar o comportamento:

1. Envie:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Normalmente, o Copilot identifica sozinho qual servidor MCP usar. Ainda assim, mencionar o Playwright ajuda a direcioná-lo e pode tornar os resultados mais consistentes.

2. Observe as etapas executadas no navegador.
3. Leia o relatório e confirme que o comportamento está correto.

O Copilot iniciará o servidor, usará o Playwright para interagir com o site, encerrará o servidor e apresentará um relatório.

## Resumo e próximas etapas

Você usou o servidor Playwright MCP para explorar a funcionalidade em um navegador real a partir do Copilot CLI. Você conheceu MCP, adicionou o servidor, se necessário, e pediu ao agente para explorar a filtragem.

Em seguida, [crie um agente personalizado de QA][next-lesson] para reunir a skill e as ferramentas do navegador em um papel especialista.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Playwright MCP da Microsoft][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
