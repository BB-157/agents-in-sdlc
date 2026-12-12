---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa deve ser feita de uma maneira específica ou o Copilot precisa conhecer informações de contexto, disponibilize essa orientação. Os [arquivos de instruções][instruction-files] orientam como o código deve ser gerado.

Neste exercício, você vai:

- explorar como o contexto do projeto, as diretrizes de código e os padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e instruções aplicadas a caminhos específicos.
- gerar a primeira parte dos dados para filtragem com as instruções atuais.
- adicionar um padrão para todo o repositório em `.github/copilot-instructions.md`.
- repetir o mesmo prompt e observar o efeito do novo padrão.
- confirmar as instruções e o código de base para filtragem em `main`.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões. Como o Copilot é não determinístico, o objetivo é observar a tendência após atualizar as instruções, não obter exatamente a mesma saída.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes de desenvolvimento:

- A camada de dados sempre precisa de testes unitários.
- A interface deve usar tema escuro e ter uma aparência moderna.
- O código deve incluir documentação em comentários TSDoc.
- Um bloco de comentários no início de cada arquivo deve descrever sua finalidade.

Os arquivos de instruções ajudam o Copilot a seguir essas práticas.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot para orientar as sugestões. Você pode especificar convenções, bibliotecas e comentários preferidos, para todo o repositório ou para tipos específicos de arquivos e tarefas.

Há dois tipos de arquivos:

- `.github/copilot-instructions.md`, enviado ao Copilot em **todas** as solicitações do repositório. Ele deve conter contexto e orientações gerais do projeto.
- `.github/instructions/*.instructions.md`, usado para orientações específicas de linguagens, tipos de arquivo ou tarefas.

> [!NOTE]
> No IDE, os arquivos de instruções são usados para gerar código no Copilot Chat, não para conclusões de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`.
>
> O Copilot também oferece suporte a outros padrões, como AGENTS.md e CLAUDE.md. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support].

### Práticas recomendadas para gerenciar instruções

- Mantenha `copilot-instructions.md` focado em contexto do projeto, estrutura e padrões globais.
- Use `*.instructions.md` para tipos de arquivo, como testes unitários, componentes Astro e camada de dados, ou para tarefas específicas.
- Use linguagem natural e orientações claras, incluindo exemplos do que fazer e evitar.

Não há uma única forma de criar arquivos de instruções ou usar IA. Experimente para descobrir o que funciona no projeto.

> [!TIP]
> Projetos com GitHub Copilot devem ter um conjunto sólido de instruções. Este projeto inclui orientações para [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode gerar arquivos de instruções; cada interface oferece essa opção de forma diferente, como **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. A lição da interface em uso explicará quando isso for relevante. Para modelos e um ponto de partida, explore o [awesome-copilot][awesome-copilot], um repositório com arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explore os arquivos de instruções deste projeto

Abra os arquivos no editor ou na interface web do GitHub:

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação **GitHub Actions Workflows**.
3. Examine `.github/instructions`, que contém orientações para arquivos Astro, a camada de dados Drizzle, testes e outros tópicos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe `applyTo`, que define um glob relativo à raiz do repositório. Arquivos de teste TypeScript, como `**/*.test.ts`, correspondem a ele.
5. Examine as instruções para criar testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e veja os links para instruções e arquivos do projeto. Esses caminhos são relativos ao próprio arquivo de instruções.

> [!NOTE]
> A seção **Code formatting requirements** descreve os padrões de código, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Crie uma branch para as alterações

1. Volte ao codespace.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e alterne para uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Use o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abra o Copilot Chat**
>
> Volte ao codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício; cada etapa indica as opções necessárias.

Envie um prompt com o arquivo de instruções atual. Depois você o atualizará e enviará o mesmo prompt novamente para comparar o resultado.

1. Feche as guias do editor abertas em exercícios anteriores.
2. Abra `src/lib/publishers.ts` para indicar onde o auxiliar deve ficar.
3. No seletor da exibição Chat, selecione **Agent**.

   ![Seletor de agente na exibição Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e poderá atualizar o auxiliar e os testes.
6. Observe que a função tipada recebe um cliente `db` e retorna uma matriz tipada de publishers, conforme as convenções de `.github/instructions/drizzle.instructions.md`.
7. Observe se a proposta não inclui comentários TSDoc nem cabeçalho de comentário no arquivo.

> [!CAUTION]
> O Copilot pode adicionar comentários mesmo sem a instrução explícita. Isso não é um problema; o objetivo é observar a consistência após a atualização.

## Adicione um padrão ao repositório

1. Reabra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**, próxima à linha 27.
3. Abaixo dos padrões existentes, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> As instruções do repositório são o local adequado para padrões globais. Use `*.instructions.md` para orientações específicas de linguagens, tipos de arquivo ou tarefas.

## Repita o prompt e observe a alteração

1. No Copilot Chat, selecione **New Chat**.
2. Volte a `src/lib/publishers.ts`.
3. Envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe se o arquivo começa com um comentário semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Observe se a função inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão do projeto e aplicá-lo ao código usado no próximo exercício.

## Confirme e envie as instruções e alterações

1. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. Confirme se as alterações estão presentes:

   ```bash
   git status
   ```

3. Prepare e confirme as instruções e os arquivos alterados pelo Copilot:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se git status mostrar outras alterações relacionadas (por exemplo, testes), adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Crie e mescle um pull request

Peça ao Copilot para encontrar a issue relacionada, criar um pull request e mesclá-lo.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot executa ações no GitHub. O template já configura as ferramentas do GitHub, portanto não é necessário configurá-las. Na primeira utilização, o VS Code poderá solicitar que você entre na conta. Siga as instruções para autorizar o acesso. Você aprenderá como essa conexão funciona (Model Context Protocol) em um exercício posterior.

1. Abra o Copilot Chat no codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir a exibição do Copilot Chat e confirme que **Agent** está selecionado no seletor de agentes.
3. Peça ao Copilot para localizar a issue sobre a atualização do arquivo de instruções e criar um PR a partir da branch atual. O PR deve indicar que fecha essa issue e mencionar também a base do auxiliar de publishers para o próximo trabalho de filtragem:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot começará a localizar a issue e criar o PR.
5. Quando solicitado a permitir que o Copilot execute ações do GitHub em seu nome, revise o comando e selecione **Allow** conforme apropriado.
6. Depois que o PR for criado, peça ao Copilot para mesclá-lo e retornar a branch local para `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Quando solicitado a permitir que o Copilot execute ações do GitHub e comandos do shell em seu nome, revise os comandos e selecione **Allow** conforme apropriado.

Você criou e mesclou um pull request com a ajuda do GitHub Copilot.

## Resumo e próximas etapas

Você explorou como o Copilot usa os arquivos de instruções do projeto e, no VS Code:

- enviou um prompt de geração de código com as instruções existentes.
- adicionou um padrão ao `.github/copilot-instructions.md`.
- repetiu o prompt e observou as instruções no resultado.
- confirmou as alterações em `main` para que o próximo exercício possa usá-las.

Em seguida, use o [modo de agente][next-lesson] para adicionar uma funcionalidade.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Instruções pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
