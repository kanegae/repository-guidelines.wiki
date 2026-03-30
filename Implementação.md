# 🛠️ Guia de Implementação

Esta página apresenta exemplos práticos para implementar as diretrizes do checklist.

---

## 📁 Template de Pull Request

Crie o arquivo na raiz do repositório:

```
.github/pull_request_template.md
```

Conteúdo:

```markdown
Link da atividade: [insira aqui o título da atividade](insira aqui o link da atividade)

**Start Activity Comment**

Descreva aqui o que foi feito no pull request.

**End Activity Comment**
```

---

## 👥 CODEOWNERS

Configure em:

```
.github/CODEOWNERS
```

Exemplo:

```plaintext
* @seu-usuario-ou-time
```

Ou por diretório:

```plaintext
/src/ @seu-time
# e/ou
/docs/ @outro-time
```

> ℹ️ Dica:
> Para equipes maiores, prefira utilizar times ao invés de usuários individuais.

---

## 🤖 Auto-assign (GitHub Actions)

> ⚠️ Observação:
> Se estiver utilizando CODEOWNERS, avalie se o auto-assign deve ser usado apenas para atribuição de responsáveis (assignees), evitando duplicidade na solicitação de reviewers.

### 1. Workflow

Crie o arquivo:

```
.github/workflows/auto-assign.yml
```

```yaml
name: 'Auto Assign'

on:
  pull_request:
    types: [opened, ready_for_review]

jobs:
  add-reviews:
    runs-on: ubuntu-latest
    steps:
      - uses: kentaro-m/auto-assign-action@v2.0.0
        with:
          configuration-path: ".github/auto-assign.yml"
```

---

### 2. Configuração

Crie o arquivo na raiz do repositório:

```
.github/auto-assign.yml
```

```yaml
# Define se reviewers serão adicionados automaticamente
addReviewers: true

# Define se o autor do PR será automaticamente atribuído como responsável
addAssignees: author

# Lista de usuários ou times elegíveis para revisão
reviewers:
  - seu-usuario-ou-time

# Número de reviewers a serem selecionados:
# 0 = todos da lista
# >0 = quantidade aleatória da lista
numberOfReviewers: 0
```

---

## 🌿 Estratégia de Branches

Branches padrão:

* `main` ou `master` → produção
* `development` → integração
* `homologation` → validação

---

## 🔒 Proteção de Branches

Configurar em:

```
Settings → Branches → Branch protection rules
```

Aplicar para:

* `main` ou `master`
* `development`
* `homologation`

### Configurações recomendadas

* exigir Pull Request para merge (com revisão obrigatória)
* bloquear push direto
* mínimo de 2 aprovações
* pelo menos 1 CODEOWNER
* proteção contra exclusão

---

## 🧹 Limpeza de branches

Remove automaticamente branches de trabalho após o merge.

```
Settings → General → Automatically delete head branches
```