<img width="1356" height="720" alt="image" src="https://github.com/user-attachments/assets/d3087479-496c-4423-90a0-0ed2e605f0b4" /><br />

Ao invés de uma única ramificação `main`, esse fluxo de trabalho usa duas ramificações para registrar o histórico do projeto. A ramificação `main` armazena o histórico do lançamento oficial, e a ramificação `develop` serve como uma ramificação de integração para recursos.

## Main

É a ramificação principal e padrão em um repositório Git, representando o código-fonte estável, confiável e funcional do projeto.

## Develop

A ramificação `develop` serve como uma ramificação de integração para recursos.

## Release

Uma vez que a ramificação `develop` adquiriu recursos suficientes para um lançamento (ou uma data de lançamento predeterminada está se aproximando), você bifurca uma ramificação `release` a partir da ramificação `develop`. Criar esta ramificação dá início ao próximo ciclo de lançamento, portanto nenhum novo recurso pode ser adicionado depois deste ponto — apenas atualizações de segurança, geração de documentação e outras tarefas relacionadas ao lançamento devem ir nesta ramificação. Quando estiver pronta para ser lançada, a ramificação `release` passa por merge para a ramificação `main` e é marcada com o número da versão. Ela também deve passar por merge de volta para a ramificação `develop`, que pode ter progredido desde que o lançamento foi iniciado.

## Hotfix

As ramificações de manutenção ou de “`hotfix`” são usadas para corrigir com rapidez lançamentos de produção. As ramificações de `hotfix` se parecem muito com ramificações `release` e `feature`, com a diferença de serem baseadas na ramificação `main` ao invés da ramificação `develop`. Esta é a única ramificação que deve ser bifurcada direto da ramificação `main`. Assim que a correção é concluída, deve ser feito o merge dela tanto na ramificação `main` quanto na ramificação `develop` (ou na ramificação release atual) e a ramificação `main` deve ser marcada com um número de versão atualizado.

## Feature

As ramificações de recurso (`feature`) são em geral criadas a partir da ramificação de desenvolvimento (`develop`) mais recente.

# Biblioteca de Extensão `git-flow`

Ao utilizar a biblioteca de extensão do git-flow, executar `git flow init` no repositório existente vai criar uma ramificação de `develop`:

```
$ git flow init

Initialized empty Git repository in ~/project/.git/
No branches exist yet. Base branches must be created now.
Branch name for production releases: [main]
Branch name for "next release" development: [develop]

How to name your supporting branch prefixes?
Feature branches? [feature/]
Release branches? [release/]
Hotfix branches? [hotfix/]
Support branches? [support/]
Version tag prefix? []

$ git branch
* develop
 main
```

## Criação da ramificação de recurso

```
git flow feature start feature_branch
```

## Finalização da ramificação de recurso

```
git flow feature finish feature_branch
```

## Elaboração de ramificação de lançamento

```
$ git flow release start 0.1.0
Switched to a new branch 'release/0.1.0'
```

## Finalização da ramificação de lançamento

```
git flow release finish '0.1.0'
```

## Criação de ramificação de hotflix

```
git flow hotfix start hotfix_branch
```

## Finalização da ramificação de hotfix

```
git flow hotfix finish hotfix_branch
```

## Resumo

### O Gitflow Workflow é:

1. Uma ramificação `develop` é criada a partir da `main`
2. Uma ramificação `release` é criada a partir da ramificação `develop`
3. As ramificações `feature` são criadas a partir da ramificação `develop`
4. Quando uma `feature` é concluída, ela é mesclado na ramificação `develop`
5. Quando a ramificação `release` é feita, é feito o merge dela na ramificação `develop` e na `main`
6. Se for detectado um erro na `main`, uma ramificação de `hotfix` vai ser criada a partir da `main`
7. Depois que o `hotfix` for concluído, ele passa por merge para a ramificação `develop` e à `main`