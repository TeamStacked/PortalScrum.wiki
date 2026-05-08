Para garantir a rastreabilidade com o **GitHub Projects** e as **Issues**, adotamos os seguintes padrões:

### Commits

As mensagens devem referenciar o ID da Issue com `#`:

- `tipo (#id_issue): descrição clara`
- _Exemplo:_ `feat (#1): implementar hash de senha no cadastro`

### Branches

As branches devem ser criadas a partir de uma Issue:

- `tipo/id_issue-descrição-breve`
- _Exemplo:_ `feat/1-hash-senha`

**Tipos permitidos:**

| Tipo           | Descrição                                                              |
| :------------- | :--------------------------------------------------------------------- |
| **`feat`**     | Adição de um novo recurso ou funcionalidade.                           |
| **`fix`**      | Correção de um erro ou bug.                                            |
| **`docs`**     | Alterações apenas na documentação (ex: README).                        |
| **`style`**    | Ajustes de formatação, lint, pontos e vírgulas, etc.                   |
| **`refactor`** | Mudanças no código que não alteram a funcionalidade (ex: performance). |
| **`test`**     | Criação, alteração ou exclusão de testes unitários.                    |
| **`chore`**    | Mudanças em build, configurações, pacotes ou `.gitignore`.             |
| **`cleanup`**  | Limpeza de código (remover comentários ou trechos inúteis).            |
| **`remove`**   | Exclusão de arquivos, diretórios ou funções obsoletas.                 |

---
