---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revise o trabalho

Durante este laboratório, você pediu ao GitHub Copilot que documentasse o código, criasse uma funcionalidade de jogos relacionados e implementasse recursos de acessibilidade, incluindo alternadores para os modos de alto contraste e claro. Agora, revise as alterações e, se necessário, peça ao Copilot que melhore o trabalho.

### Cenário

Os fundamentos de design de software e DevOps não mudam com a IA generativa. Revise o código gerado e siga o processo normal de DevOps. Antes de habilitar a revisão pelo restante da equipe, examine as sugestões para documentação, jogos relacionados e acessibilidade.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem trabalha de forma assíncrona e sem supervisão, há restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação **somente** à branch usada para o código.
- O agente trabalha no GitHub Actions em um ambiente separado e temporário.
- Os fluxos de trabalho do GitHub Actions exigem aprovação de uma pessoa antes de serem executados.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo o acesso a servidores MCP.

## Revise a documentação gerada

Comece pelo primeiro pull request (PR), que adiciona documentação ao código.

> [!NOTE]
> O PR pode mostrar um aviso de que o Copilot está bloqueado por um firewall. Isso é esperado, pois o acesso a recursos externos, incluindo servidores MCP, é limitado por padrão. Se quiser, você pode [personalizar ou desabilitar o firewall do agente de nuvem][agent-firewall].

1. Acesse seu repositório no github.com e selecione **Pull Requests**.
2. Abra o pull request com título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a marca **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

3. Quando o PR estiver pronto, abra a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

4. Examine o código atualizado, incluindo os comentários TSDoc. Procure também convenções de TypeScript e cabeçalhos de comentários, conforme as instruções revisadas no Exercício 2.
5. Volte à guia **Conversation** e role a página. Você deverá ver um indicador de que alguns fluxos de trabalho aguardam aprovação.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

6. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.
7. Os fluxos de trabalho serão enfileirados na seção de verificações do PR. Aguarde alguns minutos até que as verificações do projeto para o único aplicativo Astro sejam concluídas com êxito.

## Peça alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é uma via de mão única. Você pode mencioná-lo em comentários do PR ou em comentários de código, como faria com outras pessoas da equipe. O Copilot verá esses comentários e iniciará outra sessão para atendê-los. Como os resultados não são determinísticos, não há um texto prescritivo para solicitar alterações. Por exemplo, você pode pedir que:

- adicione cabeçalhos de comentários aos arquivos de código.
- adicione comentários TSDoc a arquivos TypeScript e Astro.
- crie um README que descreva a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com qualquer pessoa da equipe. Use uma das ideias acima ou solicite outra melhoria que gostaria de ver na base de código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe que ele inicia uma nova sessão para fazer as atualizações.
3. Selecione **Back to pull request** para voltar ao pull request.

    ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot concluir as alterações, um novo commit deverá aparecer no pull request.
5. Abra a guia **Files changed** para revisar as alterações.

Você pode continuar iterando até que o resultado esteja adequado. Depois, marque o PR como pronto para revisão e mescle-o em `main`.

![Marcar PR como pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revise a funcionalidade de jogos relacionados

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Abra o PR com um título semelhante a **Show related games on the game details page**.
4. Selecione a guia **Files changed** para revisar o código gerado.
5. Quando as alterações parecerem corretas, volte à guia **Conversation** e role a página.
6. Você deverá ver um indicador de que alguns fluxos de trabalho aguardam aprovação.
7. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)
8. Aguarde alguns minutos até que as verificações do projeto para o único aplicativo Astro sejam concluídas com êxito.
9. **Opcional:** mude para esta branch no Codespace para testar manualmente a funcionalidade de jogos relacionados. Abra o terminal do Codespace e execute os comandos a seguir, substituindo `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo, **copilot/fix-8**:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou a funcionalidade de jogos relacionados. Como antes, você pode iterar com o agente de nuvem e pedir alterações, por exemplo, ajustar quantos jogos relacionados são exibidos ou adicionar cabeçalhos de comentários e comentários TSDoc. Lembre-se de que essa tarefa foi atribuída **antes** de você atualizar as instruções personalizadas. Para solicitar essas alterações, adicione um comentário na guia **Conversation**; o Copilot iniciará outra sessão.

## Revise os recursos de acessibilidade

Por fim, revise o PR do agente personalizado de acessibilidade. Ele deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no centro de controle no Exercício 4.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Abra o PR com título semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a marca **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

4. Selecione a guia **Files changed** para revisar o código gerado.
5. Examine a implementação, prestando atenção especial a:
   - os componentes dos alternadores de modo.
   - o armazenamento local usado para guardar as preferências.
   - as alterações de CSS para os modos de alto contraste e claro.
   - os atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado.
   - o JavaScript ou TypeScript responsável pela troca de modos.
6. Quando as alterações parecerem corretas, volte à guia **Conversation** e role a página.
7. Você deverá ver um indicador de que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)
9. Aguarde alguns minutos até que as verificações do projeto para o único aplicativo Astro sejam concluídas com êxito.
10. **Opcional:** mude para esta branch no Codespace para testar manualmente os recursos de acessibilidade. Abra o terminal do Codespace e execute os comandos a seguir, substituindo `<branch-name>` pelo nome da branch criada pelo Copilot:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Inicie o aplicativo e teste os alternadores no navegador. Confirme que as preferências permanecem após recarregar a página. Se encontrar melhorias de acessibilidade, mencione **@copilot** em um comentário para solicitar alterações.

## Exercício opcional — continue delegando

O agente de nuvem é útil para itens reais do backlog. Crie outras issues e atribua-as ao Copilot. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- implementar paginação na lista de jogos.
- adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o roteiro do agente de nuvem. Ao longo das lições, você:

- examinou as instruções personalizadas incluídas no repositório.
- atribuiu issues ao agente de nuvem e acompanhou a configuração, o planejamento e a execução assíncrona.
- criou e usou um agente personalizado de acessibilidade para adicionar modos de alto contraste e claro.
- usou a página de agentes do Copilot como centro de controle para monitorar e orientar uma sessão.
- revisou e iterou sobre pull requests do agente de nuvem, mencionando `@copilot` e aprovando fluxos de trabalho.

## Revisão e próximas etapas

Você concluiu o roteiro do agente de nuvem. Para continuar explorando:

- 🖥️ **[Roteiro do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração com MCP no IDE.
- 💻 **[Roteiro do CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills, um agente de QA personalizado, Playwright MCP, Agent Merge e uma integração opcional `/delegate` com o agente de nuvem.

No seu repositório, experimente:

- atribuir ao agente de nuvem uma issue de refatoração ou cobertura de testes.
- criar um agente personalizado para outro domínio.
- configurar `copilot-setup-steps.yml` para outra pilha tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre os agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
