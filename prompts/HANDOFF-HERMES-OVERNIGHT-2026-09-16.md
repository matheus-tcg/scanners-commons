# HANDOFF — Hermes Agent: deixar configurado e pronto até amanhã (2026-09-16, noite)

Para: sessão Claude que instalou o Hermes (v0.21.3 em `%LOCALAPPDATA%\hermes\hermes-agent\`).
De: sessão que desenhou o blueprint. Operador autorizou execução autônoma desta noite ("quando eu acordar amanhã ele estar configurado e pronto para uso").
Blueprint completo (LEIA antes): `~/scanners-commons/prompts/hermes-agent-blueprint-2026-09-16.md`.

## Objetivo da noite (critério de pronto)

Amanhã de manhã o operador abre um terminal, digita `hermes -p tcg chat`, pede "rode o COMC grupo 1 e entregue comc_summary.py verbatim" e recebe a tabela com 2 links por linha. Sem chave paga. Perfis `onco` e `usmle` criados com SOUL.md, aguardando só chave de API (checklist ao final).

## Restrições duras (não negociáveis)

1. **Custo zero.** Só Ollama local e, se funcionar, GitHub Models via o `gh` já autenticado. Não criar conta em provedor nenhum; não digitar chave nova nenhuma. Chaves são do operador.
2. **`hermes setup` NÃO funciona em background** (NoConsoleScreenBufferError, já visto). Use só `hermes config set <chave> <valor>`, `hermes config edit` (não), ou escreva `config.yaml` direto com o Write tool.
3. **Não editar código dos repos de scanner, não abrir PR, não commitar** em repo nenhum. Só ler e rodar.
4. **Não instalar gateway Telegram/WhatsApp** (precisa token do operador). Não criar cron nenhum: a regra "sem check-ins automáticos" (2026-09-12) exige pedido explícito por job; deixe os comandos prontos no relatório final.
5. **Não tocar em `~/oncology`** além de ler `system-prompt.md` e `CLAUDE.md` para montar o SOUL.md. Nada de commit, nada de rodar Discovery Cycle.
6. Windows: `PYTHONIOENCODING=utf-8` em tudo. `python` = 3.12.
7. Processos longos: detached (`Start-Process`) + Monitor, o harness mata Bash em background.

## Passos (nesta ordem)

### 0. Já sabido por você (memória `hermes-agent-local-ollama-setup`) — não repetir
- `opencode-free` e Nous free tier NÃO funcionam. Não retestar.
- `qwen3:4b` roda 100% GPU (~61 tok/s) com `tools`. `gemma3:4b` sem tools.
- O classificador do auto mode bloqueia `hermes chat` a partir do Claude Code ("Create Unsafe Agents"). Então: tente `hermes -p tcg -z "..."` UMA vez em cada teste da seção 3; se bloquear, não insista: registre o comando exato no relatório para o operador rodar de manhã e valide o que dá para validar sem o loop do agente (ver 3b').

### 1. Modelo local
- Tentar `ollama pull qwen3:8b`. Depois `ollama run qwen3:8b "ok"` e `ollama ps`: se a coluna PROCESSOR mostrar parte em CPU, apagar (`ollama rm qwen3:8b`) e ficar no 4b. Registrar a medição.
- Opção gratuita extra sem criar conta: GitHub Models via `provider: copilot` (Hermes usa `gh auth token` como fallback; o `gh` já está autenticado nesta máquina). Testar num perfil descartável `hermes profile create probe` com `model: {provider: copilot, default: gpt-4o-mini}` e `hermes -p probe -z "responda OK"`. Se responder, é o fallback de nuvem grátis do `tcg`/`usmle`; se pedir assinatura Copilot ou bloquear, anotar e apagar o perfil (`hermes profile delete probe`).

### 2. Perfil `tcg`
```powershell
hermes profile create tcg
```
`config.yaml` do perfil (`hermes -p tcg config path` mostra onde):
```yaml
model:
  provider: custom
  base_url: http://localhost:11434/v1
  default: qwen3:8b        # ou qwen3:4b
  context_length: 32000
terminal:
  backend: local
  cwd: C:\Users\mathe
  env:
    PYTHONIOENCODING: utf-8
    PYTHONUTF8: "1"
memory:
  enabled: true
```
`SOUL.md` do perfil: copiar VERBATIM o bloco "SOUL.md do perfil tcg" da seção 3.1 do blueprint.
Desligar `write_file` e `patch` no perfil tcg (`hermes -p tcg tools` é interativo; se não der sem console, deixar anotado).

### 3. Prova real do `tcg` (obrigatória)
a) Smoke: `hermes -p tcg -z "Liste os scripts de ~/scanner-comc que geram tabela de entrega e diga o comando exato"`. Esperado: cita `comc_summary.py`.
b) Entrega verbatim SEM scan novo: localizar o XLSX/CSV mais recente em `~/scanner-comc` (saída de scan anterior) e pedir: `hermes -p tcg -z "Rode comc_summary.py sobre <arquivo> e cole a saída verbatim"`. Verificar: cada linha tem `[oferta]` e `[TCG]`? Tabela idêntica à do script rodado diretamente por você (diff)? Se o modelo reformatou, endurecer o SOUL.md e repetir. Se o 4b/8b não consegue seguir, registrar "modelo local insuficiente para o contrato" com evidência: é resultado válido.
b') Se `hermes -z` estiver bloqueado: validar o modelo direto na API do Ollama (`curl http://localhost:11434/api/chat` com uma `tools` de exemplo que chame `terminal`) e confirmar que ele emite tool_call bem formado. Rodar você mesmo `comc_summary.py` sobre o arquivo e colar a saída no relatório como "esperado", para o operador comparar de manhã.
c) Só se (b) passou e for antes das 04:00: scan real pequeno, COMC `--group 1 --min-discount 20`, detached, e entrega via `comc_summary.py`.

### 4. Perfis `onco` e `usmle` (só estrutura)
- `hermes profile create onco` / `hermes profile create usmle`.
- SOUL.md do `usmle`: bloco da seção 3.2 do blueprint.
- SOUL.md do `onco`: `~/oncology/system-prompt.md` integral + bloco "Vínculo ao vault / Guard-rails Hermes" da seção 3.3.
- `config.yaml` de ambos: `terminal.cwd` correto (`C:\Users\mathe\oncology` no onco); modelo = Ollama local como placeholder com comentário `# TROCAR por OpenRouter/Groq/Gemini quando o operador colocar a chave no .env`.
- `mcp_servers.biomcp` no onco: só adicionar se `uvx biomcp --help` funcionar; senão anotar.

### 5. Relatório final (arquivo + chat)
Escrever `~/scanners-commons/prompts/HERMES-STATUS-2026-09-17.md` com:
- O que ficou pronto, com a saída real dos testes (a) e (b), colada.
- O que NÃO ficou e por quê (ex.: modelo local não segue contrato, opencode-free indisponível, ROCm em CPU).
- Checklist do operador para de manhã (5 linhas): 1) criar chave OpenRouter/Groq/Gemini e colar em `<perfil>/.env`; 2) `hermes -p tcg gateway setup` para Telegram; 3) autorizar quais crons (comandos prontos na seção 4 do blueprint); 4) rodar `hermes -p tcg tools` para desligar escrita; 5) decidir se paga no perfil onco.
- Comandos de cron da seção 4 do blueprint copiados, prontos para colar.
Não commitar nada. Terminar a sessão ao concluir o relatório.
