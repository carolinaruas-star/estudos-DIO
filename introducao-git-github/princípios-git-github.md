# 🔀🐙 Git e GitHub: Fundamentos e Relação Arquitetural

---

## 🔀 Git — Sistema de Controle de Versão Distribuído (DVCS)

Git é um DVCS criado por Linus Torvalds em 2005, projetado para gerenciar projetos de qualquer escala com performance e integridade de dados como prioridades centrais. Diferente de sistemas centralizados (como SVN), no Git cada colaborador possui uma cópia completa do repositório — incluindo todo o histórico de commits — o que elimina a dependência de um servidor central para a maioria das operações.

### 🧬 Estrutura interna

- Cada alteração confirmada gera um **commit**, que armazena um snapshot do estado dos arquivos, metadados (autor, data, mensagem) e um **hash SHA-1** (ou SHA-256, em versões mais recentes) que identifica unicamente aquele commit.
- Os commits formam um grafo acíclico dirigido (**DAG**), onde cada commit referencia seu(s) predecessor(es), possibilitando o rastreamento completo do histórico e o suporte a operações como merge e rebase.
- O Git opera em três áreas principais:

| Área | Descrição |
| --- | --- |
| 📁 **Working directory** | Arquivos modificados |
| 🗂️ **Staging area / index** | Mudanças preparadas para commit |
| 🗄️ **Repository** | Histórico commitado |

---

## 🐙 GitHub — Plataforma de Hospedagem e Colaboração

Lançado em 2008, o GitHub é um serviço que hospeda repositórios Git remotamente, adicionando uma camada de infraestrutura colaborativa sobre o protocolo Git. Ele não altera o funcionamento interno do Git — a comunicação entre cliente e servidor continua ocorrendo via protocolos padrão (**HTTPS** ou **SSH**) — mas expande o ecossistema com funcionalidades de gerenciamento de projeto.

---

## 🔗 Relação Técnica entre as Duas Ferramentas

### 1️⃣ Modelo remoto e sincronização
O Git gerencia repositórios locais e remotos através de referências (`remotes`), permitindo operações como `push`, `pull` e `fetch`. O GitHub atua como um desses remotos, geralmente configurado como `origin`, hospedando o repositório compartilhado que centraliza a colaboração da equipe.

### 2️⃣ Fluxos de colaboração (branching strategies)
O Git fornece a infraestrutura para branches (referências móveis a commits), permitindo isolamento de contexto para desenvolvimento paralelo. O GitHub implementa fluxos de trabalho sobre essa base, como o **Pull Request** — um mecanismo que compara o estado entre duas branches (ou entre um fork e o repositório original), possibilita revisão de código via comentários inline, executa checks automatizados (CI/CD) e formaliza o merge.

### 3️⃣ Forks vs. Branches
Enquanto uma branch existe dentro do mesmo repositório, um **fork** é uma cópia completa do repositório em outro namespace (geralmente na conta de outro usuário), com histórico de commits independente. Isso é uma construção do GitHub, não do Git em si — o Git não possui o conceito nativo de "fork"; a plataforma implementa isso via cópia de repositório no lado do servidor, mantendo a possibilidade de sincronização com o `upstream` original.

### 4️⃣ Integração e automação
O GitHub estende o modelo de versionamento com:

- 🐞 **Issues** — rastreamento de tarefas/bugs
- 📋 **Projects** — kanban / gestão
- ⚙️ **Actions** — pipelines de CI/CD nativos, disparados por eventos do repositório como push ou pull request
- 🔔 **Webhooks** — integração com sistemas externos

### 5️⃣ Camada de apresentação
Operações Git como `commit`, `diff`, `log`, `blame` e `merge` são expostas na interface web do GitHub, traduzindo comandos de terminal em visualizações gráficas (grafos de commits, diffs coloridos, histórico de blame por linha).

---

## 📊 Síntese Conceitual

| Aspecto | 🔀 Git | 🐙 GitHub |
| --- | --- | --- |
| **Natureza** | Ferramenta (protocolo + CLI) | Plataforma (serviço web) |
| **Escopo** | Controle de versão local/distribuído | Hospedagem + colaboração + automação |
| **Execução** | Local, via terminal ou GUI clients | Remota, via navegador ou API |
| **Conceitos-chave** | Commit, branch, merge, rebase | Pull Request, Fork, Issues, Actions |

---

# ⚙️ Configuração do Git

---

## 🪟 Instalação no Windows

O processo de instalação segue três etapas principais:

### 1️⃣ Obtenção do instalador
O pacote oficial está disponível em [gitforwindows.org](https://gitforwindows.org). Basta acessar o site e iniciar o download através do botão correspondente.

### 2️⃣ Execução da instalação
Ao rodar o instalador, o processo é guiado por um assistente (*wizard*). Para a maioria dos casos de uso, as opções padrão sugeridas são suficientes — alterações só são recomendadas caso haja necessidade específica de configuração (como escolha de editor de texto padrão ou variáveis de PATH).

### 3️⃣ Configuração das credenciais
Após a instalação, o **Git Bash** é disponibilizado como terminal integrado. Nele, é necessário definir a identidade que será associada aos commits:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

> 💡 Essa configuração é armazenada globalmente (flag `--global`) e será aplicada a todos os repositórios do usuário na máquina, a menos que sobrescrita localmente em um projeto específico.

---

## 🐧 Instalação no Linux

### 1️⃣ Instalação via gerenciador de pacotes
A instalação varia conforme a distribuição, já que cada família utiliza um gerenciador de pacotes diferente:

**Debian / Ubuntu:**
```bash
sudo apt-get update
sudo apt-get install git
```

**Red Hat / Fedora:**
```bash
sudo yum install git
```

### 2️⃣ Configuração das credenciais
Independentemente da distribuição, a configuração de identidade segue o mesmo padrão usado no Windows:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

---

# 📜 Principais Comandos do Git

Referência dos comandos essenciais do Git, agrupados por finalidade dentro do fluxo de versionamento.

## 🚀 Inicialização e obtenção de repositórios

| Comando | Função |
| --- | --- |
| `git init` | Cria a estrutura `.git` no diretório atual, transformando-o em um repositório versionado |
| `git clone [URL]` | Copia um repositório remoto (incluindo histórico completo) para a máquina local |

## 📥 Ciclo de staging e commit

| Comando | Função |
| --- | --- |
| `git add .` | Move as alterações do diretório de trabalho para a staging area, preparando-as para o commit |
| `git commit -m "mensagem"` | Registra permanentemente as alterações presentes na staging area, associando uma mensagem descritiva |
| `git status` | Exibe o estado atual dos arquivos: modificados, staged ou não rastreados |
| `git diff` | Compara as alterações do diretório de trabalho contra o que já está na staging area (mudanças ainda não adicionadas) |
| `git log` | Lista o histórico de commits do repositório |

## 🌿 Gerenciamento de branches

| Comando | Função |
| --- | --- |
| `git branch` | Lista as branches locais, sinalizando qual está ativa |
| `git branch [nome]` | Cria uma nova branch a partir do commit atual |
| `git checkout [nome]` | Alterna o HEAD para a branch especificada |
| `git merge [branch]` | Integra o histórico de outra branch na branch atualmente ativa |

## 🌐 Sincronização com repositórios remotos

| Comando | Função |
| --- | --- |
| `git remote -v` | Lista os remotos configurados e suas URLs |
| `git remote add [nome] [URL]` | Registra um novo repositório remoto sob um alias |
| `git fetch` | Baixa atualizações do remoto sem aplicá-las automaticamente às branches locais |
| `git pull` | Executa `fetch` seguido de `merge`, atualizando a branch local com o conteúdo do remoto |
| `git push [remoto] [branch]` | Envia os commits locais para a branch correspondente no remoto |

## ↩️ Reversão e remoção de arquivos

| Comando | Função |
| --- | --- |
| `git reset [arquivo]` | Remove o arquivo especificado da staging area, sem descartar as alterações no diretório de trabalho |
| `git rm [arquivo]` | Exclui o arquivo do repositório e agenda essa remoção para o próximo commit |

---

> ⚠️ **Nota técnica:** vale destacar a diferença entre `git fetch` e `git pull` — o primeiro apenas atualiza as referências remotas localmente, permitindo revisar as mudanças antes de integrá-las; o segundo já aplica o merge automaticamente, o que pode gerar conflitos inesperados se houver divergência entre as branches.

---

<div align="center">
<sub>Repositório de estudos — DIO GitHub Certification</sub>
</div>