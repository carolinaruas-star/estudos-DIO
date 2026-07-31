# 🔐 Autenticações no GitHub

O GitHub disponibiliza diferentes formas de autenticação para acessar contas e repositórios. Cada método possui características específicas e níveis distintos de segurança.

---

## 👤 Nome de usuário e senha

A forma mais básica de autenticação é utilizar o nome de usuário juntamente com a senha da conta. Embora seja simples, esse método não é considerado o mais seguro, principalmente quando utilizado para acessar informações importantes ou realizar operações pela linha de comando. Por esse motivo, o GitHub recomenda o uso de alternativas mais seguras.

## 🔑 Token de Acesso Pessoal (Personal Access Token - PAT)

O Token de Acesso Pessoal (PAT) funciona como uma credencial que substitui a senha tradicional ao utilizar o GitHub por meio da API ou do Git na linha de comando.

Esse token é criado nas configurações da conta e pode ser configurado com permissões específicas, determinando exatamente quais ações poderão ser executadas em determinados repositórios ou organizações.

Ao utilizar Git via terminal, em vez de informar a senha da conta, basta utilizar o PAT, tornando o processo de autenticação mais seguro e com maior controle de permissões.

## 🗝️ Chaves SSH

As chaves SSH permitem estabelecer uma conexão segura entre o computador do usuário e o GitHub sem a necessidade de informar usuário e senha a cada acesso.

O processo consiste na criação de um par de chaves: uma pública, adicionada à conta do GitHub, e outra privada, que permanece armazenada no computador do usuário. Essa chave privada pode ser protegida por uma frase secreta (*passphrase*), adicionando uma camada extra de segurança.

Após a configuração, a autenticação ocorre automaticamente ou mediante a inserção da passphrase. Esse método oferece mais praticidade e segurança para operações frequentes com repositórios Git.

Além disso, organizações que utilizam certificados SSH podem permitir o acesso aos seus repositórios sem que seja necessário registrar a chave diretamente na conta do GitHub.

## 🚀 Chaves de Implantação (Deploy Keys)

As chaves de implantação são chaves SSH associadas exclusivamente a um único repositório.

Sua principal finalidade é permitir que servidores, aplicações ou processos automatizados acessem um repositório específico de forma segura, sem utilizar uma conta de usuário.

Por padrão, essas chaves possuem permissão apenas de leitura, permitindo consultar o conteúdo do repositório sem realizar alterações. Caso seja necessário, também podem ser configuradas com permissão de escrita para possibilitar atualizações diretamente no repositório.

---

# 🛡️ Recursos Adicionais de Segurança

Além dos métodos de autenticação, o GitHub oferece mecanismos extras para aumentar a proteção das contas e organizações.

## 📲 Autenticação em Dois Fatores (2FA)

A autenticação em dois fatores adiciona uma segunda etapa ao processo de login.

Além da senha, o usuário deve informar um código temporário gerado por um aplicativo autenticador ou recebido por mensagem de texto.

Mesmo que alguém descubra a senha da conta, não conseguirá acessá-la sem possuir esse segundo fator de autenticação.

Organizações podem exigir que todos os membros utilizem a 2FA, aumentando significativamente a segurança dos repositórios e reduzindo o risco de acessos não autorizados.

## 🏢 SSO com SAML

O SSO (*Single Sign-On*) baseado em SAML permite que os usuários realizem login no GitHub utilizando um provedor de identidade corporativo (IdP), como Microsoft Entra ID, Active Directory ou Okta.

Nesse modelo, o usuário é direcionado ao sistema de autenticação da empresa. Após validar sua identidade, o acesso ao GitHub é concedido automaticamente.

Esse mecanismo centraliza o gerenciamento de usuários, facilita a administração dos acessos e aumenta a segurança em ambientes corporativos.

## 📁 LDAP

O LDAP (*Lightweight Directory Access Protocol*) é um protocolo utilizado para consultar e gerenciar informações armazenadas em serviços de diretório.

No GitHub Enterprise Server, ele possibilita integrar a autenticação dos usuários aos diretórios já existentes na empresa, permitindo administrar permissões e acessos de forma centralizada.

Diversos serviços de diretório são compatíveis com LDAP, incluindo Active Directory, OpenLDAP e Oracle Directory Server Enterprise Edition, tornando o gerenciamento de usuários mais eficiente em organizações de grande porte.

---

# 🔑 Token de Acesso Pessoal (Personal Access Token - PAT)

O Token de Acesso Pessoal (PAT) é um mecanismo de autenticação do GitHub que permite acessar repositórios e executar operações em nome do usuário sem utilizar a senha da conta.

Cada token possui permissões configuráveis, permitindo definir exatamente quais recursos poderão ser acessados. Isso aumenta a segurança, pois o token pode ser limitado apenas às funcionalidades necessárias.

## ✅ Passo 1 – Gerar um Token de Acesso Pessoal

| Etapa | Ação |
| --- | --- |
| 1 | Acesse sua conta no GitHub |
| 2 | Clique na foto do perfil e abra **Settings** |
| 3 | No menu lateral, selecione **Developer settings** |
| 4 | Clique em **Personal access tokens** |
| 5 | Escolha **Generate new token** (ou a opção disponível na versão da interface) |
| 6 | Defina as permissões (escopos) que o token deverá possuir |
| 7 | Clique em **Generate token** |
| 8 | Copie o token gerado e armazene-o em um local seguro, pois ele será exibido apenas uma vez |

> ⚠️ **Importante:** nunca compartilhe seu token nem o publique em repositórios, arquivos ou qualquer outro local público.

---

## ✅ Passo 2 – Clonar um repositório utilizando o token

Após gerar o token, abra o Git Bash (ou outro terminal) e execute o comando abaixo:

```bash
git clone https://SEU_TOKEN_AQUI@github.com/seu-usuario/seu-repositorio.git
```

Substitua:

- **SEU_TOKEN_AQUI** pelo Token de Acesso Pessoal gerado no GitHub.
- **seu-usuario** pelo nome do usuário ou da organização.
- **seu-repositorio** pelo nome do repositório que deseja clonar.

**Exemplo:**

```bash
git clone https://seu-token-aqui@github.com/seu-usuario/meu-projeto.git
```

Após executar o comando, o Git utilizará o token para autenticar o acesso ao repositório e iniciar a clonagem.

---

# 🗝️ Configurando uma Chave SSH

As chaves SSH permitem autenticar o acesso ao GitHub de forma segura, dispensando a necessidade de informar usuário, senha ou token sempre que uma operação é realizada.

Esse método utiliza um par de chaves criptográficas: uma **chave pública**, que é adicionada à sua conta do GitHub, e uma **chave privada**, que permanece armazenada apenas no seu computador.

## 1️⃣ Verificar se já existe uma chave SSH

Antes de criar uma nova chave, verifique se já há alguma configurada no seu computador:

```bash
ls -al ~/.ssh
```

Caso já exista uma chave SSH, você encontrará arquivos com nomes semelhantes a:

- `id_ed25519` e `id_ed25519.pub`
- `id_rsa` e `id_rsa.pub`

Os arquivos sem a extensão `.pub` correspondem à **chave privada**, enquanto os arquivos terminados em `.pub` representam a **chave pública**.

## 2️⃣ Gerar uma nova chave SSH

Se ainda não possuir uma chave ou desejar criar outra, utilize um dos comandos abaixo.

**Método recomendado (Ed25519):**
```bash
ssh-keygen -t ed25519 -C "seu_email@example.com"
```

Caso seu sistema não seja compatível com Ed25519, utilize RSA:
```bash
ssh-keygen -t rsa -b 4096 -C "seu_email@example.com"
```

| Parâmetro | Descrição |
| --- | --- |
| `-t ed25519` / `-t rsa` | Define o algoritmo utilizado para gerar a chave |
| `-b 4096` | Especifica o tamanho da chave RSA (4096 bits) |
| `-C "seu_email@example.com"` | Adiciona um comentário para identificar a chave — utilize o mesmo e-mail cadastrado na sua conta do GitHub |

Durante o processo, pressione **Enter** para aceitar o local padrão onde a chave será salva (`~/.ssh/`) ou informe outro diretório, se preferir.

Em seguida, você poderá definir uma **passphrase** (senha da chave). Embora seja opcional, ela oferece uma camada extra de proteção.

## 3️⃣ Iniciar o agente SSH

O agente SSH é responsável por armazenar temporariamente suas chaves na memória, evitando que seja necessário informar a passphrase sempre que uma autenticação ocorrer.

```bash
eval "$(ssh-agent -s)"
```

## 4️⃣ Adicionar a chave ao agente SSH

Após iniciar o agente, adicione sua chave privada.

**Ed25519:**
```bash
ssh-add ~/.ssh/id_ed25519
```

**RSA:**
```bash
ssh-add ~/.ssh/id_rsa
```

Depois disso, sua chave estará pronta para ser utilizada nas autenticações SSH com o GitHub.

---

# 📲 Configurando a Autenticação em Dois Fatores (2FA)

A autenticação em dois fatores (2FA) adiciona uma camada extra de proteção à sua conta do GitHub. Além da senha, será necessário fornecer um segundo fator de verificação sempre que um login for realizado em um novo dispositivo ou navegador.

Essa medida reduz significativamente o risco de acessos não autorizados, mesmo que sua senha seja comprometida.

## 1️⃣ Acessar as configurações da conta

1. Faça login na sua conta do GitHub.
2. Clique na sua foto de perfil, localizada no canto superior direito da tela.
3. Selecione a opção **Settings**.

## 2️⃣ Abrir as configurações de autenticação

No menu lateral, clique em **Password and authentication**.

Nessa página estão disponíveis as opções relacionadas à segurança da conta, incluindo a autenticação em dois fatores.

## 3️⃣ Ativar a autenticação em dois fatores

Na seção **Two-factor authentication**, clique em **Enable two-factor authentication**.

Em seguida, escolha o método de verificação que deseja utilizar:

| Método | Descrição |
| --- | --- |
| 📱 **Aplicativo autenticador** | Google Authenticator, Microsoft Authenticator, Authy, entre outros — gera códigos temporários para confirmação do login |
| 🔐 **Chave de segurança (Security Key)** | Compatível com dispositivos físicos que utilizam os padrões FIDO2/WebAuthn |
| 💬 **SMS** | Disponível em alguns casos, embora não seja o método mais recomendado por oferecer menor nível de segurança |

Após selecionar o método desejado, siga as instruções apresentadas pelo GitHub. Dependendo da opção escolhida, será necessário escanear um QR Code, cadastrar uma chave de segurança ou confirmar um código enviado.

Ao final da configuração, informe o código de verificação para concluir a ativação da 2FA.

## 4️⃣ Salvar os códigos de recuperação

Depois que a autenticação em dois fatores for ativada, o GitHub fornecerá um conjunto de **códigos de recuperação**.

Esses códigos permitem recuperar o acesso à conta caso você perca o dispositivo utilizado para gerar os códigos de autenticação.

> ⚠️ Armazene-os em um local seguro e de fácil acesso, evitando compartilhá-los com outras pessoas.

## 5️⃣ Finalizar a configuração

Após concluir todas as etapas, a autenticação em dois fatores estará habilitada.

A partir desse momento, sempre que um login for realizado em um novo dispositivo ou navegador, o GitHub solicitará:

1. A senha da conta.
2. O segundo fator de autenticação, gerado pelo método configurado.

Essa camada adicional de segurança ajuda a proteger sua conta contra acessos indevidos e aumenta a confiabilidade do processo de autenticação.

---

<div align="center">
<sub>Repositório de estudos — DIO GitHub Certification</sub>
</div>