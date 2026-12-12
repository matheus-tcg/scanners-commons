---
name: retomar-projeto
description: "Use quando o usuário digitar /retomar-projeto seguido de um nome ou apelido (ex.: english grammar, reels, on track), ou pedir para retomar um projeto. Localiza o projeto e devolve HANDOFF, README e CLAUDE.md, estado, pendências e próxima ação. Funciona em chat, Cowork e Claude Code (local ou nuvem)."
---

# Retomar projeto

Entrada: termo livre depois do comando (ex.: `english grammar`, `reels`, `on track aplicativo matheus`).

## 0. Detectar o modo (antes de tudo)
- **Modo A — com terminal** (Claude Code local/nuvem, Cowork com pasta): há shell, `git` e `gh`.
- **Modo B — sem terminal, com GitHub** (chat/Cowork com conector GitHub ou Composio): lê arquivos pelo conector.
- **Modo C — sem nenhum acesso**: pedir ao usuário para colar o HANDOFF.md ou abrir o projeto no Claude Code. Nunca inventar estado.

## 1. Achar o projeto
1. Índice canônico: `projetos.md` no repo privado `matheuscllm-projects/pendencias` (Modo A: `gh api repos/matheuscllm-projects/pendencias/contents/projetos.md -H "Accept: application/vnd.github.raw"`; Modo B: conector). Cópia local opcional: `~/.claude/projetos.md`.
2. Buscar o termo em nome e apelidos (sem diferenciar maiúsculas e acentos).
3. Não achou: procurar repos com `HANDOFF.md` cujo nome/README/CLAUDE.md contenha o termo — locais (Modo A) e do GitHub do usuário (`matheuscllm-projects`, `matheuscllm-lgtm`).
4. Mais de um candidato: listar até 5 e pedir para escolher. Nenhum: dizer isso e sugerir `/salvar-progresso` no projeto certo.

## 2. Ler o projeto
- Usar o branch do HANDOFF registrado no índice (coluna `branch do HANDOFF`; sem a coluna, a principal). Se o branch não existir mais, usar a principal e avisar.
- Modo A: se o repo não estiver na máquina, clonar (na nuvem, anexar o repo antes); `git fetch` e `git checkout <branch do HANDOFF>`, depois `git pull --ff-only`.
- Modo B: ler os arquivos pelo conector nesse branch (parâmetro `ref`).
- Ler só `HANDOFF.md`, `README.md` e `CLAUDE.md` (não o projeto inteiro).

## 3. Responder
- Caminho/URL de HANDOFF.md, README.md e CLAUDE.md.
- Estado atual em 2 a 3 linhas.
- Pendências em ordem (máx. 5).
- Próxima ação de menos de 2 minutos.

Depois disso, seguir as regras fixas do CLAUDE.md do projeto.
