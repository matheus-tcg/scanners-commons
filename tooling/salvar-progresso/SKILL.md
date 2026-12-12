---
name: salvar-progresso
description: Use quando o usuário digitar /salvar-progresso ou pedir para salvar o estado atual do projeto. Atualiza HANDOFF.md, README.md e, se pertinente, CLAUDE.md, e registra o projeto no índice global. Funciona em chat, Cowork e Claude Code (local ou nuvem).
---

# Salvar progresso

Objetivo: deixar o projeto pronto para uma sessão nova retomar sem perguntar nada.

## 0. Detectar o modo (antes de tudo)
- **Modo A — com terminal** (Claude Code local/nuvem, Cowork com pasta): `git`/`gh` disponíveis.
- **Modo B — sem terminal, com GitHub** (chat/Cowork com conector GitHub ou Composio): grava os arquivos pelo conector, num branch, nunca direto na principal se o projeto exige PR.
- Conector só de leitura (sem ferramenta de criar branch ou gravar arquivo) não é Modo B: ler os documentos atuais por ele e seguir o Modo C.
- **Modo C — sem acesso a arquivos ou sem permissão de escrita**: gerar no chat o conteúdo completo do HANDOFF.md (bloco de código pronto para colar) e dizer onde salvar. Nunca afirmar que salvou.

## Passos
1. Identificar o projeto: raiz do repo (`git rev-parse --show-toplevel`) ou, nos modos B/C, o repo citado na conversa. Se ambíguo, perguntar.
2. Levantar o estado real: `git status`, `git log --oneline -15`, PROGRESS.md (se existir), testes/checagens desta sessão. Nunca inventar resultado de teste.
3. Atualizar `HANDOFF.md` na raiz com:
   - Data e hora (America/Sao_Paulo) e branch/commit atual.
   - Estado atual (o que funciona e foi testado de verdade).
   - Pendências em ordem, uma por linha.
   - Bloqueios e o que depende do usuário.
   - **Mapa de documentos**: caminho/URL de README.md, HANDOFF.md, CLAUDE.md, PROGRESS.md e demais docs relevantes.
   - Prompt pronto para colar numa sessão nova.
4. Atualizar `README.md`: o que o projeto faz, como instalar, rodar e testar, status. Sem pendências internas.
5. Atualizar `CLAUDE.md` só se mudaram regras fixas, comandos ou arquitetura.
6. Registrar no índice global `projetos.md` do repo privado `matheuscllm-projects/pendencias` (criar se não existir): uma linha `nome | apelidos | caminho local | URL GitHub | caminho do HANDOFF.md | branch do HANDOFF`; atualizar se já existir. Na coluna de branch, registrar o branch em que o HANDOFF é de fato publicado no passo 7 (branch de trabalho, com ou sem PR aberto; a principal só se o commit for direto nela); trocar para a principal quando esse branch for juntado. No PC, espelhar em `~/.claude/projetos.md`.
7. Commit pequeno (`docs: salvar progresso`) e push seguindo as regras do projeto (branch + PR quando exigido). Nunca force-push na principal.
8. Responder com: o que foi atualizado, caminho/URL de cada arquivo e a próxima ação.

## Regras
- Não gravar dados sensíveis, chaves ou dados de pacientes.
- Não apagar seções antigas sem necessidade; mover histórico para PROGRESS.md.
