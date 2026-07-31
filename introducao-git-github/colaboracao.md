# 🤝 Colaboração com o GitHub

O GitHub foi desenvolvido para facilitar o desenvolvimento colaborativo de software. Além de armazenar o código-fonte, ele oferece diversos recursos que ajudam equipes a organizar tarefas, revisar alterações, documentar projetos e acompanhar todo o histórico de desenvolvimento.

A seguir, conheça alguns dos principais conceitos utilizados no GitHub.

---

## 📦 O que é um repositório?

Um repositório é o espaço onde ficam armazenados todos os arquivos de um projeto.

Ele funciona como uma pasta inteligente que, além de guardar o código-fonte, registra todo o histórico de alterações realizadas ao longo do desenvolvimento. Dessa forma, é possível acompanhar a evolução do projeto, restaurar versões anteriores e colaborar com outras pessoas de forma organizada.

Em um repositório também podem ser armazenados documentos, imagens, arquivos de configuração, scripts e qualquer outro recurso necessário para o projeto.

---

## 🌿 O que são branches?

Uma **branch** é uma linha de desenvolvimento independente dentro de um repositório.

Ela permite criar um ambiente separado para desenvolver novas funcionalidades, corrigir erros ou realizar testes sem modificar diretamente a versão principal do projeto.

Esse isolamento possibilita que várias pessoas trabalhem simultaneamente em diferentes partes do sistema sem gerar conflitos desnecessários.

Após a conclusão das alterações, a branch pode ser integrada novamente à branch principal por meio de um processo chamado **merge**.

> 💡 Atualmente, a branch principal dos novos repositórios costuma receber o nome **main**.

---

## 🔃 Pull Request (PR) e Merge

### Pull Request (PR)
O **Pull Request (PR)** é uma solicitação para que as alterações realizadas em uma branch sejam analisadas e incorporadas ao projeto principal.

Antes da integração, outros colaboradores podem revisar o código, fazer comentários, solicitar ajustes e aprovar as mudanças.

Esse processo melhora a qualidade do código e reduz a chance de erros serem adicionados ao projeto.

### Merge
O **merge** é a operação responsável por unir o conteúdo de duas branches.

Após a aprovação de um Pull Request (ou quando não há necessidade de revisão), o merge incorpora as alterações desenvolvidas em uma branch para outra, normalmente para a branch **main**.

---

## 🍴 O que é um Fork?

Um **Fork** é uma cópia completa de um repositório para a sua própria conta no GitHub.

Esse recurso é muito utilizado em projetos de código aberto, permitindo que qualquer pessoa faça alterações sem modificar o repositório original.

Caso queira contribuir com o projeto, basta enviar um **Pull Request**, para que os mantenedores analisem e decidam se as alterações serão incorporadas ao código principal.

---

## 🐞 O que são Issues?

As **Issues** são utilizadas para registrar e acompanhar atividades relacionadas ao projeto. Elas podem representar:

- 🔧 Correções de bugs
- ✨ Novas funcionalidades
- 📈 Melhorias
- ❓ Dúvidas
- 💬 Discussões técnicas
- 📋 Planejamento de tarefas

Além disso, é possível atribuir responsáveis, definir prazos, utilizar etiquetas (*labels*), organizar prioridades e acompanhar o andamento de cada atividade.

As Issues facilitam a comunicação entre os membros da equipe e ajudam na organização do desenvolvimento.

---

## 📚 Wikis no GitHub

A **Wiki** é uma área destinada à documentação do projeto.

Ela permite criar páginas com informações importantes, como tutoriais, guias de instalação, documentação técnica, regras de contribuição e perguntas frequentes.

### ✅ Principais vantagens
- Centraliza a documentação do projeto
- Permite colaboração entre os membros da equipe
- Mantém um histórico de alterações
- Facilita o acesso às informações mais importantes

### 🛠️ Como utilizar uma Wiki
1. Acesse o repositório no GitHub.
2. Clique na aba **Wiki**.
3. Caso ainda não exista uma Wiki, crie uma nova.
4. Adicione ou edite páginas utilizando Markdown.
5. Salve as alterações.

Sempre que uma página for modificada, o GitHub registra uma nova versão, permitindo consultar ou restaurar revisões anteriores.

---

## ✂️ Gists no GitHub

Os **Gists** são pequenos repositórios independentes utilizados para compartilhar trechos de código, anotações, exemplos ou scripts.

Diferentemente de um repositório tradicional, um Gist normalmente contém apenas um ou poucos arquivos e é voltado para compartilhamentos rápidos.

### ✅ Principais vantagens
- Compartilhar pequenos trechos de código
- Criar exemplos simples
- Publicar scripts
- Armazenar anotações em Markdown
- Compartilhar conteúdo por meio de um link

### 🛠️ Como criar um Gist
1. Acesse a página de Gists do GitHub.
2. Adicione o código ou texto desejado.
3. Informe um nome para o arquivo e uma descrição.
4. Escolha a visibilidade (público ou secreto).
5. Clique em **Create Gist**.

Assim como os repositórios, os Gists possuem histórico de versões e também podem receber forks.

---

## 📛 Observação sobre a branch principal

Antigamente, era comum que a branch principal de um repositório fosse chamada **master**.

Atualmente, a maioria das plataformas e organizações adotou **main** como nome padrão. Essa mudança busca utilizar uma terminologia mais inclusiva e padronizar os novos projetos criados em plataformas como o GitHub.

> 💡 Vale destacar que repositórios antigos ainda podem utilizar o nome **master**, mas isso não altera o funcionamento do Git.

---

> **Observação:** existem diferentes maneiras de criar repositórios, configurar branches e colaborar em projetos utilizando o GitHub. Os procedimentos apresentados representam uma abordagem inicial, simples e suficiente para compreender os principais conceitos. À medida que o aprendizado avança, outras formas de gerenciamento e colaboração poderão ser exploradas.

---

# 📤 Adicionar, Realizar Commit e Enviar Arquivos para o GitHub

Depois de criar ou clonar um repositório, o próximo passo é registrar as alterações realizadas e enviá-las para o GitHub.

Esse processo normalmente envolve quatro etapas:

1. Inicializar ou clonar um repositório.
2. Adicionar os arquivos modificados à área de preparação (*staging area*).
3. Criar um commit com uma mensagem descritiva.
4. Enviar as alterações para o repositório remoto.

---

## 1️⃣ Inicializar ou clonar um repositório

Caso esteja iniciando um projeto do zero, crie um novo repositório Git com o comando:

```bash
git init
```

Se o repositório já existir no GitHub, basta cloná-lo para o computador:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

Após a clonagem, todos os arquivos e o histórico do projeto serão copiados para sua máquina.

---

## 2️⃣ Adicionar arquivos ao staging

Depois de criar ou modificar arquivos, é necessário adicioná-los à **Staging Area**, que é a área onde o Git prepara as alterações antes de registrá-las em um commit.

Para adicionar todos os arquivos modificados:
```bash
git add .
```

Para adicionar apenas um arquivo específico:
```bash
git add nome-do-arquivo
```

> 💡 Você também pode executar `git status` para verificar quais arquivos foram modificados e quais já estão prontos para serem commitados.

---

## 3️⃣ Criar um commit

Após adicionar os arquivos ao staging, registre as alterações criando um commit:

```bash
git commit -m "Mensagem do commit"
```

A mensagem deve descrever, de forma objetiva, o que foi alterado no projeto.

**Exemplos:**
- `git commit -m "Adiciona tela de login"`
- `git commit -m "Corrige erro na validação do formulário"`
- `git commit -m "Atualiza documentação"`

Cada commit representa um ponto no histórico do projeto, permitindo acompanhar todas as modificações realizadas ao longo do desenvolvimento.

---

## 4️⃣ Conectar o repositório local ao GitHub

Se o projeto ainda não estiver vinculado a um repositório remoto, utilize o comando:

```bash
git remote add origin https://github.com/seu-usuario/seu-repositorio.git
```

O nome **origin** é apenas um apelido para identificar o repositório remoto principal.

Você pode verificar os repositórios remotos configurados com:

```bash
git remote -v
```

---

## 5️⃣ Enviar as alterações para o GitHub

Depois de criar o commit, envie as alterações para o repositório remoto:

```bash
git push -u origin main
```

Caso sua branch principal tenha outro nome, substitua **main** pelo nome correspondente.

**Exemplo:**
```bash
git push -u origin minha-branch
```

A opção `-u` (ou `--set-upstream`) define a branch remota como padrão para aquela branch local. Assim, nos próximos envios, será suficiente executar apenas:

```bash
git push
```

---

## 🔄 Fluxo Básico de Trabalho

Na maioria dos projetos, o fluxo de trabalho com Git segue a seguinte sequência:

```mermaid
flowchart TD
    A[Criar ou modificar arquivos] --> B[git status]
    B --> C[git add]
    C --> D[git commit]
    D --> E[git push]
    E --> F[GitHub atualizado]
```

Esse processo registra as alterações no histórico do Git e sincroniza o projeto local com o repositório hospedado no GitHub.

---

<div align="center">
<sub>Repositório de estudos — DIO GitHub Certification</sub>
</div>