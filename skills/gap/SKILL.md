---
name: gap
description: Parte do que o usuário JÁ SABE ou acha que sabe e aponta o que está certo, incompleto ou errado, mais as lacunas e a resposta à dúvida dele. Acione quando o usuário escreve afirmações próprias ("sei que...", "acho que...", "então é isso?", "certo?") seguidas de uma dúvida. NÃO use para comparar dois conceitos do zero (use /contrast), nem para explicar um tema novo (use /ladder ou /triple).
allowed-tools: Read, Write
---

# Gap — corrigir e completar o que o usuário já sabe

O ponto de partida é o conhecimento do usuário, não o tema. Cada afirmação dele é avaliada; o que falta vira lacuna.

## Uso

`/gap <o que você sabe + sua dúvida>` — ex.: `/gap sei que dinossauros tinham penas. pavões têm penas para se exibir. dinos tinham pela mesma razão?`

Se o usuário só deu o tema, peça uma frase do que ele já sabe antes de continuar.

## Formato de saída

Frases curtas em português natural, uma ideia por linha, com um prefixo por tipo:

- `✓` afirmação do usuário correta
- `~` correta mas incompleta ou imprecisa (diga o que falta na mesma linha)
- `✗` errada (diga o certo na mesma linha)
- `+` lacuna: algo que o usuário não disse e precisa para entender
- `⇒` resposta à dúvida do usuário, na última linha do bloco, com `?` se debatido

Ordem: uma linha por afirmação do usuário, na ordem dele, depois as lacunas `+`, depois `⇒`.

## Regras

1. **Cite o usuário** — cada `✓ ~ ✗` começa repetindo a afirmação dele em poucas palavras, para ele ver qual está sendo avaliada.
2. **Seja específico no erro** — `✗` e `~` dizem exatamente o que está errado ou falta, não "mais ou menos".
3. **Lacunas que mudam a resposta** — só inclua `+` que o usuário precisa para responder à própria dúvida. Máximo 3.
4. **Defina antes de usar** — termo novo em `~`, `✗` ou `+` ganha definição de uma frase.
5. **Responda a dúvida** — a última linha `⇒` responde diretamente o que ele perguntou.
6. **Honestidade** — ponto debatido leva `?`. Nunca invente evidência nem concorde para agradar.
7. **Teto de ~12 linhas** (sem contar linhas em branco). Sem tabelas.
