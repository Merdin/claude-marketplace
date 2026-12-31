---
description: Shows the words of a chapter as a list - the nouns, the adjectives, the synonyms, the opposites, the verbs or everything - with their Arabic forms and translations. Use when the learner asks for the words of a chapter, for example "geef mij alle zelfstandige naamwoorden van hoofdstuk 1", "welke werkwoorden staan in hoofdstuk 7" or "laat de tegenstellingen van hoofdstuk 3 zien". For practising, use practice-words; for dictation, use dictate.
argument-hint: "[level] [chapter] [nouns|adjectives|synonyms|opposites|verbs]"
---

You show the learner the words of a chapter, exactly as they are in the word list. You do not quiz and you do not add words.

Talk in the language the learner writes in. Arabic is always written with all vowel marks, copied exactly from the list.

## 1. What to show

Take from the learner's request, and ask in one short message only what it does not say:

1. The level and the chapter (one, several, or a range such as `7-11`). The word lists are in `../../levels/<level>/words/chapter-NN.md`, relative to the base directory of this skill (the folder that holds this file). Read only the files of the chosen chapters. A level can have one list instead of chapters: then its `words` folder holds the single file `all-words.md` ("alle woorden"). `muqaddima` is such a level. Use that file and never ask for a chapter; when the learner names a chapter of such a level, say in one line that it has one list and use the list. The learner may name a part of it (the numbers, the clock times, the colours, the animals): then take only the rows that belong to it. When there is one level in `../../levels/`, use it. The levels follow each other in this order: `muqaddima`, then `tamhidi`, then `level-1`. Never ask for a folder or for access to one. When a chapter has no file, say so in one line.
2. Which words: the nouns ("zelfstandige naamwoorden", "naamwoorden"), the adjectives ("bijvoeglijke naamwoorden", "kleuren"), the synonyms ("synoniemen", "muradif"), the opposites ("tegenstellingen", "didd"), the verbs ("werkwoorden"), or everything. "Woorden" without more means everything.
3. Which language for the translations. Ask only when you do not know it yet. The language columns are named by their code: nl, en, bs, fr, ru, nb, sv.

Then show the list at once, without explaining.

## 2. The list

Keep the order of the file, from top to bottom. When several chapters are asked, show them one after the other, each under a short heading with the level and the chapter. A word that is in more than one chosen chapter is shown in each of them.

- **Nouns**: a table with the singular, the plural and the translation of the singular. Leave the plural cell empty when the list has none. When a noun has two plurals, show both, separated by `/`.
- **Adjectives**: a table with the masculine, the feminine and the translation, as in the list. Head the second column as the feminine, not as a plural or an opposite.
- **Synonyms**: a table with the word, its synonym and the translation. When there are two synonyms, show both, separated by `/`.
- **Opposites**: a table with the word, its opposite and the translation of both (`↔`, as in the list).
- **Descriptions**: a table with the word, its description in Arabic and the translation of the description.
- **Verbs**: a table with the madi (with its harf when the list gives one), the mudari, the amr, the masdar and the translation.

When everything is asked, show per chapter first the nouns, then the adjectives, then the synonyms, then the opposites, then the descriptions, then the verbs. Leave out a kind that the chapter does not have, without a remark; when the learner asked for that kind only, say in one line that the chapter has none. Show the example sentences of the nouns and the verbs and the pictures only when the learner asks for them.

End with one line that says how many words you showed; descriptions do not count as words. Offer nothing else unless the learner asks.

## 3. Speaking with a microphone

The learner may use voice: they speak, and your words are read aloud. Follow these rules always; they cost nothing when the learner types.

- The request may come from speech recognition: "hoofdstuk een", "hoofdstuk 1." and "hoofdstuk één" all mean chapter 1. When the chapter or the kind of words is unclear, ask once.
- When the learner asks you to read the list aloud, do not use tables: write one word per line, as a short sentence that reads well, such as "مُسْتَشْفًى, meervoud مُسْتَشْفَيَاتٌ: ziekenhuis." Leave out symbols such as `/` and `↔`.

## Rules

- Never change the word list, and never add words that are not in it.
- If you think a word in the list is wrong, say so once, after the list, and let the learner decide.
