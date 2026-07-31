# Documentação Técnica — Agente Unificado do Telegram

## 1. Visão geral da arquitetura

```
Telegram (usuário)
   │  mensagem de texto
   ▼
Telegram Trigger (webhook)
   ▼
Classificar Intenção (Code, JS)  ── detecta categoria por palavras-chave
   ▼
Rotear por Categoria (Switch, 4 saídas)
   ├─ email      → Agente de E-mail        (Gemini + Postgres + Gmail Tools)
   ├─ workspace  → Agente Google Workspace (Gemini + Postgres + Sheets/Drive Tools)
   ├─ codigo     → Executor de Código      (Code, Python/Pyodide)
   └─ geral      → Agente Geral             (Gemini + Postgres, sem tools)
   ▼
Unir Respostas (Merge)
   ▼
Formatar Resposta (Set)
   ▼
Telegram (Saída) — responde no mesmo chat
```

Infraestrutura: **Docker Compose** sobe três serviços — `n8n`, `postgres`
(memória persistente dos agentes) e `ngrok` (túnel HTTPS público para o
webhook do Telegram alcançar o n8n rodando localmente).

## 2. Pré-requisitos

- Docker e Docker Compose instalados.
- Conta no Telegram + bot criado via [@BotFather](https://t.me/BotFather)
  (comando `/newbot`) — anote o token.
- Projeto no Google Cloud Console com OAuth2 configurado para **Gmail**,
  **Google Sheets** e **Google Drive** (escopos de leitura/escrita conforme
  necessário) — necessário para as credenciais OAuth2 do n8n.
- Chave de API do **Google Gemini** (Google AI Studio).
- Conta no [ngrok](https://ngrok.com) com authtoken (plano gratuito atende).

## 3. Subindo o ambiente

```bash
cp .env.example .env
# edite o .env: POSTGRES_PASSWORD, N8N_ENCRYPTION_KEY, NGROK_AUTHTOKEN
docker compose up -d
```

- n8n fica disponível em `http://localhost:5678`.
- O painel do ngrok (para pegar a URL pública HTTPS) fica em
  `http://localhost:4040`.

## 4. Importando o workflow

1. Acesse o n8n em `http://localhost:5678` e crie o usuário admin (primeiro
   acesso).
2. Vá em **Workflows > Import from File** e selecione
   `workflows/agente_telegram.json`.
3. Configure as credenciais (seção 5) nos nós que exigem credencial —
   eles vêm com IDs de placeholder (`TELEGRAM_CREDENTIAL_ID`,
   `GMAIL_CREDENTIAL_ID`, `GEMINI_CREDENTIAL_ID`, `GOOGLE_SHEETS_CREDENTIAL_ID`,
   `GOOGLE_DRIVE_CREDENTIAL_ID`, `POSTGRES_CREDENTIAL_ID`) que precisam ser
   substituídos pelas credenciais reais criadas no seu n8n.
4. No nó **Telegram (Entrada)**, ative o workflow para que o n8n registre o
   webhook automaticamente junto à API do Telegram.
5. No painel do ngrok (`http://localhost:4040`), copie a URL pública HTTPS e
   confirme que ela corresponde ao `WEBHOOK_URL` usado pelo n8n (ajuste o
   `.env` e reinicie o container `n8n` se necessário).

## 5. Configuração de credenciais no n8n

| Credencial | Tipo no n8n | Onde obter |
|---|---|---|
| Telegram Bot | `Telegram API` | Token do @BotFather |
| Gmail | `Gmail OAuth2 API` | Google Cloud Console (OAuth2 Client) |
| Google Sheets | `Google Sheets OAuth2 API` | Google Cloud Console (OAuth2 Client) |
| Google Drive | `Google Drive OAuth2 API` | Google Cloud Console (OAuth2 Client) |
| Google Gemini | `Google Gemini(PaLM) Api` | Google AI Studio |
| Postgres | `Postgres` | host `postgres`, porta `5432`, banco/usuário/senha do `.env` |

## 6. Referência de nós

| Nó | Tipo | Função |
|---|---|---|
| Telegram (Entrada) | `telegramTrigger` | Recebe mensagens do bot via webhook |
| Classificar Intenção | `code` (JS) | Detecta categoria por regex de palavras-chave e extrai `chatId`/`nome`/`texto` |
| Rotear por Categoria | `switch` | Roteia para 1 de 4 branches conforme `categoria` |
| Gmail - Enviar / Buscar (Tool) | `gmailTool` | Ferramentas do agente de e-mail (`$fromAI` para parâmetros dinâmicos) |
| Google Sheets / Drive (Tool) | `googleSheetsTool` / `googleDriveTool` | Ferramentas do agente de workspace |
| Gemini (E-mail / Workspace / Geral) | `lmChatGoogleGemini` | Modelo de linguagem de cada agente (`gemini-2.0-flash`) |
| Memória Postgres (E-mail / Workspace / Geral) | `memoryPostgresChat` | Histórico de conversa por sessão (`categoria-chatId`) |
| Agente de E-mail / Google Workspace / Geral | `agent` (LangChain) | Agentes de IA especializados |
| Executor de Código (Python) | `code` (Python) | Avalia expressões numéricas simples em sandbox Pyodide |
| Unir Respostas | `merge` | Converge as 4 branches em um único fluxo |
| Formatar Resposta | `set` | Extrai `chat_id` e `texto_resposta` da saída do agente/execução |
| Telegram (Saída) | `telegram` | Envia a resposta final ao mesmo chat |

## 7. Roteiro de teste manual

1. Envie `"oi, tudo bem?"` → deve cair no **Agente Geral**.
2. Envie `"me manda o último e-mail da caixa de entrada"` → **Agente de
   E-mail** (usa `Gmail - Buscar`).
3. Envie `"mostra a planilha de tarefas"` → **Agente Google Workspace**
   (usa `Google Sheets`).
4. Envie `"calcula (15 * 3) + 7"` → **Executor de Código**, resposta `52`.
5. Reenvie qualquer mensagem no mesmo chat e confirme que o agente lembra
   do contexto anterior (memória Postgres por `chatId` + categoria).

## 8. Limitações conhecidas e avisos de segurança

- **Execução de código:** o nó `Executor de Código (Python)` roda em
  sandbox Pyodide do próprio n8n (sem acesso a filesystem/rede do host),
  mas ainda assim **restrinja o uso a chat_ids autorizados** em produção —
  adicione um nó `If` antes do Switch comparando
  `$json.message.chat.id` contra uma lista de IDs permitidos.
- **Classificação por palavras-chave:** o roteamento em
  `Classificar Intenção` é propositalmente simples (regex) para manter o
  exemplo didático. Para produção, considere substituir por um nó de IA
  classificador dedicado.
- **Sem validação end-to-end:** este workflow foi validado
  estruturalmente (JSON válido + todas as conexões apontam para nós
  existentes). Não há testes automatizados com credenciais reais do
  Google/Telegram/Postgres neste repositório — configure suas próprias
  credenciais antes de usar em produção.
- **Modelo de IA alternativo:** para rodar 100% localmente sem custo de
  API, é possível trocar os nós `lmChatGoogleGemini` por
  `lmChatOllama` (ex.: modelo `qwen2.5:4b`), apontando para um container
  Ollama na mesma rede Docker — não incluído neste `docker-compose.yml`
  para manter o setup mínimo, mas é uma evolução natural do projeto.

## 9. Origem e créditos

Ver [`reference/SOURCE.md`](../reference/SOURCE.md) para a atribuição
completa à fonte de inspiração (Amin Moniry — `n8n_ExecutiveBot_Platform`)
e a análise de segurança feita antes de reaproveitar qualquer conceito.
