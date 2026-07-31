# Atribuição e análise de origem

## Fonte citada pelo usuário

> "Código-fonte: Plataforma de Bot Executivo por Amin Moniry"

Repositório identificado via busca:
[Amin-moniry-pr7/n8n_ExecutiveBot_Platform](https://github.com/Amin-moniry-pr7/n8n_ExecutiveBot_Platform)
(branch padrão `master`).

## Revisão de segurança (2026-07-30)

Antes de reaproveitar qualquer conteúdo, os três arquivos de texto/config do
repositório foram inspecionados via GitHub API/raw (sem clonar nem executar
nada localmente — mesmo cuidado adotado no projeto irmão
`Integracao_Whatsapp`, onde uma fonte citada como inspiração continha
malware ofuscado):

- `README.md` — texto descritivo, sem scripts embutidos suspeitos.
- `Ai-prompt.txt` — prompts de sistema em texto puro, sem código.
- `n8n_amin.json` (export do workflow n8n original, 19 nós) — único nó
  `Code` do arquivo contém apenas um placeholder padrão do n8n:
  ```python
  for item in _input.all():
    item.json.myNewField = 1
  return _input.all()
  ```
  Nenhum `eval`, `atob`/decodificação base64, `require` dinâmico,
  `child_process`, nem chamada de rede a domínio desconhecido foi
  encontrado. **Nenhum indício de código malicioso nesta fonte.**

## O que foi reaproveitado vs. construído do zero

| Item | Original (Amin) | Este projeto |
|---|---|---|
| Modelo de IA | Gemini 2.0 Flash + Qwen 3:4B via Ollama | Gemini (Google) — Ollama citado como alternativa on-premise na documentação |
| Roteamento | 2 agentes especializados (E-mail / Sheets+Drive) via If/Merge | 3 agentes especializados (E-mail / Workspace / Geral) + branch de execução de código, roteados por um nó Code classificador + Switch |
| Memória | Postgres (1 memória por agente) | Postgres (1 memória por agente, chave de sessão = chat ID do Telegram) |
| Execução de código | Nó Code com placeholder não funcional | Nó Code em Python com exemplo funcional de sandbox (avaliação de expressões simples) + aviso de segurança na documentação |
| Idioma | Inglês/Persa | Português (pt-BR), com estrutura pronta para internacionalização |
| Infra | Docker + WSL2 + ngrok (manual) | `docker-compose.yml` próprio (n8n + Postgres) + ngrok documentado |

O JSON do workflow (`workflows/agente_telegram.json`), o `docker-compose.yml`,
o README comercial e a documentação técnica foram **escritos do zero**
especificamente para este projeto — nenhum código foi copiado e colado do
repositório original. Apenas o conceito arquitetural (bot Telegram + agentes
de IA especializados + Google Workspace + memória persistente) foi usado como
inspiração, conforme descrição fornecida pelo usuário.

## Licença da fonte original

O repositório original está sob licença MIT (`LICENSE`, 1068 bytes) — uso
como inspiração/referência de arquitetura é compatível com os termos dessa
licença.
