---
title: "Exercício 2 - Adicione funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até as atualizações mais simples de um aplicativo normalmente exigem alterações em vários arquivos e operações como executar testes. O fluxo de trabalho de uma pessoa desenvolvedora envolve localizar os arquivos necessários, fazer alterações, executar testes, depurar, descobrir qual arquivo ficou faltando, fazer outra alteração e assim por diante.

É nesse ponto que o modo de agente do Copilot entra em ação.

O modo de agente foi criado para atuar com mais autonomia no IDE. Ele se comporta de forma semelhante a uma pessoa desenvolvedora: começa explorando a estrutura do projeto, faz as atualizações necessárias, executa tarefas como testes e corrige automaticamente os problemas encontrados. Vamos usá-lo para adicionar funcionalidade ao site.

> [!NOTE]
> O modo de agente e o agente de nuvem são experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de interação. O agente de nuvem trabalha de forma assíncrona, interagindo por meio de issues e pull requests.

Neste exercício, você vai aprender como o modo de agente:

- explora o projeto, identifica arquivos relevantes e coordena alterações.
- implementa funcionalidades na interface e na camada de dados.
- permite revisar as alterações e os testes antes da mesclagem.

## Cenário

À medida que o catálogo da Tailspin Toys cresce, as pessoas precisam filtrar jogos por categoria e editora. Você criou um auxiliar de publishers no exercício anterior; agora, concluirá o trabalho restante na camada de dados, na interface e nos testes.

## Execute o site Tailspin Toys

Antes de alterar o site, explore a funcionalidade atual. A aplicação é um site de financiamento coletivo para jogos de tabuleiro com temática de desenvolvimento. É uma única aplicação Astro que gera HTML estático. As páginas consultam diretamente um banco SQLite local usando Drizzle ORM; não há API de back-end separada nem framework de interface no cliente. Os auxiliares de acesso a dados ficam em `src/lib/`, e a interatividade usa scripts Astro pequenos e APIs DOM padrão.

### Inicie o site

Para facilitar a execução do site, há uma tarefa `npm run dev` que inicia o servidor de desenvolvimento Astro. Siga estas etapas no GitHub Codespace:

1. Volte ao codespace. Você deve estar na branch `main`.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, será exibido um banner com o endereço, semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo solicitar a abertura de uma janela do navegador para `http://localhost:4321`, feche-a selecionando **x**.

5. Mantenha pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione o endereço do servidor no terminal.

> [!NOTE]
> No Codespaces, o endereço localhost redireciona para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor.

### Explore o site

Com o site em execução, explore sua funcionalidade:

- **Página inicial**: mostra jogos com títulos, imagens e descrições.
- **Página de detalhes do jogo**: mostra informações como título, descrição, editora e categoria.

## Explore o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> No codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício.

O site já funciona, mas queremos acrescentar recursos. Ao configurar o projeto a partir do template, uma lista de pendências foi criada automaticamente. Peça ao GitHub Copilot para mostrar esses itens.

1. No seletor da exibição Chat, selecione **Agent**. Esse agente planeja e implementa alterações em vários arquivos, executa comandos no terminal e usa ferramentas de forma autônoma.

   ![Seletor de agente na exibição Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> Os autores deste workshop não recomendam um modelo em particular. Usamos o Claude Sonnet 4.5 ao criar o workshop e o incluímos para que as sugestões de código sejam relativamente consistentes e a experiência seja boa. Como os LLMs são probabilísticos, as sugestões podem ser diferentes das apresentadas no workshop. Isso é normal e esperado.

> [!NOTE]
> O Copilot pode usar um comando MCP diferente, mas ainda deve concluir a tarefa.

3. Peça ao Copilot para mostrar a lista de pendências usando este prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Examine a lista gerada. O Copilot também prioriza os itens com base no que considera mais útil às pessoas usuárias.

## Revise os arquivos de instruções

Antes de pedir a geração de código, examine `.github/instructions/ui.instructions.md`, que orienta como adicionar funcionalidades ao site:

1. No codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações gerais para adicionar funcionalidades: a arquitetura, os princípios de design de componentes, testabilidade e acessibilidade, e os links para instruções específicas de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos ao arquivo que contém o link. Isso permite reutilizar orientações, dividi-las em arquivos menores e incluir exemplos e templates.

## Implemente a filtragem

Para concluir a filtragem, são necessárias pelo menos três alterações separadas:

- adicionar ou refinar a lógica de filtragem na camada de dados (`src/lib/`).
- adicionar ou atualizar testes do comportamento de filtragem.
- atualizar a página de listagem de jogos para incluir a interface de filtragem.

Além disso, os testes precisam ser executados e aprovados antes de mesclar as alterações. O modo de agente do Copilot pode realizar essas tarefas.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui**.

   ![Seleção do arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** está selecionado.
4. Selecione **Claude Sonnet 4.5**.
5. Envie o prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto, encontrar auxiliares, interface e testes e fazer as alterações.

   ![Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O Copilot pode explorar o projeto, editar arquivos e executar testes por alguns minutos. Os controles **Keep** e **Undo** podem aparecer enquanto o trabalho está em andamento; aguarde a conclusão antes de decidir sobre todas as alterações.

7. Quando solicitado, selecione **Continue** para executar os testes.
8. Pode haver pausas e alguns testes podem falhar durante o processo. Tudo bem: o Copilot alterna entre gerar código e executar testes até concluir a tarefa sem detectar erros.
9. Examine o código gerado.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por outras ferramentas de IA.

10. Volte ao navegador com o site e explore a funcionalidade.
11. Depois de confirmar o funcionamento e revisar o código, selecione **Keep** no Copilot Chat.

## Resumo e próximas etapas

Parabéns! Neste exercício, você explorou como usar o modo de agente do GitHub Copilot para adicionar recursos ao site Tailspin Toys. Você aprendeu como:

- o modo de agente do GitHub Copilot implementa recursos na interface e na camada de dados.
- o modo de agente explora o projeto, identifica arquivos relevantes e coordena alterações.
- revisar alterações e testes gerados pelo modo de agente antes de mesclá-los à base de código.

Em seguida, [teste a funcionalidade com o servidor Playwright MCP][next-lesson] e abra um pull request.

### Exercício bônus — implemente paginação

À medida que a lista de jogos cresce, será necessário habilitar a paginação. Use as habilidades deste exercício e peça ao Copilot para atualizar o site. Considere:

- seguir as práticas recomendadas existentes, incluindo o uso dos arquivos de instruções.
- decidir como implementar a paginação: permitir que a pessoa usuária selecione o tamanho da página ou defini-lo no código.
- fornecer ao Copilot as orientações necessárias para implementar a solução desejada.
- iterar com o GitHub Copilot, pedindo alterações e fornecendo contexto. Esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos Ask, Edit e Agent do Copilot: o que fazem e quando usar][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
