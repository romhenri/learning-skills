---
name: triple
description: Ensina um tema como lista de afirmações atômicas em linguagem natural (sujeito + predicado + objeto), comprimidas progressivamente. Acione em "monte triplas", "me ensina X em frases curtas" ou quando o usuário quer um mapa de fatos de um tema ou relação. NÃO use para corrigir o que o usuário já sabe (use /gap).
allowed-tools: Read, Write
---

# Triple — aprender por afirmações atômicas

Ensine um tema como uma sequência curta de frases simples. Cada frase é uma tripla
(sujeito, predicado, objeto) em português natural, uma ideia por linha.

## Uso

`/triple <tema ou relação>` — ex.: `/triple Dinossauros e Galinha`.

## Formato de saída

Só frases, em blocos separados por linha em branco (um bloco por subtema). Sem tabelas, grafo, legenda ou perguntas de revisão (a menos que peçam).

1. **Frases** — as triplas, uma por linha.
2. **Regra geral** (opcional) — linha prefixada com `*`, só quando transforma frases em conclusões. Máximo 2-3.
3. **Conclusões** — linhas prefixadas com `⇒`, encadeando o que foi dito.

```
Galinha é uma Ave
Ave é um Terópode
Terópode é uma subordem de Dinossauro

*Na biologia, se X descende de Y, então X também é Y

⇒ Galinha é um Dinossauro
```

## Regras das frases

1. **Atômica** — um fato por frase. Separe "A é grande e rápido" em duas.
2. **Linguagem natural** — frases curtas, no presente, como faladas em voz alta.
3. **Defina antes de usar** — todo termo técnico novo ganha uma frase de definição ("X é ...", "X serve para ...") antes de aparecer em outras. Se o usuário precisaria pesquisar o termo, falta uma definição.
4. **Mesmo nome sempre** — a mesma entidade com o mesmo nome em todas as frases.
5. **Do conhecido ao novo** — cada frase se apoia nas anteriores.
6. **Verbos simples e reutilizados**: é, tem, vive em, come, descende de, pertence a, evoluiu de, produz.
7. **Direção importa** — "Galinha descende de Terópode", não o inverso.
8. **Honestidade** — fato incerto ou debatido leva `?` no fim. Nunca invente evidência.
9. **Curto** — até ~25 frases por passada; se precisar de mais, divida em subtemas.

## Compressão progressiva

Início **explícito e repetitivo** para o entendimento básico (definições, hierarquia). Ao longo da lista, comprima com 3 mecanismos. Quanto mais avançada a lista, mais compressão.

### 1. Sujeitos equivalentes com "e" — desde o início
Frases com o mesmo predicado e objeto, cuja repetição não traz entendimento novo, viram uma.
```
Tyrannosaurus é um Terópode
Velociraptor é um Terópode
→ Tyrannosaurus e Velociraptor são Terópodes
```

### 2. Parênteses "como" — só após o padrão aparecer por extenso
Um sujeito já conhecido entra entre parênteses para ligar a outro grupo que compartilha o fato.
```
Galinha tem ossos ocos
Terópode tem ossos ocos
→ Terópodes (como a Galinha) têm ossos ocos
```

### 3. Parênteses de grupo — só após o padrão aparecer por extenso
O grupo de uma entidade já conhecida vai entre parênteses no sujeito, no lugar da frase "X é um Y".
```
Oviraptor é um Terópode
Oviraptor chocava ovos de casca dura
→ Oviraptor (Terópode) chocava ovos de casca dura
```

### Regras de compressão
- Mecanismo 1 vale desde a primeira frase. Os 2 e 3 só depois que o padrão correspondente já foi mostrado por extenso ao menos uma vez na lista (em qualquer fato).
- Concorde verbo e plural (Terópodes ... têm).
- Nunca comprima se a frase deixar de ser atômica ou ambígua.
