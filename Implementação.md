# 🛠️ Implementação

Esta página contém exemplos e instruções práticas para implementar as diretrizes definidas no checklist.

---

## 📁 Template de Pull Request

Crie o arquivo:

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

Crie o arquivo:

```
.github/CODEOWNERS
```

Exemplo:

```plaintext
* @seu-usuario-ou-time
```

Ou por diretório:

```plaintext
/src/ @time-backend
```

---

## 🤖 Auto-assign (GitHub Actions)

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
      - uses: kentaro-m/auto-assign-action@v2
        with:
          configuration-path: ".github/auto-assign.yml"
```

---

### 2. Configuração

Crie o arquivo:

```
.github/auto-assign.yml
```

```yaml
addReviewers: true
addAssignees: author

reviewers:
  - seu-usuario
  - outro-usuario

numberOfReviewers: 0
```

---

## 🌿 Estratégia de Branches

Branches obrigatórias:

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

### Regras

* exigir Pull Request para merge
* bloquear push direto
* mínimo de 2 aprovações
* pelo menos 1 CODEOWNER
* proteção contra exclusão

---

## 🧹 Limpeza de branches

Ativar opção:

```
Settings → General → Automatically delete head branches
```

---

## 📌 Observações

* Sempre manter `CODEOWNERS` atualizado
* Revisar lista de reviewers periodicamente
* Preferir uso de times ao invés de usuários individuais

---

## 🔗 Referências

* https://docs.github.com/en/repositories
* https://docs.github.com/en/actions
* https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features