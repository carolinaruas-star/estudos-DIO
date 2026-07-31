# 📝 Formatação com Markdown

O **Markdown** é uma linguagem de marcação leve utilizada para criar documentos formatados de maneira simples e rápida. Sua principal vantagem é permitir a escrita de textos estruturados sem a complexidade do HTML.

No GitHub, além da sintaxe tradicional do Markdown, existe o **GitHub Flavored Markdown (GFM)**, que adiciona recursos exclusivos para integração com repositórios, Issues, Pull Requests e outros elementos da plataforma.

---

## 📖 O que é Markdown?

Markdown é uma linguagem criada para facilitar a escrita de documentos utilizando apenas texto simples.

Com ela é possível criar títulos, listas, tabelas, links, imagens, blocos de código e diversos outros elementos utilizando uma sintaxe simples e intuitiva.

Embora o HTML ofereça muito mais possibilidades de formatação, o Markdown é mais fácil de escrever, ler e manter, sendo amplamente utilizado em documentações técnicas, arquivos **README**, Wikis e páginas de projetos.

---

## ✏️ Sintaxe Básica

### 🔸 Texto em itálico

Para destacar um texto em itálico, utilize um único asterisco (`*`) ou um único sublinhado (`_`):

```markdown
*Texto em itálico*
_Texto em itálico_
```

**Resultado:** *Texto em itálico*

### 🔸 Texto em negrito

Para criar um texto em negrito, utilize dois asteriscos (`**`) ou dois sublinhados (`__`):

```markdown
**Texto em negrito**
__Texto em negrito__
```

**Resultado:** **Texto em negrito**

### 🔸 Negrito e itálico

Também é possível combinar os dois estilos:

```markdown
***Texto em negrito e itálico***

ou

**_Texto em negrito e itálico_**
```

**Resultado:** ***Texto em negrito e itálico***

### 🔸 Caracteres especiais

Caso seja necessário exibir caracteres utilizados pela própria sintaxe do Markdown, utilize a barra invertida (`\`) como caractere de escape:

```markdown
\*\*Texto comum\*\*
```

**Resultado:** \*\*Texto comum\*\*

---

## 🔠 Cabeçalhos

Os títulos são criados utilizando o símbolo `#`. A quantidade de cerquilhas define o nível do título:

```markdown
# Título 1
## Título 2
### Título 3
#### Título 4
##### Título 5
###### Título 6
```

---

## 🔗 Links

Para criar um link:

```markdown
[Site do GitHub](https://github.com)
```

**Resultado:** [Site do GitHub](https://github.com)

---

## 🖼️ Imagens

A sintaxe para inserir imagens é semelhante à dos links, com uma exclamação (`!`) antes dos colchetes:

```markdown
![Descrição da imagem](URL_DA_IMAGEM)
```

**Exemplo:**

```markdown
![Logo do GitHub](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)
```

---

## 📋 Listas

### Lista não ordenada

Utilize `-`, `*` ou `+`:

```markdown
- Item 1
- Item 2
  - Subitem
- Item 3
```

**Resultado:**
- Item 1
- Item 2
  - Subitem
- Item 3

### Lista ordenada

```markdown
1. Primeiro
2. Segundo
3. Terceiro
```

**Resultado:**
1. Primeiro
2. Segundo
3. Terceiro

---

## 📊 Tabelas

As tabelas são criadas utilizando barras verticais (`|`) e hífens (`-`):

```markdown
| Nome | Idade |
|------|-------|
| Ana  | 25    |
| João | 30    |
```

**Resultado:**

| Nome | Idade |
| --- | --- |
| Ana | 25 |
| João | 30 |

---

## 💬 Citações

Para criar um bloco de citação, utilize `>`:

```markdown
> Esta é uma citação.
```

**Resultado:**
> Esta é uma citação.

---

## 🧩 HTML Inline

Quando algum recurso não estiver disponível no Markdown, é possível utilizar HTML diretamente.

**Exemplo de quebra de linha:**
```html
Primeira linha<br>
Segunda linha
```

---

## 💻 Código Inline

Para destacar pequenos trechos de código, utilize uma única crase:

```markdown
Use o comando `git status`.
```

**Resultado:** Use o comando `git status`.

---

## 🧱 Blocos de Código

Para inserir códigos com múltiplas linhas, utilize três crases:

````markdown
```bash
git status
git add .
git commit -m "Primeiro commit"
```
````

**Resultado:**
```bash
git status
git add .
git commit -m "Primeiro commit"
```

O GitHub também oferece destaque de sintaxe para diversas linguagens, bastando informar o nome da linguagem após as três crases. Exemplos:

`bash` · `python` · `javascript` · `java` · `csharp` · `sql` · `html` · `css`

---

## 🐙 Recursos do GitHub Flavored Markdown (GFM)

Além da sintaxe tradicional do Markdown, o GitHub adiciona diversos recursos próprios.

### 🔢 Referenciar Issues e Pull Requests

Você pode criar links automaticamente para Issues e Pull Requests utilizando o número correspondente:

```markdown
#15
```

Também é possível especificar outro repositório:

```markdown
usuario/repositorio#15
```

### 🔗 Referenciar commits

Basta informar o SHA (hash) completo ou abreviado do commit:

```
8304e9c
```

Ou:

```
usuario/repositorio@8304e9c
```

O GitHub cria automaticamente o link para esse commit.

### 👤 Mencionar usuários

Utilize `@` seguido do nome do usuário:

```markdown
@octocat
```

A pessoa mencionada receberá uma notificação. Também é possível mencionar equipes dentro de organizações.

### ✅ Listas de tarefas

As listas de tarefas permitem acompanhar o andamento de atividades:

```markdown
- [x] Criar projeto
- [x] Configurar Git
- [ ] Publicar documentação
```

**Resultado:**
- [x] Criar projeto
- [x] Configurar Git
- [ ] Publicar documentação

---

## ⚡ Comandos de Barra (Slash Commands)

O GitHub disponibiliza comandos iniciados por `/` para agilizar a criação de conteúdo em Issues, Pull Requests e Discussões:

| Comando | Função |
| --- | --- |
| `/code` | Insere um bloco de código |
| `/details` | Cria uma seção expansível |
| `/saved-replies` | Insere uma resposta salva |
| `/table` | Gera uma tabela Markdown |
| `/tasklist` | Cria uma lista de tarefas |
| `/template` | Insere um modelo de Issue ou Pull Request |

---

## 📌 Resumo

O Markdown é uma linguagem simples e eficiente para criar documentos bem estruturados utilizando apenas texto.

No GitHub, o **GitHub Flavored Markdown (GFM)** amplia suas funcionalidades, permitindo integrar elementos da plataforma, como Issues, Pull Requests, commits, listas de tarefas, menções de usuários e comandos especiais.

Por isso, o Markdown tornou-se o padrão para a criação de **README.md**, documentações técnicas, Wikis, Gists, Issues e Pull Requests em projetos hospedados no GitHub.

---

<div align="center">
<sub>Repositório de estudos — DIO GitHub Certification</sub>
</div>