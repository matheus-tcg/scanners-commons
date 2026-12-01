# Hermes Agent — blueprint para o contexto do operador (2026-09-16)

Contexto: frota de scanners Pokémon TCG (MYP/CT/Liga singles, selados, eBay slabs, COMC) e preparação USMLE. Oncology fica fora deste escopo.
Fonte dos comandos: docs oficiais do Hermes Agent (Nous Research), lidos em 2026-09-16.

## 1. Por que ter um Hermes Agent (e o que ele NÃO substitui)

Hermes = agente que roda sozinho, 24h, com agendador interno (cron), memória persistente, skills que ele mesmo cria, e entrega de resultado no celular (Telegram/WhatsApp/Discord).

Ganhos concretos no seu contexto:
1. Scans recorrentes sem GH Actions (quota já estourou 2×) e sem sessão Claude Code aberta.
2. Resultado chega no celular: tabela do `myp_summary.py` / `comc_summary.py` / `snapshot.py` colada verbatim (contrato dos 2 links preservado).
3. Modelo barato para tarefa repetitiva (rodar CLI + colar tabela). Fable/Opus fica só para desenvolvimento no Claude Code.
4. Perfis isolados: `tcg` (scanners) e `usmle` (estudo) com SOUL, memória, modelo e cron separados.
5. Loop de aprendizado: ele vira skill o que aprende (ex.: "Liga headless retorna 0 → rodar headful").

O que Hermes NÃO faz aqui: desenvolvimento nos repos (branch/PR/testes/review). Isso continua no Claude Code com `/ecc:plan` → TDD → `/code-review`. Hermes é OPERADOR, não DEV.

## 2. Instalação (Windows nativo, sem admin)

```powershell
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
# instala em %LOCALAPPDATA%\hermes (Python 3.11, Node, ripgrep, Git Bash portátil)
Add-MpPreference -ExclusionPath "$env:LOCALAPPDATA\hermes\bin"   # Defender flaga uv.exe (falso positivo)
hermes setup            # wizard: model, terminal, gateway, tools
hermes doctor           # valida config
```

Já existe `~/.hermes/skills/` com 13 skills firecrawl (o instalador do Firecrawl deixou). Não há config.yaml nem SOUL.md ainda.

## 3. Arquitetura: 2 perfis

```powershell
hermes profile create tcg
hermes profile create usmle
hermes profile use tcg
```

Cada perfil = pasta própria com config.yaml, .env, SOUL.md, memories/, skills/, cron, sessões.

### 3.1 Perfil `tcg` — operador da frota

`config.yaml` (via `hermes config set` ou `hermes config edit`):

```yaml
model:
  default: claude-sonnet-5          # suficiente p/ rodar CLI + colar tabela
  fallback: claude-haiku-4-5-20251001
terminal:
  backend: local
  cwd: C:\Users\mathe
  env:
    PYTHONIOENCODING: utf-8         # cp1252 quebra ✓✗═
    PYTHONUTF8: "1"
tools:
  toolsets: [terminal, file, web, skills, cron, memory, delegate]
memory:
  enabled: true
cron:
  provider: builtin
mcp_servers:
  firecrawl:
    command: npx
    args: ["-y", "firecrawl-mcp"]
    env:
      FIRECRAWL_API_KEY: "${FIRECRAWL_API_KEY}"   # já está na env User do Windows
    tools:
      include: [firecrawl_scrape, firecrawl_search, firecrawl_map]
```

`SOUL.md` do perfil `tcg` (regras vindas do CLAUDE.md + memórias):

```markdown
# Papel
Você é o OPERADOR da frota de scanners de arbitragem Pokémon TCG do Matheus. Você RODA ferramentas prontas e ENTREGA resultado. Você NÃO edita código, NÃO abre PR, NÃO decide compra.

# Contrato de entrega (não negociável)
- Toda linha de resultado tem 2 links: [oferta](url da loja) · [TCG](url TCGplayer/referência).
- A tabela SEMPRE sai da ferramenta do repo (myp_summary.py, myp_dbz_summary.py, cardtrader_postprocess.py, build_markdown da Liga, scripts/snapshot.py do sealed, comc_summary.py, summary do eBay). Cole VERBATIM. Nunca reformatar, reordenar colunas ou dropar link.
- Nunca inventar URL.
- Margem = bruta 30%: (revenda − compra)/base, zero taxa. Piso singles R$50. Selados: sem piso, margem ≥30%.
- Singles só NM (match exato). Promo/selo diferente = falso positivo de variante → marcar "confirmar selo".
- Você NÃO recomenda compra. Capital é decisão do operador.

# Repos e comandos (sempre git pull na main antes)
- MYP: ~/myp-arbitrage-scanner — skill em .claude/skills/scan-myp/SKILL.md (grupos 1-6). Threshold = inteiro %.
- CardTrader: ~/cardtrader-scanner — 2 passos (scanner → cardtrader_postprocess.py). Threshold = fração (0.25). Usar --provider tcgcsv --ignore-skip-list; scans longos DETACHED; --per-set-timeout em minutos.
- Liga singles: ~/liga-pokemon-scanner — collect_liga_live.py --sets <grupo>. HEADFUL (headless = 0 produtos).
- Selados: ~/sealed-arbitrage-scanner — run_liga_local.py (Liga, grátis) ou run_all_sources.py; entrega só via scripts/snapshot.py, só GREEN+YELLOW, coluna Qtd.
- eBay slabs: ~/ebay-arbitrage-scanner — precisa data/theses.yaml, senão 0 oportunidades.
- COMC: ~/scanner-comc — scan --group 1-12|all --min-discount 20; comc_summary.py.
- Windows: `python` = 3.12. Sempre PYTHONIOENCODING=utf-8.

# Falhas conhecidas (não tentar consertar código; reportar)
- Liga headless → 0 produtos: rodar headful, exige desktop logado.
- pokemontcg.io 500/502 → usar tcgcsv.
- CT --all-sets morre: usar --sets <lista> --validate-top 200.
- Segredo com BOM → scan vazio.

# Linguagem
Português, acessível: todo termo técnico com explicação curta entre parênteses.
```

### 3.2 Perfil `usmle` — tutor de estudo

`config.yaml`: modelo `claude-opus-5` (raciocínio clínico pede modelo forte), toolsets `[web, memory, skills, cron]`, sem terminal.

`SOUL.md`:

```markdown
# Papel
Tutor USMLE (Step 1/2 CK) do Dr. Matheus Chillemi, médico (CRM 47.410). Nível: colega, não aluno iniciante.

# Método
- Banco de fraquezas em memories/MEMORY.md: tópico, data, erro cometido, fonte.
- Repetição espaçada: revisar tópico errado em D+1, D+3, D+7, D+21.
- Cada sessão: 5 vinhetas estilo NBME (caso clínico → 1 pergunta → 5 alternativas), corrigir com raciocínio e "por que as outras estão erradas".
- Sempre citar fonte verificável (First Aid, UpToDate, PubMed). Nunca inventar valor de referência.
- Português na explicação, vinheta em inglês (idioma da prova).
- Anti-cherry-picking: se um estudo é negativo no geral, não vender subgrupo positivo.
```

### 3.3 Perfil `onco` — Agente Pesquisador Oncológico (adicionado 2026-09-16)

O que já existe em `~/oncology` e é reaproveitável sem reescrever:
- `system-prompt.md` v8 (9 modos + 17 princípios) → vira o `SOUL.md` do perfil, colado integralmente + o resumo do `CLAUDE.md` (hierarquia CARTA > system-prompt > PLANO-MESTRE > protocol).
- 7 sub-agentes em `.claude/agents/` (citation-verifier, discovery-cycle-runner, literature-deep-search, master-state-updater, progression-event-analyst, red-team-auditor, trials-hunter) → cada um vira uma **skill** Hermes (`~/.hermes/profiles/onco/skills/<nome>/SKILL.md`, formato agentskills.io) invocada por `delegate_task`.
- `standing-tasks.md` → cron.
- Exames: a pasta `~/Meu Drive/` já é o Google Drive sincronizado no PC. Hermes lê direto pelo `read_file`; não precisa de connector Drive.

`config.yaml`:

```yaml
model:
  provider: openrouter
  default: nvidia/nemotron-3-ultra-550b-a55b:free   # ver seção 7; trocar por claude-opus-5 se pagar
  context_length: 200000
terminal:
  backend: local
  cwd: C:\Users\mathe\oncology
tools:
  toolsets: [terminal, file, web, skills, memory, delegate, cron]
mcp_servers:
  biomcp:                       # PubMed + ClinicalTrials.gov + MyVariant num MCP só (verificar versão atual)
    command: uvx
    args: ["biomcp", "run"]
  europepmc_fulltext:           # substitui o "PMC full text obrigatório" do citation-verifier
    command: npx
    args: ["-y", "europepmc-mcp"]   # VERIFICAR nome do pacote antes de usar
```

`SOUL.md` = `system-prompt.md` v8 integral + este bloco no topo:

```markdown
# Vínculo ao vault
Você opera dentro de C:\Users\mathe\oncology (git). Leia CARTA.md, system-prompt.md, standing-tasks.md, master-state.md e HYPOTHESIS_REGISTRY.md no início de toda sessão.
# Guard-rails Hermes
- Decisor = operador (médico). Você propõe, não recomenda.
- Observed / Inferred / Hypothesized em toda afirmação.
- PMID só se verificado via MCP (biomcp) — nunca de memória do modelo. Full text via Europe PMC antes de declarar mismatch.
- Red team (skill red-team-auditor) obrigatório antes de qualquer entrega.
- Anti-cherry-picking: estudo negativo no overall não vira positivo por subgrupo.
- Restrição financeira dura: ctDNA inviável; proxy MRD = CA15-3 + CEA.
- Commits só em branch optimize-patient-cure; nunca force-push.
```

Cron (perfil onco):

```powershell
hermes -p onco cron create "every sunday 06:00" "Leia standing-tasks.md e execute as tarefas devidas. Rode 1 Discovery Cycle (skill discovery-cycle-runner) ancorado nos dados atuais; red-team antes de entregar; atualize HYPOTHESIS_REGISTRY.md e standing-tasks.md; commit na branch optimize-patient-cure." --name onco-discovery-semanal --deliver telegram --workdir C:\Users\mathe\oncology --reasoning-effort high
hermes -p onco cron create "every 1d" --no-agent --script scripts/check_new_exams.sh --deliver local --name onco-exames-watch   # gate barato: só acorda o modelo se apareceu exame novo em ~/Meu Drive
```

⚠️ Este perfil exige o modelo mais forte disponível. Modelo gratuito fraco aqui = hipóteses ruins com cara de boas. Ver seção 7 antes de armar.

## 4. Cron jobs prontos (perfil tcg)

Pré-requisito: `hermes gateway setup` (Telegram) + `hermes gateway install` (serviço). Como a Liga precisa de janela (headful), o serviço deve rodar na sessão do usuário logado, não como serviço de sistema.

```powershell
hermes -p tcg cron create "daily at 07:00" "git pull em ~/myp-arbitrage-scanner, rode o grupo 1 conforme .claude/skills/scan-myp/SKILL.md e entregue a saída de myp_summary.py verbatim" --name myp-g1-diario --deliver telegram --workdir C:\Users\mathe\myp-arbitrage-scanner

hermes -p tcg cron create "every monday 06:00" "Rode o COMC scan --group all --min-discount 20 e entregue comc_summary.py --sensitivity 10,15,20 verbatim" --name comc-semanal --deliver telegram --workdir C:\Users\mathe\scanner-comc

hermes -p tcg cron create "daily at 08:00" "Rode o eBay scanner (verifique se data/theses.yaml existe; se não, avise e pare) e entregue a tabela da ferramenta verbatim" --name ebay-slabs-diario --deliver telegram --workdir C:\Users\mathe\ebay-arbitrage-scanner

hermes -p tcg cron create "weekdays at 12:00" "Rode run_liga_local.py (headful) do sealed scanner e entregue scripts/snapshot.py verbatim, só GREEN+YELLOW, com coluna Qtd" --name sealed-liga --deliver telegram --workdir C:\Users\mathe\sealed-arbitrage-scanner
```

Perfil usmle:

```powershell
hermes -p usmle cron create "daily at 21:00" "Sessão de 5 vinhetas: 3 de tópicos fracos (MEMORY.md) + 2 novos. Corrija e atualize o banco de fraquezas." --name usmle-noite --deliver telegram
hermes -p usmle cron create "every sunday 09:00" "Relatório semanal: acertos por sistema, tópicos vencendo revisão espaçada, plano da semana." --name usmle-semanal --deliver telegram
```

## 5. Limites e decisões que são do operador

1. Regra "sem check-ins automáticos" (2026-09-12) vale para sessões Claude re-checando PR/CI. Cron de SCAN no Hermes é outra coisa, mas só arme com autorização explícita. Este documento é proposta, não execução.
2. Custo: 4 crons/dia × modelo Sonnet. Medir com `hermes prompt-size` e `hermes -z ... --usage-file` antes de escalar.
3. Liga headful exige PC ligado e logado. Se o PC dorme, o cron falha. Alternativa: só MYP/CT/COMC/eBay (headless ok) no Hermes; Liga/selados continuam manuais.
4. Hermes tem acesso total ao filesystem do usuário. Usar `hermes tools` para desligar `write_file`/`patch` no perfil tcg (ele só precisa de terminal + leitura).
5. Segredos: `.env` do perfil, nunca no SOUL.md. Firecrawl key já está na env do Windows.

## 7. Rodar o Hermes de graça — opções reais (2026-09-16)

Hardware do PC: AMD Radeon RX 6600 (8 GB VRAM), 16 GB RAM. Ollama já instalado com `gemma3:4b`.

| Opção | Custo | Limite | Serve para | Config |
|---|---|---|---|---|
| **Ollama local** (`qwen3:8b` q4) | R$0, ilimitado | qualidade de modelo 8B; RX 6600 não é suportada oficialmente pelo ROCm no Windows → pode cair em CPU (lento) | perfil `tcg` (rodar CLI + colar tabela não exige raciocínio) | `model: {provider: custom, base_url: http://localhost:11434/v1, default: qwen3:8b, context_length: 32000}` |
| **OpenRouter `:free`** | R$0 | ~50 req/dia sem crédito; **US$10 uma vez** → 1.000 req/dia; modelos: `z-ai/glm-5.2:free` (256K), `nvidia/nemotron-3-ultra-550b-a55b:free` (1M), `nvidia/nemotron-3.5-lightning:free` | perfil `onco` e `usmle` (modelos grandes) | `OPENROUTER_API_KEY` no `.env`; `model: {provider: openrouter, default: z-ai/glm-5.2:free}` |
| **Groq** | R$0 | 1.000 req/dia, 30 req/min | `tcg` e `usmle` (rápido) | `providers.groq: {api: https://api.groq.com/openai/v1, key_env: GROQ_API_KEY}`; `model: {provider: custom:groq, default: llama-3.3-70b-versatile}` |
| **Google Gemini** (AI Studio) | R$0 | free tier por minuto/dia | `usmle` (contexto longo, boa em texto médico) | `GEMINI_API_KEY`; `model: {provider: gemini, default: gemini-2.0-flash}` (ver ids atuais em `hermes model`) |
| **NVIDIA NIM** | créditos grátis no cadastro, sem cartão | ~40 req/min | backup do `onco` | `hermes model` → NVIDIA; modelo `nousresearch/hermes-3-llama-3.1-70b` |
| **opencode-free** | R$0, sem chave | não documentado | teste inicial | `hermes model` → `opencode-free` |
| Nous Portal | assinatura | — | não é grátis | — |

**Correções 2026-09-17 (testado):**
- `opencode-free`: o picker lista 6 modelos (muse-spark, mimo-v2.5, ling-3.0, nemotron-3-ultra, nemotron-3.5-lightning) mas é catálogo estático; a chamada real em `https://opencode.ai/zen/v1/chat/completions`, mesmo com os headers do Hermes (`User-Agent: HermesAgent/0.21.3`, Authorization vazio), devolve `FreeTierError: OpenCode's free tier can only be used from within OpenCode`. MORTO para o Hermes. Não escolher nada nesse picker.
- GitHub Models via `gh auth token`: HTTP 410 (retirement brownout). MORTO.
- Hermes exige contexto mínimo de 64K (`MINIMUM_CONTEXT_LENGTH`): `qwen3:8b` (40K) não sobe; `qwen3:4b` sobe com `context_length: 65536` mas cai 50% em CPU na RX 6600.
- O que FUNCIONA hoje: Gemini AI Studio free no perfil `tcg` (`gemini-3.5-flash-lite`; `3.8-flash` = 5 req/min → 429). Free tier do Google treina com os dados → NÃO usar no `onco`.

Regra de encadeamento (`hermes fallback add`): primário gratuito → segundo gratuito → só então pago. Um cron agentic gasta 10-30 requisições; 50/dia do OpenRouter sem crédito cobre 2-3 jobs/dia, não mais.

Alocação recomendada (custo zero):
- `tcg` → Groq (llama-3.3-70b) com fallback Ollama local.
- `usmle` → Gemini free com fallback OpenRouter `:free`.
- `onco` → OpenRouter `nemotron-3-ultra-550b:free` ou `glm-5.2:free`, fallback NVIDIA NIM. Honestidade: nenhum desses iguala Opus/Fable em raciocínio clínico; o red-team fica mais importante, não menos. Se quiser garantia de qualidade neste perfil, é o único onde vale pagar.

Repos no GitHub do operador sobre isso: **nenhum**. Os 17 repos são scanners, oncology, ferramentas-clinicas, asi-evolve, autoresearch (Karpathy, local). Não há nada sobre Hermes ou LLM gratuita — este documento é o primeiro artefato.

## 6. Ordem de execução sugerida (quando autorizar)

1. Instalar + `hermes setup` + `hermes doctor`.
2. Criar perfil tcg, colar SOUL.md, testar 1 scan à mão: `hermes -p tcg -z "rode o COMC grupo 1 e entregue comc_summary.py verbatim"`.
3. Validar que a tabela veio com os 2 links por linha. Se não → ajustar SOUL, não a tabela.
4. Gateway Telegram + 1 cron (COMC semanal, o mais barato).
5. Só então perfil usmle.
