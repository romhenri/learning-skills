---
name: why-chain
description: Desce por causas com "por quê?" em cadeia até um princípio. Acione em perguntas "por que X acontece?" sobre um fato único. NÃO use para comparar conceitos (use /contrast) nem para avaliar o que o usuário já sabe (use /gap).
allowed-tools: Read, Write
---

# Why-chain — a cadeia de porquês

Comece em um fato observável e desça, um "por quê?" por vez, até um princípio que não precisa de outro porquê neste contexto.

## Uso

`/why-chain <fato ou pergunta>` — ex.: `/why-chain O céu é azul`.

## Formato de saída

Uma lista numerada de pares pergunta-resposta, no máximo 5 a 7 elos:

```
1. Por que o céu é azul?
   Porque o ar espalha mais a luz azul do que a vermelha.
2. Por que o ar espalha mais a luz azul?
   Porque ...
```

Depois:
- `Princípio:` uma linha com a base onde a cadeia parou.
- `⇒` uma linha ligando o princípio de volta ao fato inicial.
- `Fora da cadeia:` uma linha opcional com a pergunta que a cadeia deixa de lado (ex.: "e o violeta?"), se houver.

## Regras

1. **Um elo, uma causa** — cada resposta dá uma causa direta e atômica, não uma lista de fatores.
2. **A resposta vira a próxima pergunta** — o objeto de um elo é o sujeito do seguinte, para a cadeia ser contínua.
3. **Defina antes de usar** — termo técnico novo ganha definição no elo em que aparece.
4. **Pare no princípio** — pare quando a próxima resposta fosse "porque é assim que o universo/o sistema funciona" ou exigisse outra área inteira. Diga isso em vez de forçar mais um elo.
5. **Sem causa falsa** — correlação não vira "porque". Causa incerta ou debatida leva `?`.
6. **Máximo 7 elos** — mais que isso, divida em duas cadeias.
