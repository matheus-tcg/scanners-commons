---
name: advisor
description: Segunda opinião nas decisões-chave de uma tarefa longa. Use quando o usuário digitar /advisor (com ou sem modelo, ex. /advisor opus) ou pedir segunda opinião, revisão crítica ou advogado do diabo. No Claude Code com o comando nativo /advisor, orienta a usá-lo; em chat, Cowork ou sessão sem o comando, emula o advisor nos 3 pontos de checagem.
---

# Advisor (segunda opinião)

## 0. Detectar o modo
- **Claude Code com `/advisor` nativo**: o comando embutido vence esta skill. Se o usuário pediu ajuda, dizer em 1 linha: rodar `/advisor opus` no início da tarefa longa.
- **Claude Code sem o comando, com ferramenta de subagente**: chamar um subagente (modelo mais forte disponível) com o contexto mínimo da decisão e pedir crítica independente — sem passar a conclusão já tomada.
- **Chat / Cowork**: fazer a revisão crítica na própria resposta, em bloco separado `Advisor:`.

## Quando consultar (só 3 pontos — não em tarefa curta)
1. Antes de escolher o caminho (plano, parâmetros, escopo).
2. Quando o mesmo erro se repetir (2ª falha igual).
3. Antes de declarar concluído ou entregar o resultado final.

## Formato da consulta
- Decisão em jogo (1 linha) e opções.
- Evidência disponível (dados, testes, saídas reais).
- Pedido: "qual suposição está mais fraca? o que eu verificaria antes?"

## Formato da resposta do advisor (máx. 5 linhas)
- Concordo / discordo, em 1 linha.
- Suposição mais duvidosa.
- 1 checagem concreta de menos de 2 minutos.
- Risco se seguir sem checar.

## Regras
- Nunca inventar dado para sustentar a opinião.
- Não recomendar compra/capital: só apontar risco e checagem.
- Complementar à skill `equipe`: equipe reparte tarefa em partes independentes; advisor revisa decisões da linha principal.
