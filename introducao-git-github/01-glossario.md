# 📖 Glossário Técnico

> Referência dos principais termos utilizados ao longo do curso, organizados por escopo conceitual.

---

## 📑 Sumário

- [🔀 Git](#-git)
- [🐙 GitHub](#-github)

---

## 🔀 Git

<table>
<tr><td width="200"><b>🌿 Branch</b></td><td>Ponteiro móvel que referencia uma sequência de commits, permitindo isolar uma linha de desenvolvimento (feature, correção etc.) sem interferir na branch principal.</td></tr>
<tr><td><b>📸 Commit</b></td><td>Snapshot do estado dos arquivos em um determinado momento, registrado no histórico do repositório com metadados (autor, data, mensagem, hash).</td></tr>
<tr><td><b>🔗 Merge</b></td><td>Operação que integra o histórico de commits de uma branch em outra, criando (na maioria dos casos) um commit de merge que une os dois históricos.</td></tr>
<tr><td><b>📐 Rebase</b></td><td>Operação que reescreve o histórico de commits, reaplicando-os sobre uma nova base. Utilizado para manter um histórico linear, evitando commits de merge desnecessários — porém altera hashes existentes, exigindo cautela em branches compartilhadas.</td></tr>
<tr><td><b>📥 Clone</b></td><td>Cria uma cópia local completa de um repositório remoto, incluindo todo o histórico de commits e branches.</td></tr>
<tr><td><b>🍴 Fork</b></td><td>Cópia independente de um repositório de terceiros, criada no namespace do próprio usuário. Diferente do clone, o fork existe como entidade própria no GitHub, permitindo contribuições via Pull Request para o repositório original (<i>upstream</i>).</td></tr>
<tr><td><b>🌐 Remote</b></td><td>Referência a um repositório hospedado remotamente (tipicamente no GitHub), configurada com um alias — por convenção, <code>origin</code>.</td></tr>
<tr><td><b>🏷️ Tag</b></td><td>Referência fixa (imutável) a um commit específico, comumente usada para marcar releases ou versões estáveis do projeto.</td></tr>
<tr><td><b>📦 Stash</b></td><td>Mecanismo que armazena temporariamente alterações não commitadas, permitindo alternar de branch sem necessidade de commit ou descarte das mudanças em andamento.</td></tr>
</table>

---

## 🐙 GitHub

<table>
<tr><td width="200"><b>🐞 Issues</b></td><td>Sistema de rastreamento de tarefas, bugs e melhorias associado a um repositório.</td></tr>
<tr><td><b>🔃 Pull Request</b></td><td>Mecanismo que solicita a incorporação de alterações de uma branch (ou fork) em outra, viabilizando revisão, discussão e checks automatizados antes do merge.</td></tr>
<tr><td><b>📚 Wiki</b></td><td>Espaço de documentação vinculado ao repositório, editável de forma colaborativa.</td></tr>
<tr><td><b>⚙️ Actions</b></td><td>Sistema de automação (CI/CD) nativo do GitHub, disparado por eventos do repositório (push, pull request etc.) para execução de testes, builds e deploys.</td></tr>
<tr><td><b>🌍 GitHub Pages</b></td><td>Serviço de hospedagem de sites estáticos servidos diretamente a partir de um repositório.</td></tr>
<tr><td><b>🤝 Collaborator</b></td><td>Usuário com permissão de contribuição direta (push) em um repositório específico.</td></tr>
<tr><td><b>🏢 Organization</b></td><td>Conta do GitHub que agrupa múltiplos repositórios e membros sob uma entidade coletiva, com controle de permissões granular.</td></tr>
<tr><td><b>✂️ Gist</b></td><td>Repositório minimalista, geralmente utilizado para compartilhar trechos de código isolados.</td></tr>
<tr><td><b>🔍 Code Review</b></td><td>Processo de avaliação de código por outros membros da equipe, tipicamente conduzido dentro de um Pull Request, com foco em qualidade e identificação de problemas.</td></tr>
<tr><td><b>📦 Dependency</b></td><td>Biblioteca ou pacote externo do qual o projeto depende para funcionar.</td></tr>
<tr><td><b>📋 Contributing Guidelines</b></td><td>Documento que define as regras e o processo esperado para contribuições externas a um projeto.</td></tr>
</table>

---

<div align="center">
<sub>Glossário mantido como parte do repositório de estudos — DIO GitHub Certification</sub>
</div>
