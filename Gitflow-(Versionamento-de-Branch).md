Este documento descreve o fluxo de versionamento adotado no projeto utilizando o padrão **Gitflow**, sem dependência da biblioteca `git-flow`, seguindo também o padrão de **Commits Semânticos** e convenções de branches definidas pelo time.

---

# Estrutura de Branches

| Branch      | Objetivo                                |
| ----------- | --------------------------------------- |
| `main`      | Ambiente de produção                    |
| `develop`   | Ambiente de desenvolvimento/homologação |
| `feature/*` | Novas funcionalidades                   |
| `fix/*`     | Correções de bugs                       |
| `hotfix/*`  | Correções urgentes em produção          |
| `release/*` | Preparação de release                   |

---

# Convenção de Branches

## Features

```bash
feature/ID_ISSUE-nome-feature
```

### Exemplo

```bash
feature/123-login-google
```

---

## Fixes

```bash
fix/ID_ISSUE-nome-correcao
```

### Exemplo

```bash
fix/456-validacao-token
```

---

## Hotfix

```bash
hotfix/ID_ISSUE-nome-hotfix
```

### Exemplo

```bash
hotfix/789-corrige-timeout-api
```

---

## Releases

```bash
release/vMAJOR.MINOR.PATCH
```

### Exemplo

```bash
release/v1.4.0
```

---

# Padrão de Commits


* 👉 Consulte: [**📝 Padrão de Commits e Branches**](https://github.com/TeamStacked/PortalScrum/wiki/%F0%9F%93%9D-Padr%C3%A3o-de-Commits-e-Branches)

---

# Exemplos de Commits

## Feature

```bash
git commit -m "feat(#123): adiciona login com Google"
```

---

## Fix

```bash
git commit -m "fix(#456): corrige expiração do token JWT"
```

---

## Refactor

```bash
git commit -m "refactor(#789): simplifica serviço de cadastro"
```

---

## Docs

```bash
git commit -m "docs(#101): atualiza documentação da API"
```

---

## Test

```bash
git commit -m "test(#102): adiciona testes de autenticação"
```

---

# Fluxo Gitflow

---

# 1. Inicialização do Projeto

## Criar branch develop

```bash
git checkout main
git pull origin main

git checkout -b develop
git push -u origin develop
```

---

# 2. Fluxo de Feature

## Criar nova feature

```bash
git checkout develop
git pull origin develop

git checkout -b feature/123-login-google
```

---

## Trabalhar na feature

```bash
git add .
git commit -m "feat(#123): adiciona login com Google"
```

---

## Atualizar feature com develop

```bash
git checkout develop
git pull origin develop

git checkout feature/123-login-google
git merge develop
```

---

## Enviar feature para remoto

```bash
git push -u origin feature/123-login-google
```

---

## Finalizar feature

```bash
git checkout develop
git pull origin develop

git merge feature/123-login-google

git push origin develop
```

---

## Remover branch da feature

### Local

```bash
git branch -d feature/123-login-google
```

### Remota

```bash
git push origin --delete feature/123-login-google
```

---

# 3. Fluxo de Release

## Criar release

```bash
git checkout develop
git pull origin develop

git checkout -b release/v1.4.0
```

---

## Ajustes finais

```bash
git add .
git commit -m "chore(#200): ajustes finais da versão 1.4.0"
```

---

## Merge da release na main

```bash
git checkout main
git pull origin main

git merge release/v1.4.0
```

---

## Criar tag da release

```bash
git tag -a v1.4.0 -m "Release v1.4.0"

git push origin v1.4.0
```

---

## Merge da release na develop

```bash
git checkout develop
git pull origin develop

git merge release/v1.4.0
```

---

## Publicar alterações

```bash
git push origin main
git push origin develop
```

---

## Remover release

### Local

```bash
git branch -d release/v1.4.0
```

### Remota

```bash
git push origin --delete release/v1.4.0
```

---

# 4. Fluxo de Hotfix

## Criar hotfix

```bash
git checkout main
git pull origin main

git checkout -b hotfix/789-corrige-timeout-api
```

---

## Aplicar correção

```bash
git add .
git commit -m "fix(#789): corrige timeout em chamadas externas"
```

---

## Merge na main

```bash
git checkout main
git pull origin main

git merge hotfix/789-corrige-timeout-api
```

---

## Criar tag de hotfix

```bash
git tag -a v1.4.1 -m "Hotfix v1.4.1"

git push origin v1.4.1
```

---

## Merge na develop

```bash
git checkout develop
git pull origin develop

git merge hotfix/789-corrige-timeout-api
```

---

## Publicar alterações

```bash
git push origin main
git push origin develop
```

---

## Remover hotfix

### Local

```bash
git branch -d hotfix/789-corrige-timeout-api
```

### Remota

```bash
git push origin --delete hotfix/789-corrige-timeout-api
```

---

# Fluxo Sequencial Ilustrativo

## Exemplo completo do ciclo Gitflow

```text
main (Produção)
 │
 ├── develop (Homologação)
 │    │
 │    ├── feature/123-login-google
 │    │    ├── feat(#123): configura credenciais do Google Console
 │    │    ├── feat(#123): implementa botão de login no frontend
 │    │    ├── feat(#123): cria endpoint de callback no backend
 │    │    └── fix(#123): ajusta erro de redirecionamento em produção
 │    │
 │    │           [ ABRIR PULL REQUEST ]
 │    │      (Review de código e CI no GitHub)
 │    │                   │
 │    ├── << MERGE PULL REQUEST #123 >>
 │    │
 │    └── release/v1.4.0
 │         └── chore(#200): ajustes finais de versão
 │
 └── main
      └── tag: v1.4.0
```

---

# Detalhamento da Etapa de Pull Request

No Gitflow moderno, o merge de uma `feature` para a `develop` não deve ser feito localmente se você trabalha em equipe. O processo segue este padrão:

### 1. Enviar para o GitHub

Após realizar todos os commits na sua branch local:

```bash
git push origin feature/123-login-google

```

### 2. Abrir o Pull Request (PR)

No GitHub, você verá um aviso para abrir um PR. As configurações devem ser:

* **base:** `develop`
* **compare:** `feature/123-login-google`

> **Nota:** Durante o PR, o time revisa o código, os testes automatizados são executados e, se tudo estiver correto, o merge é aprovado.

### 3. Finalizar e Limpar

Após o botão **"Merge pull request"** ser clicado no GitHub, você limpa seu ambiente local:

```bash
git checkout develop
git pull origin develop
git branch -d feature/123-login-google

```

---

## Dica de Boas Práticas para PRs

* **Descrição clara:** Explique *o que* foi feito e *como* testar.
* **Small PRs:** Se uma feature tiver commits demais (ex: 20+), considere quebrá-la em sub-tasks para facilitar a revisão.
* **Sincronização:** Se a `develop` avançou enquanto você trabalhava, faça um `git merge develop` na sua branch de feature antes de finalizar o PR para resolver conflitos antecipadamente.

---

# Fluxo de Hotfix Ilustrado

```text
main
 │
 ├── tag: v1.4.0 (Bug crítico detectado aqui!)
 │
 ├── hotfix/789-corrige-timeout-api
 │    └── fix(#789): aumenta timeout do proxy reverso
 │
 ├── [ PULL REQUEST: hotfix -> main ]
 ├── [ PULL REQUEST: hotfix -> develop ]
 │
 └── tag: v1.4.1
```

---

# Fluxo Sequencial Real

## 1. Criar feature

```bash
git checkout develop
git checkout -b feature/321-upload-avatar
```

---

## 2. Desenvolver

```bash
git add .
git commit -m "feat(#321): adiciona upload de avatar"
```

---

## 3. Publicar branch

```bash
git push -u origin feature/321-upload-avatar
```

---

## 4. Abrir Pull Request

```text
feature/321-upload-avatar -> develop
```

---

## 5. Aprovação e merge

```bash
git checkout develop
git merge feature/321-upload-avatar
```

---

## 6. Criar release

```bash
git checkout -b release/v1.5.0
```

---

## 7. Publicar release

```bash
git checkout main
git merge release/v1.5.0
```

---

## 8. Criar tag

```bash
git tag -a v1.5.0 -m "Release v1.5.0"
```

---

# Boas práticas

* Nunca desenvolver diretamente na `main`
* Toda feature deve partir da `develop`
* Toda hotfix deve partir da `main`
* Sempre utilizar Pull Requests
* Remover branches finalizadas
* Utilizar commits semânticos
* Associar commits e branches ao ID da issue
* Criar tags para releases
* Manter `develop` sincronizada
* Fazer merge frequente da `develop`

---

# Estrutura Recomendada

```text
main
 └── develop
      ├── feature/*
      ├── fix/*
      ├── release/*
      └── hotfix/*
```

---

# Referências

* [[Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/)](https://www.conventionalcommits.org/pt-br/v1.0.0/)
* [[Gitflow Workflow (Atlassian)](https://www.atlassian.com/br/git/tutorials/comparing-workflows/gitflow-workflow)](https://www.atlassian.com/br/git/tutorials/comparing-workflows/gitflow-workflow)
* [[Gitflow Original](https://nvie.com/posts/a-successful-git-branching-model/)](https://nvie.com/posts/a-successful-git-branching-model/)