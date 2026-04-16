Para garantir a rastreabilidade com o **GitHub Projects** e as **Issues**, adotamos os seguintes padrões:

### Commits

As mensagens devem referenciar o ID da Issue com `#`:

`tipo (#id_issue): descrição clara`

_Exemplo:_ `feat (#1): implementar hash de senha no cadastro`

### Branches

As branches devem ser criadas a partir de uma Issue:

`tipo/id_issue-descrição-breve`

_Exemplo:_ `feat/1-hash-senha`

**Tipos permitidos:** 
* `feat`
* `fix`
* `docs`
* `style`
* `refactor`
* `test`
* `chore`

Ou seja, ao criar a **branch** pela **Issue** no **GitHub**, editar o nome padrão da branch acrescentando o `tipo`.
