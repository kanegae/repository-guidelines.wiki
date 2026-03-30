# 📋 Checklist de Governança

Para exemplos práticos de implementação, consulte:
🛠️ [Guia de Implementação](https://github.com/kanegae/repository-guidelines/wiki/Guia-de-Implementa%C3%A7%C3%A3o)

## 📁 Estrutura e Conteúdo

- [ ] `README.md` com no mínimo:
  - [ ] descrição do projeto
  - [ ] instruções de execução
  - [ ] instruções de testes
  - [ ] outras informações relevantes (quando aplicável)

- [ ] `.gitignore` adequado ao projeto

- [ ] Template de Pull Request

- [ ] `CODEOWNERS` definido

- [ ] Auto-assign (GitHub Actions ou equivalente)

---

## 🌿 Estratégia de Branches

- [ ] Repositório deve conter as seguintes branches:

  - [ ] `main` **ou** `master` — produção  
  - [ ] `development` — integração de desenvolvimento  
  - [ ] `homologation` — validação / pré-produção  

- [ ] Branches devem ser apagadas após merge em `development`

---

## 🔒 Proteção de Branches

- [ ] As seguintes branches devem ser protegidas:

  - [ ] `main` **ou** `master`  
  - [ ] `development`  
  - [ ] `homologation`

- [ ] Regras de proteção:

  - [ ] push direto proibido  
  - [ ] merge apenas via Pull Request  
  - [ ] mínimo de **2 aprovações obrigatórias**  
  - [ ] pelo menos **1 aprovação de CODEOWNER**  
  - [ ] proteção contra exclusão das branches  

---

## ⚙️ Automação

- [ ] Workflow de auto-assign presente:
  - [ ] atribui autor como responsável
  - [ ] adiciona reviewers automaticamente