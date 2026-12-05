# Exercício 1: O meu primeiro pull request

## O que fiz

1. Criei o branch `sessao-03-exercicio-01` a partir do `main`.
2. Atualizei o tema da sessão 3 no `README.md` da raiz e escrevi este resumo, em dois commits.
3. Enviei o branch para o GitHub com `git push -u origin sessao-03-exercicio-01`.
4. Abri o pull request com base `main` e compare `sessao-03-exercicio-01`, com um título e uma descrição do que mudou e porquê.
5. Revi as linhas em Files changed. Como o repositório é meu, não posso aprovar o meu próprio pull request, por isso fiz o merge diretamente (Merge pull request → Confirm merge).
6. Apaguei o branch remoto depois do merge (Delete branch).
7. Trouxe o merge para o computador: no GitHub Desktop, Current branch → main, Fetch origin → Pull origin (ou `git switch main` e `git pull` no Git Bash).

## O que aprendi

- No GitHub flow cada alteração vive num branch próprio e só chega ao `main` através de um pull request.
- O pull request junta num só sítio o diff de todos os commits do branch e a conversa sobre eles.
- Um push novo no mesmo branch atualiza o pull request que já está aberto.
- O autor não pode aprovar o próprio pull request. A aprovação exige outra pessoa com acesso ao repositório, e treina-se no exercício 2.
- O Delete branch só apaga o branch no GitHub. O branch local fica no computador até ser apagado com `git branch -d`.
