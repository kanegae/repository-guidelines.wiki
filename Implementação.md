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
# Atividade: [Nome da atividade](link)

## Contexto

**Local do problema**  
<!-- Em qual tela/fluxo o problema ocorria -->

- ...

**Problema identificado**  
<!-- Descreva o comportamento que não pode mais ocorrer -->

- ...

**Solução aplicada**  
<!-- O que foi feito para resolver -->

- ...

**Como testar**  
<!-- Passos claros para reproduzir o cenário e validar a correção -->

- ...

## Documentação / Screenshots / Vídeos (opcional)
<!--
Inclua evidências para facilitar a revisão (quando houver):
- links de documentação
- screenshots, GIFs ou vídeos
-->

- Sem documentação complementar

## Tipo da mudança

- [ ] Nova funcionalidade
- [ ] Correção de bug
- [ ] Melhoria/refatoração sem alterar comportamento
- [ ] Alteração de configuração/workflow

## Dependências de outras PRs

- [ ] Sim
- [x] Não

Se sim, liste os links:

- Sem PRs relacionadas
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

| Branch | Finalidade |
|--------|----------|
| main (ou master) | Produção (protegida) |
| development | Integração contínua |
| homologation | Validação antes de produção |

> ℹ️ Todas devem possuir regras de proteção configuradas.  
> ℹ️ A nomenclatura e o uso de branches devem seguir o padrão definido em: [🌿 Governança de Branches](https://github.com/kanegae/repository-guidelines/wiki/Governan%C3%A7a-de-Branches)  
> ℹ️ Branches de trabalho devem seguir prefixos padronizados (feature/, bugfix/, hotfix/, release/, etc.)  

---

## 🔒 Proteção de Branches

Configurar em:

```
Settings → Branches → Branch protection rules
```

Aplicar para:

- main (ou master)
- development
- homologation

### 🧩 Configuração oficial

| Regra (GitHub) | Descrição | Valor |
|---------------|----------|------|
| Require a pull request before merging | Exige Pull Request (PR) antes do merge | enabled |
| Require approvals | Número mínimo de aprovações | 2 |
| Dismiss stale pull request approvals | Remove aprovações após novos commits | enabled |
| Require review from Code Owners | Exige aprovação dos responsáveis definidos no CODEOWNERS | enabled |
| Restrict who can dismiss pull request reviews | Restringe quem pode invalidar reviews | administrators only |
| Allow specified actors to bypass required pull requests | Permite ignorar as regras de Pull Request (PR) | administrators only |
| Require approval of the most recent reviewable push | Exige aprovação após o último commit | enabled |
| Require status checks to pass before merging | Exige que os checks (CI) passem antes do merge | enabled |
| Require branches to be up to date before merging | Exige branch atualizada com a base | enabled |
| Require conversation resolution before merging | Exige resolução de todos os comentários | enabled |
| Require signed commits | Exige commits assinados | disabled |
| Require linear history | Impede merge commits (histórico linear) | disabled |
| Require deployments to succeed before merging | Exige deploy bem-sucedido antes do merge | disabled |
| Lock branch | Bloqueia a branch (somente leitura) | disabled |
| Do not allow bypassing the above settings | Impede que administradores ignorem as regras | disabled |
| Restrict who can push to matching branches | Restringe quem pode fazer push direto | administrators + maintainers |
| Restrict pushes that create matching branches | Restringe criação de branches protegidas | disabled |
| Allow force pushes | Permite force push | disabled |
| Allow deletions | Permite deletar branch | disabled |

> ⚠️ Obrigatório:
> Deve existir pelo menos um workflow de CI configurado (ex: build, testes ou lint).
> Sem isso, os status checks não bloqueiam o merge.

### 🧠 Observações

- Administradores podem contornar regras (bypass), a menos que a opção "Do not allow bypassing the above settings" esteja habilitada.
- Essa configuração prioriza segurança e rastreabilidade, podendo aumentar o tempo de integração de mudanças.

---

## 🧹 Limpeza de branches

Remove automaticamente branches de trabalho após o merge.

```
Settings → General → Automatically delete head branches
```