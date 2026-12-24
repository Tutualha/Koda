# Como contribuir com o Koda

Ninguém altera a `main` diretamente. Toda mudança passa por um branch e um Pull Request (PR).

O front-end fica em `apps/web` e o back-end em `apps/api`.

## Primeira vez

1. Aceite o convite do repositório (chega por e-mail ou nas notificações do GitHub).
2. No repositório, clique em **Code → Codespaces → Create codespace on main**.
3. No terminal, rode:

```bash
npm install -g pnpm
pnpm install
pnpm --filter web dev
```

## A cada tarefa

**1. Atualize a `main` e crie um branch**

```bash
git switch main
git pull
git switch -c feat/web-nome-da-tarefa
```

**2. Programe e teste**

```bash
pnpm --filter web dev
```

**3. Salve e envie**

```bash
git status
git add .
git commit -m "feat(web): descreve o que foi feito"
git push -u origin feat/web-nome-da-tarefa
```

No `git status`, o `.env` e a pasta `node_modules` não podem aparecer.

**4. Abra o PR**

No GitHub, clique em **Compare & pull request**, explique o que mudou e peça a revisão do colega em **Reviewers**.

**5. Merge**

Depois da aprovação, clique em **Merge pull request** e em **Delete branch**.

**6. Limpe o seu ambiente**

```bash
git switch main
git pull
git branch -d feat/web-nome-da-tarefa
```

## Mensagens de commit

| Prefixo | Quando usar |
|---|---|
| `feat` | funcionalidade nova |
| `fix` | correção de erro |
| `docs` | documentação |
| `chore` | configuração e manutenção |

## Se der conflito

Traga a `main` para o seu branch:

```bash
git switch main
git pull
git switch -
git merge main
```

Resolva os trechos marcados nos arquivos e depois rode `git add .`, `git commit` e `git push`. Na dúvida, chame o colega antes de apagar código.
