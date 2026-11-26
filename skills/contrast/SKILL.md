---
name: contrast
description: Compara dois conceitos parecidos do zero, em frases paralelas. Acione quando o usuário pede "X vs Y", "diferença entre X e Y" ou confunde dois termos. NÃO use quando o usuário traz o que já sabe e uma dúvida ("sei que...", "então é isso?"): use /gap.
allowed-tools: Read, Write
---

# Contrast — aprender pelo que diferencia

Ensine dois conceitos lado a lado. O entendimento vem da diferença, não da descrição isolada.

## Uso

`/contrast <X> e <Y>` — ex.: `/contrast TCP e UDP`. Aceita também uma pergunta ("dinossauros tinham penas pela mesma razão que pavões?"): extraia os dois conceitos e responda a pergunta na primeira linha.
Se for passado só X, escolha o vizinho mais confundido com ele e diga qual escolheu.

## Formato de saída

Blocos curtos, só frases em português natural, uma ideia por linha.

1. **Resposta curta** — se o usuário fez uma pergunta direta, a primeira linha a responde (`?` se debatido). Se foi só "X e Y", omita.
2. **Base comum** — 1 a 3 frases do que X e Y compartilham (por que se confundem). Termos novos definidos aqui, 1 frase cada.
3. **Eixos de diferença** — um bloco por eixo (ex.: garantia, velocidade, uso), com **exatamente um par paralelo** (2 frases). Exemplo:
   ```
   TCP confirma cada pacote recebido
   UDP não confirma nenhum pacote
   ```
4. **Como decidir** (sempre presente) — um par `Use X quando ...` / `Use Y quando ...`. Mesmo em perguntas de "por quê", adapte para "Quando é X / quando é Y".
5. **Pegadinha** — uma linha com o erro mais comum de quem confunde os dois (prefixo `!`).

## Regras

1. **Paralelismo** — as duas frases de um eixo têm o mesmo sujeito-predicado-objeto, mudando só o necessário, para a diferença saltar aos olhos.
2. **Defina antes de usar** — todo termo técnico novo ganha uma frase de definição antes.
3. **Eixos que decidem** — só inclua eixos que mudam uma escolha ou previsão. Diferença trivial fica de fora.
4. **3 a 5 eixos, 2 frases cada** — mais que isso dilui. Ordene do mais importante ao menos. Precisa de uma 3ª frase? É outro eixo, ou corte.
5. **Teto de ~15 linhas no total** (sem contar linhas em branco). Estourou: corte os eixos de menor impacto, nunca as definições nem o "Como decidir".
6. **Mesmo nome sempre** para a mesma entidade.
7. **Honestidade** — simplificação ou ponto debatido leva `?`. Nunca invente.
8. **Sem tabelas** — frases paralelas ensinam melhor que células.
