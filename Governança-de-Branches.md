# 🌿 GitFlow Simplificado

## 🧱 Estrutura Base

* **`master` / `main`** → produção (estável)
* **`development`** → desenvolvimento
* **`homologation`** → validação antes da produção

---

## 🏷️ Nomenclatura de Branches

* **Feature (melhorias / novas funcionalidades)**

  ```
  feature/<descricao-curta>
  ```

* **Bugfix (correções em desenvolvimento)**

  ```
  bugfix/<descricao-curta>
  ```

* **Hotfix (correções urgentes em produção)**

  ```
  hotfix/<descricao-curta>
  ```

* **Release (versões)**

  ```
  release/<versao>
  ```

* **Docs (documentação)**

  ```
  docs/<descricao-curta>
  ```

* **Chore (tarefas técnicas / manutenção)**

  ```
  chore/<descricao-curta>
  ```

* **Refactor (refatoração sem mudança funcional)**

  ```
  refactor/<descricao-curta>
  ```

* **Test (criação/ajuste de testes)**

  ```
  test/<descricao-curta>
  ```

* **Build (build, dependências, CI/CD)**

  ```
  build/<descricao-curta>
  ```

---

## 🔄 Fluxo Básico

* Criar **feature/bugfix/docs/chore/refactor/test/build** a partir de `development` → merge em `development`
* Criar **release** a partir de `development` → enviar para `homologation` → depois `master/main`
* Criar **hotfix** a partir de `master/main` → merge em `master/main` e `development`

---

## ✅ Boas Práticas

* Usar nomes curtos e descritivos
* Separar palavras com hífen (`-`)
* Evitar acentos e espaços
* Manter consistência no padrão