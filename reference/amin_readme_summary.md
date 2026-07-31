# Referência — n8n_ExecutiveBot_Platform (Amin Moniry)

> Conteúdo baixado do repositório de origem em 2026-07-30 e salvo aqui como
> dado de referência, conforme pedido do usuário ("salve os dados baixados
> na pasta do projeto"). Ver `SOURCE.md` para a análise de segurança e a
> tabela comparativa do que foi adaptado.

**Repositório:** https://github.com/Amin-moniry-pr7/n8n_ExecutiveBot_Platform
**Branch padrão:** `master`

## Resumo do README original

This is an intelligent Telegram bot that integrates Gmail, Google Drive,
Google Sheets, and AI models into a unified interface. Built on n8n
automation with Docker on WSL2, it uses dual specialized AI agents to route
messages and provide productivity features.

### Tecnologias

- **Automação:** n8n workflow orchestration
- **Modelos de IA:** Gemini 2.0 Flash e Qwen 3:4B (via Ollama)
- **Infraestrutura:** Docker, WSL2, ngrok tunneling
- **Banco de dados:** PostgreSQL para memória persistente
- **Mensageria:** Telegram Bot API via webhooks
- **Linguagem:** Python 3

### Funcionalidades citadas

Composição de e-mails em linguagem natural, análise de planilhas, navegação
em arquivos do Drive, execução de código Python, suporte multilíngue
(inglês e persa) e memória de conversa persistente entre sessões.

### Fluxo de arquitetura

Mensagens entram pelo Telegram, são classificadas por tipo (e-mail, dados ou
código), roteadas para agentes especializados equipados com as ferramentas
do Google Workspace relevantes, e retornam respostas processadas com
execução de código opcional e atualização de memória.
