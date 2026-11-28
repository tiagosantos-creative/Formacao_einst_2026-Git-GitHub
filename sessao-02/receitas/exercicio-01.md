# Exercício 1 — O ciclo básico do Git

## O que fiz

1. Criei a pasta `receitas` com um `README.md` e a receita `bolo-chocolate.md`.
2. Criei um `.gitignore` para o Git não seguir ficheiros `*.tmp` nem a pasta `rascunhos/`. Confirmei com o `lista.tmp`, que não aparece no `git status`.
3. Fiz o primeiro commit com os ficheiros iniciais.
4. Acrescentei o açúcar à receita, vi a alteração com `git diff`, passei-a para a staging area com `git add` e fiz commit.
5. Juntei a manteiga, usei `git diff --staged` para ver o que ia entrar no commit e fiz commit.
6. Vi o histórico com `git log --oneline` e um commit em detalhe com `git show`.
7. Enviei tudo para o GitHub com `git push`.

## O que aprendi

- O Git tem três áreas: a working directory (onde edito), a staging area (o que vai entrar no próximo commit) e o repositório (os commits gravados).
- `git diff` mostra o que mudou e ainda não está na staging area. `git diff --staged` mostra o que já lá está.
- `git restore --staged` tira um ficheiro da staging area. `git restore` desfaz alterações que não gravei em commit.
- `git commit --amend` corrige a mensagem do último commit.
- Quando o terminal abre o pager, saio com `q`.
  