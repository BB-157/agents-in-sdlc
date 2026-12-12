---
title: "Lição 2 - Adicione avaliações por estrelas: uma melhoria rápida"
description: "Use o Copilot CLI para alterar os cartões de jogos, revisar a alteração no navegador encaminhado e mesclá-la como seu primeiro pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Agora que você instalou o Copilot CLI e iniciou uma conversa, faça sua primeira alteração no projeto. Os dados dos jogos já incluem uma avaliação por estrelas, mas os cartões da página inicial ainda não a mostram. Peça ao agente para exibi-la, revise a alteração e mescle-a como seu primeiro pull request.

Nesta lição, você vai:

- iniciar uma conversa focada do Copilot em uma branch de funcionalidade.
- pedir ao agente uma pequena alteração no projeto.
- revisar a alteração com `/diff`.
- iniciar o aplicativo e verificar a mudança no navegador encaminhado.
- abrir e mesclar seu primeiro pull request.

## Cenário

Cada jogo da Tailspin Toys tem uma avaliação por estrelas, já exibida na página de detalhes. Os cartões da página inicial mostram somente título, categoria, editora e descrição. Como aquecimento, peça ao agente para mostrar a avaliação existente em cada cartão: uma alteração pequena e independente, ideal para sua primeira sessão.

## Estrutura de uma conversa

Uma **conversa** é onde você trabalha com o Copilot CLI em uma tarefa. Diferentemente do aplicativo Copilot, uma conversa normal no CLI usa o repositório e a branch atualmente selecionados no terminal, em vez de criar uma worktree dedicada. As conversas salvas permitem retomar a discussão; os arquivos e a branch continuam sendo o estado Git normal no disco.

Na conversa, você verá seus prompts e as respostas do agente, a atividade das ferramentas durante a exploração e edição de arquivos e as alterações que pode inspecionar com `/diff`.

## Inicie uma conversa e solicite a alteração

1. Volte ao Codespace.
2. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Inicie o Copilot com:

   ```bash
   copilot --yolo
   ```

4. Inicie uma sessão nova com `/new` e pressione <kbd>Enter</kbd>.
5. Envie o prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

O Copilot encontrará os arquivos usados para exibir os detalhes do jogo e criará o código necessário.

## Revise o diff

Revise todas as alterações geradas por IA antes de mesclá-las.

1. Digite `/diff` e inspecione cada arquivo alterado.
2. Confirme que o cartão mostra a avaliação numérica quando ela existe e `No rating yet` quando `starRating` é `null`.
3. Confirme que os testes abrangem os dois casos.
4. Revise as verificações executadas pelo Copilot e peça correções para qualquer falha.
5. Quando terminar a revisão, pressione <kbd>Esc</kbd> para sair da tela de diff.

> [!NOTE]
> Como todas as ferramentas de IA generativa, o Copilot é probabilístico, não determinístico. O código exato pode variar. Revise o comportamento, sem esperar uma implementação idêntica.

## Verifique as alterações

Inicie o site para examinar a interface atualizada no navegador encaminhado pelo Codespaces.

1. Peça ao Copilot:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Confirme que os cartões exibem as avaliações de até cinco estrelas.
4. Peça ao Copilot para encerrar o servidor:

   ```plaintext
   Stop the development server you started.
   ```

## Abra e mescle seu primeiro pull request

1. Peça ao agente padrão para confirmar a alteração:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Digite `/pr create`. O Copilot CLI enviará o commit existente e mostrará a URL do PR.
3. Mantenha pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecione a URL.
4. Revise os arquivos e as verificações.
5. Quando estiver tudo pronto, selecione **Merge pull request** e confirme a mesclagem.
6. Volte ao Codespace e saia do Copilot CLI com `/exit`.
7. Atualize sua branch `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumo e próximas etapas

Você concluiu sua primeira alteração com o GitHub Copilot CLI. Você iniciou uma conversa focada, orientou o agente, revisou o diff, testou a avaliação no navegador e abriu e mesclou um pull request.

Em seguida, [comece pela issue de filtragem e use os modos Plan e Autopilot][next-lesson] para criar uma funcionalidade maior.

## Recursos

- [Sobre o GitHub Copilot CLI][about-copilot-cli]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
