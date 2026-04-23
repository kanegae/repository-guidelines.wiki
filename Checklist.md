# 📋 Checklist de Governança

Para exemplos práticos de implementação, consulte:
🛠️ [Guia de Implementação](https://github.com/kanegae/repository-guidelines/wiki/Implementa%C3%A7%C3%A3o)

## 📁 Estrutura do Repositório

- [ ] `README.md` com no mínimo:
  - [ ] título do projeto
  - [ ] descrição do projeto
  - [ ] instruções de execução
  - [ ] instruções de testes
  - [ ] outras informações relevantes (quando aplicável)

- [ ] `.gitignore` adequado ao projeto

- [ ] `pull_request_template.md` definido

- [ ] `CODEOWNERS` definido

---

## 🌿 Estratégia de Branches

- [ ] Branches padrão definidas:

  - [ ] `main` **ou** `master` — produção  
  - [ ] `development` — integração de desenvolvimento  
  - [ ] `homologation` — validação / pré-produção  

- [ ] Branches de trabalho devem ser apagadas após merge em `development`

- [ ] Padrão de nomenclatura de branches definido:

  - [ ] Uso de prefixos padronizados (feature/, bugfix/, hotfix/, release/, etc.)
  - [ ] Nomes seguem padrão descritivo e consistente

> ℹ️ A nomenclatura e o uso de branches devem seguir o padrão definido em:
> [🌿 Governança de Branches](https://github.com/kanegae/repository-guidelines/wiki/Governan%C3%A7a-de-Branches)

---

## 🔒 Proteção de Branches

- [ ] Branches protegidas:

  - [ ] `main` **ou** `master`  
  - [ ] `development`  
  - [ ] `homologation`

- [ ] Regras de proteção:

  - [ ] push direto proibido  
  - [ ] merge apenas via Pull Request  
  - [ ] mínimo de **2 aprovações obrigatórias**  
  - [ ] pelo menos **1 aprovação de CODEOWNER**  
  - [ ] aprovações inválidas após novos commits (dismiss stale approvals)  
  - [ ] aprovação obrigatória do último commit  
  - [ ] resolução obrigatória de todas as conversas  
  - [ ] status checks configurados (quando aplicável)  
  - [ ] branch deve estar atualizada antes do merge (quando aplicável)  
  - [ ] proteção contra exclusão das branches  

---

## ⚙️ Automação

- [ ] Workflow de auto-assign configurado (quando aplicável):
  - [ ] atribui autor como responsável
  - [ ] adiciona reviewers automaticamente