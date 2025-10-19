# 🧩 Agente Pessoal — Configuração Completa (n8n + OpenAI + Google + Telegram)

## 1️⃣ Pré-requisitos

* Conta no **n8n** (Cloud ou Self-hosted)
* Conta **OpenAI** (para chave de API)
* Projeto no **Google Cloud** (para OAuth2 + APIs Calendar e Sheets)
* Um bot no **Telegram** (token do BotFather)

---

## 2️⃣ OpenAI — Gerar sua API Key

1. Acesse: [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Clique em **Create new secret key**
3. Copie e salve o valor gerado (exemplo: `sk-abc123...`)

> ⚠️ Guarde essa chave com segurança — ela dá acesso direto à sua conta OpenAI.

---

## 3️⃣ Google — APIs e Credenciais OAuth2

### 3.1 Habilitar as APIs

1. Vá em [Google Cloud Console – APIs & Services](https://console.cloud.google.com/apis/dashboard)
2. Clique em **Enable APIs and Services**
3. Busque e ative:

   * ✅ Google Calendar API
   * ✅ Google Sheets API

---

### 3.2 Criar as Credenciais OAuth2

1. Acesse **APIs & Services → Credentials**
2. Clique em **Create Credentials → OAuth Client ID**
3. Tipo de app:

   * *Web Application* → se usar domínio público (ex: n8n Cloud ou HTTPS)
   * *Desktop App* → se usar localmente (`localhost:5678`)
4. Copie o **Client ID** e o **Client Secret** (use no n8n depois)

---

### 3.3 Redirect URI do n8n

| Ambiente        | Redirect URI a registrar no Google Cloud                |
| --------------- | ------------------------------------------------------- |
| Local (dev)     | `http://localhost:5678/rest/oauth2-credential/callback` |
| n8n Cloud       | `https://oauth.n8n.cloud/oauth2/callback`               |
| Domínio próprio | `https://seu-dominio/rest/oauth2-credential/callback`   |

> Se aparecer `redirect_uri_mismatch`, significa que o endereço cadastrado no Google **não é idêntico** ao que o n8n está usando. Corrija e tente novamente.

---

### ⚠️ 3.4 Sobre o “Token Auth” e o modo *teste* do Google OAuth

Quando você cria suas credenciais OAuth2, o app começa em **modo de teste**.
Nesse modo, **apenas os e-mails cadastrados como testadores** podem autenticar e gerar tokens válidos.

Se você **não publicar o app**, é obrigatório adicionar manualmente quem vai testar, senão o Google mostrará:

> **Error 403: access_denied — This app is not verified.**

#### 🧩 O que isso significa

* O **modo de teste** é suficiente para uso pessoal e em turmas pequenas.
* O **modo publicado** exige verificação, domínio e política de privacidade (para apps públicos).

#### 🧑‍💻 Como adicionar testadores

1. No [Google Cloud Console](https://console.cloud.google.com/apis/credentials), abra seu projeto.
2. Vá em **OAuth consent screen**.
3. Role até **Test users** e clique em **+ Add users**.
4. Adicione os e-mails (ex: os dos alunos).
5. Salve.

Agora cada testador poderá conectar sua conta Google no n8n e gerar o próprio **token OAuth2**.
Nenhum dado é compartilhado — cada conta gera seu token individual.

---

### 3.5 Escopos sugeridos

* Calendar → `https://www.googleapis.com/auth/calendar.events`
* Sheets → `https://www.googleapis.com/auth/spreadsheets`

---

## 4️⃣ Telegram — Criar Bot e Obter o Token

1. Abra o Telegram e converse com **@BotFather**
2. Envie `/newbot` e siga as instruções
3. Copie o token gerado (`123456789:ABC-xyz...`)
4. Use esse token ao criar a credencial no n8n

📘 Documentação: [https://core.telegram.org/bots#botfather](https://core.telegram.org/bots#botfather)

---

## 5️⃣ n8n Cloud

Se preferir usar o ambiente pronto e hospedado:
👉 [https://www.n8n.io/cloud](https://www.n8n.io/cloud)

Lá você já tem HTTPS, domínios verificados e backups automáticos.

---

## 6️⃣ Subindo o n8n Local com Docker

### 🧱 docker-compose.yml

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    ports:
      - "5678:5678"
    environment:
      - TZ=America/Sao_Paulo
      - GENERIC_TIMEZONE=America/Sao_Paulo
      - WEBHOOK_URL=http://localhost:5678/
      - N8N_EDITOR_BASE_URL=http://localhost:5678/
      - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
      - N8N_USER_FOLDER=/home/node/.n8n
    volumes:
      - ./n8n-data:/home/node/.n8n
    restart: unless-stopped
```

### ▶️ Rodando localmente

```bash
# Gere um segredo de criptografia para as credenciais
export N8N_ENCRYPTION_KEY="$(openssl rand -base64 32)"

# Suba o container
docker compose up -d

# Acesse o editor
http://localhost:5678
```

---

## 7️⃣ Conectando as Credenciais no n8n

1. **OpenAI**

   * `Credentials → New → OpenAI`
   * Cole sua `API Key`

2. **Google Sheets / Calendar**

   * `Credentials → New → Google Sheets OAuth2`
   * Adicione seu `Client ID`, `Client Secret`
   * Verifique o *Redirect URI* mostrado e autorize no Google Cloud
   * Clique em **Connect**

3. **Telegram**

   * `Credentials → New → Telegram`
   * Cole o token do seu bot (`@BotFather`)

---

## 8️⃣ .env.example

```env
# Timezone
TZ=America/Sao_Paulo
GENERIC_TIMEZONE=America/Sao_Paulo

# URL base
WEBHOOK_URL=http://localhost:5678/
N8N_EDITOR_BASE_URL=http://localhost:5678/

# Chave de criptografia (obrigatória)
N8N_ENCRYPTION_KEY=gerar_com_openssl

# Caminho da pasta de dados
N8N_USER_FOLDER=/home/node/.n8n
```

---

## 9️⃣ Dicas e Segurança

* 🚫 Nunca exponha suas chaves (`OpenAI`, `Telegram`, `Google`) publicamente.
* 🔐 Sempre use `N8N_ENCRYPTION_KEY` para proteger credenciais.
* 🌐 Em produção, use `https://` no `WEBHOOK_URL` e redirecione corretamente as callbacks OAuth.
* 💾 Faça backup da pasta `n8n-data` regularmente.

---

## 🔍 Troubleshooting

* **Erro 403 (access_denied)** → adicione o e-mail como testador no Google.
* **redirect_uri_mismatch** → o Redirect URI no Google não é idêntico ao mostrado no n8n.
* **Erro de token inválido (Google)** → reconecte as credenciais no painel `Credentials`.

---

Ficou com dúvidas? Da um oi no linkedin -> https://www.linkedin.com/in/samuel-rdg/
