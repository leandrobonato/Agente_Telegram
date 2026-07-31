# 🤖 Agente Unificado do Telegram

Transforma o Telegram numa central de comando pessoal: um único chat para
enviar e consultar e-mails, ler planilhas e navegar no Google Drive, fazer
cálculos rápidos e conversar com um agente de IA que lembra do contexto —
sem alternar entre apps nem decorar senhas de cada serviço.

> Projeto de portfólio construído com **n8n**, inspirado no conceito do
> template público
> [`n8n_ExecutiveBot_Platform`](https://github.com/Amin-moniry-pr7/n8n_ExecutiveBot_Platform)
> de [Amin Moniry](https://github.com/Amin-moniry-pr7), redesenhado do zero em
> português com roteamento por múltiplos agentes especializados e infra
> própria via Docker Compose.

---

## 💡 O problema que resolve

Gerenciar e-mail, planilhas, arquivos e tarefas de IA em vários aplicativos
diferentes obriga a alternar constantemente de contexto e lembrar várias
senhas. Este assistente resolve isso concentrando tudo num único ponto de
entrada que a maioria das pessoas já usa o dia inteiro — o Telegram — e
delega cada pedido ao agente de IA certo por trás dos panos.

## ⚙️ Como funciona

```
Usuário envia mensagem no Telegram
        │  webhook
        ▼
Classifica a intenção (e-mail / planilha-drive / código / geral)
        ▼
Roteia para o agente especializado
        ├─ Agente de E-mail        → Gmail (ler / enviar)
        ├─ Agente Google Workspace → Google Sheets / Google Drive
        ├─ Executor de Código      → cálculos em Python (sandbox)
        └─ Agente Geral            → conversa livre
        ▼
Cada agente usa Gemini + memória persistente em PostgreSQL
        ▼
Resposta unificada e enviada de volta ao mesmo chat
```

Fluxo completo em
[`workflows/agente_telegram.json`](workflows/agente_telegram.json) — pronto
para importar em qualquer instância n8n.

## ✨ Principais recursos

- **Um único ponto de entrada**: todo o assistente é operado por mensagens
  de texto comuns no Telegram, sem app adicional.
- **Múltiplos agentes especializados**: em vez de um agente genérico com
  todas as ferramentas, o pedido é roteado para o especialista certo
  (e-mail, Google Workspace, código ou conversa geral) — respostas mais
  precisas e prompts mais enxutos por agente.
- **Memória de conversa persistente**: cada agente guarda o histórico da
  conversa em PostgreSQL, por chat e por categoria, então o contexto não se
  perde entre mensagens.
- **Execução de código sob demanda**: cálculos e pequenas expressões são
  resolvidos por um nó de código Python rodando em sandbox, sem sair do
  chat.
- **Infra própria via Docker Compose**: n8n + PostgreSQL + ngrok sobem com
  um único comando, prontos para expor o webhook do Telegram publicamente.

## 🧱 Stack técnica

| Camada | Tecnologia |
|---|---|
| Orquestração | [n8n](https://n8n.io) (self-hosted, via Docker) |
| Mensageria | Telegram Bot API (webhook) |
| IA / geração de texto | Google Gemini (`gemini-2.0-flash`, configurável) |
| Memória de conversa | PostgreSQL |
| Integrações | Gmail, Google Sheets, Google Drive (OAuth2) |
| Execução de código | n8n Code node (Python / sandbox Pyodide) |
| Infraestrutura | Docker Compose + ngrok (túnel HTTPS) |

## 📁 Estrutura do projeto

```
Agente_Telegram/
├── README.md                          # este arquivo
├── docker-compose.yml                 # n8n + postgres + ngrok
├── .env.example                       # variáveis de ambiente (copiar para .env)
├── docs/
│   └── DOCUMENTACAO.md                # documentação técnica (nós, setup, testes)
├── workflows/
│   └── agente_telegram.json           # workflow n8n pronto para importar
├── dados/
│   └── exemplo_planilha_tarefas.csv   # dado de exemplo p/ a ferramenta Google Sheets
└── reference/
    ├── SOURCE.md                      # atribuição, análise de segurança e comparativo
    ├── amin_readme_summary.md         # resumo do README original (dado baixado)
    └── amin_ai_prompt_original.txt    # prompts originais de referência (dado baixado)
```

## 🚀 Como usar

1. `cp .env.example .env` e preencha as variáveis (senha do Postgres, chave
   de criptografia do n8n, authtoken do ngrok).
2. `docker compose up -d` — sobe n8n, PostgreSQL e ngrok.
3. Importe [`workflows/agente_telegram.json`](workflows/agente_telegram.json)
   no n8n e configure as credenciais (Telegram, Gmail, Google Sheets, Google
   Drive, Gemini, Postgres).
4. Ative o workflow e confirme o webhook público pela URL exibida pelo ngrok.

Passo a passo detalhado, contrato de cada nó e roteiro de teste em
[`docs/DOCUMENTACAO.md`](docs/DOCUMENTACAO.md).

## 🎯 Casos de uso

- Assistente pessoal de produtividade para quem já vive no Telegram
- Central de comando para pequenas equipes que usam Google Workspace
- Triagem rápida de e-mails e consultas a planilhas sem abrir o navegador
- Base para um agente executivo mais completo (agenda, CRM, notificações)

## 🙌 Créditos

Conceito de referência inspirado no template
[Amin-moniry-pr7/n8n_ExecutiveBot_Platform](https://github.com/Amin-moniry-pr7/n8n_ExecutiveBot_Platform).
Análise de segurança da fonte e detalhamento do que foi reaproveitado vs.
construído do zero em [`reference/SOURCE.md`](reference/SOURCE.md).

---

## 👤 Autor

**Leandro Miozzo Bonato**
Desenvolvedor sênior — bancos de dados, automações e IA aplicada.

- GitHub: [github.com/leandrobonato](https://github.com/leandrobonato)
- LinkedIn: [linkedin.com/in/leandro-miozzo-bonato](https://linkedin.com/in/leandro-miozzo-bonato)

> Projeto de portfólio — disponível para adaptação sob demanda (outro
> modelo de IA, outra infraestrutura de memória, novas integrações). Entre
> em contato pelos canais acima.
