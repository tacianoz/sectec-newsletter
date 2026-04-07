# Setup (primeira vez)

O repositório remoto já foi criado em:
**`git@github.com:tacianoz/sectec-newsletter.git`**

Este guia é só para o primeiro push. Depois disso, o uso mensal fica descrito em `WORKFLOW.md`.

---

## Primeiro push para o GitHub

```bash
# 1) Entre na pasta do projeto
cd path/to/sectec-newsletter

# 2) Inicialize o git (se ainda não estiver inicializado)
git init
git branch -M main

# 3) Adicione o remoto
git remote add origin git@github.com:tacianoz/sectec-newsletter.git

# 4) Adicione e faça o primeiro commit
git add .
git commit -m "Initial commit — newsletter editor, contacts, structure"

# 5) Push
git push -u origin main
```

Se o remoto já tiver um commit (por exemplo, um README padrão criado pelo GitHub), faça um pull antes:

```bash
git pull origin main --allow-unrelated-histories
# resolva conflitos (provavelmente só no README auto-gerado)
git push -u origin main
```

---

## Depois do setup

Após produzir uma edição (#00X):

```bash
git add issues/00X/
git commit -m "Issue #00X — [Month Year]"
git push
```

**Importante (privacidade):** a lista real de contatos **não é versionada** neste repositório. Não há commits de contatos.

Se quiser, você pode apagar este `SETUP.md` depois do primeiro push bem-sucedido.

# Setup — primeiro push para o GitHub

O repositório remoto já foi criado em:
**`git@github.com:tacianoz/sectec-newsletter.git`**

Para inicializar o repositório local e fazer o primeiro push:

```bash
# 1) Entre na pasta do projeto
cd path/to/sectec-newsletter

# 2) Inicialize o git
git init
git branch -M main

# 3) Adicione o remoto
git remote add origin git@github.com:tacianoz/sectec-newsletter.git

# 4) Adicione e faça o primeiro commit
git add .
git commit -m "Initial commit — newsletter editor, contacts, structure"

# 5) Push
git push -u origin main
```

Se o remoto já tiver um commit (por exemplo, um README padrão criado pelo GitHub), faça um pull primeiro com `--allow-unrelated-histories`:

```bash
git pull origin main --allow-unrelated-histories
# resolva conflitos (provavelmente só no README auto-gerado)
git push -u origin main
```

Depois desse setup inicial, o fluxo mensal é só:

```bash
# Depois de produzir a edição #00X
git add issues/00X/
git commit -m "Issue #00X — [Month Year]"
git push
```

E, ao processar descadastros (unsubscribe):

```bash
# Contact list is not versioned (personal data). No git commit needed.
```

Pronto. Se quiser, você pode apagar este `SETUP.md` depois do primeiro push bem-sucedido.
