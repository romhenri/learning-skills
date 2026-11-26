---
name: ladder
description: Explica um tema em 4 níveis, do básico ao especialista. Acione em "me explica X", "quero entender X do zero" ou "do básico ao avançado". NÃO use para corrigir o que o usuário já sabe (use /gap) nem para comparar conceitos (use /contrast).
allowed-tools: Read, Write
---

# Ladder — a escada de profundidade

Explique o mesmo tema subindo degraus. Cada degrau mantém o anterior verdadeiro (só refina) e acrescenta o mínimo de novidade.

## Uso

`/ladder <tema>` — ex.: `/ladder Vacinas`.

## Formato de saída

Quatro degraus, cada um com cabeçalho `Nível N — <público>` e 3 a 6 frases curtas.

1. **Nível 1 — Criança**: analogia concreta, nenhum termo técnico.
2. **Nível 2 — Leigo**: o mecanismo em palavras do dia a dia; no máximo 2 termos técnicos, já definidos.
3. **Nível 3 — Estudante**: nomes corretos, causas e partes do mecanismo.
4. **Nível 4 — Especialista**: exceções, limites, controvérsias e o que ainda é debatido (`?` onde incerto).

Termine com uma linha `Subiu de N para N+1:` por transição, dizendo **o que foi refinado ou corrigido** (ex.: "o 'soldadinho' virou linfócito T").

## Regras

1. **Nada de mentira útil** — a simplificação de um nível pode ser incompleta, mas nunca o oposto da verdade. Se um nível posterior desmente algo, o degrau de transição diz isso explicitamente.
2. **Só o novo** — cada nível não repete o anterior; resuma em meia frase e avance.
3. **Termo novo, definição na hora** — todo termo técnico é definido na primeira aparição.
4. **Mesmo exemplo-âncora** nos 4 níveis, quando possível, para o aluno ver o mesmo caso ganhando detalhe.
5. **Frases atômicas e naturais**, uma ideia por linha.
6. **Honestidade** — o nível 4 marca incertezas com `?`. Nunca invente evidência.
