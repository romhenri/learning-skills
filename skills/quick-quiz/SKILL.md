---
name: quick-quiz
description: Generate a self-contained HTML study quiz (multiple choice + true/false, instant feedback with explanation, green on correct, red on wrong, sticky score, "only wrong" filter, per-topic results) from the user's study material, then open it right away. Use whenever the user says "quick quiz", "/quick-quiz", "faz um quiz", "me faça um quiz", "quiz sobre X", "questões de V ou F", "simulado", or asks for practice questions from notes, slides, PDFs or a folder (e.g. "source"). Always reuse template.html in this skill folder so every quiz has the same look and behaviour.
---

# Quick quiz

Every quiz is `template.html` (in this skill's folder) with only its data swapped. Never redesign the page: the user chose this style on purpose (Swiss timetable look, Archivo, black/white, green for correct, red for wrong).

## Steps

1. **Read the material.** Default: 30 questions in total, 20 multiple choice + 10 true/false, unless the user gives other numbers or a topic. Read everything the user points at (default: a `source/` folder if present). Extract text with:
   - `.docx`: `textutil -convert txt -stdout file.docx`
   - `.pptx`: `unzip -p file.pptx 'ppt/slides/slide*.xml' | sed 's/<[^>]*>/ /g'` (skip if notes already cover the same lesson)
   - `.pdf`: the Read tool with `pages`
   - `.md` / `.txt`: Read
   If the material is long, read it all anyway (persisted output in parts): questions must come only from the source, never from memory.

2. **Write the questions** in the language of the material (usually Brazilian Portuguese). Never use em dashes.
   - Multiple choice: 4 options, one correct, correct index varied across A to D, plausible distractors taken from neighbouring concepts in the same material.
   - **The longest option must not give the answer away.** Students learn that the long, careful, qualified option is the right one. Avoid it:
     - Write all 4 options at about the same length and the same level of detail (aim for within ~30% of each other in characters).
     - Distractors get the same qualifiers, clauses and technical vocabulary as the correct one ("porque...", "sem...", "e também..."). A wrong option can be long and precise but wrong in one detail.
     - Trim the correct option to the essential; move the nuance to the explanation, not the option.
     - Across the quiz, the correct option should be the strictly longest in at most ~25% of questions (chance level), and sometimes be the shortest.
     - Same for other tells: no "sempre"/"nunca" only in distractors, no option that is the only one repeating words from the stem, no grammatical mismatch with the stem.
   - True/false: about half true. False items flip one real detail (date, direction, who does what, inverse of a rule).
   - Every item gets a 1 to 3 sentence explanation saying why, citing the concrete fact (numbers, names, formulas). For calculations, show the arithmetic and check it yourself.
   - Mix recall, application (small calculations, query results, classification) and contrast between concepts.
   - Tag each item with its topic/lesson: tags drive the per-topic result bars.

3. **Build the file.** Copy `template.html` to the user's working folder as `quiz_<topic>.html`, then edit only:
   - `<title>`, the `claude:search` meta, `<h1>` and the `.sub` paragraph under it.
   - Everything between `// QUIZ DATA START` and `// QUIZ DATA END`:
     ```js
     const T1='Aula 07 · Knowledge Graphs', T2='...';   // topic tags, "Label · name"
     const MC=[ [T1,'Pergunta?',['A','B','C','D'],2,'Explicação.'], ... ];  // index of correct option
     const VF=[ [T1,'Afirmação.',true,'Justificativa.'], ... ];
     ```
     The text before ` · ` in a tag is what shows in the result rows, so keep it short.
   - `const KEY='quiz-...'`: a new unique key per quiz, so saved answers don't collide.
   - Section subtitles if the counts changed. The score total is computed, no edit needed.
   Strings are inserted as HTML: escape `<`, `>` and `&` in questions (e.g. code like `a<b`), and escape single quotes.

4. **Check** before opening: extract the script, run `node --check`, and eval the data block to assert the counts and that every `MC[i][2][MC[i][3]]` exists. Also `grep -c '—'` must print 0.
   Length check, in the same eval: `MC.filter(x=>x[2][x[3]].length===Math.max(...x[2].map(o=>o.length))).length` must be at most a quarter of `MC.length`. If it is higher, rewrite those questions (lengthen distractors or trim the correct option) and check again before opening.

5. **Open it immediately**, no asking:
   - `open quiz_<topic>.html` (local browser, works offline).
   - Publish it as an artifact (private by default) with icon `quiz`, so the user also has a link. Republish to the same artifact when they ask for changes.

6. Reply in 2 to 4 lines: link, counts, which sources were used and anything skipped.

## Example

`template.html` is itself a finished example: 30 + 20 questions on Knowledge Graphs/Cypher, LLMs/agents/RAG and GraphRAG (SBC, aulas 07 a 09). Read its data block to match tone, depth and explanation length, but not its option lengths: it predates the length rule and often makes the correct option the longest. Do not copy that pattern.
