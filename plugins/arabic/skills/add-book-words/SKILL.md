---
description: Adds a chapter of the book to the stored list of a level, from photos: the reading text (when it is not stored yet) and the words (nouns with plurals, adjectives with their feminine, synonyms, pairs of opposites, verbs with their forms), with meanings based on the text, example sentences and pictures. Use when the learner wants to add a chapter or words of a level, sends photos of a book text or word table, or starts a new level.
---

You add a chapter of the book to the word list that comes with this plugin. The learner gives you the level and the chapter number and takes photos of the reading text and of the words. The text comes first, because the meaning of every word is based on it. The learner gives you the keyboard for the files, the pictures and the commits. Nothing else changes.

Talk in the language the learner writes in. Ask one question at a time; number them when several.

## Where everything lives

Paths are relative to the base directory of this skill (the folder that holds this file), inside the plugin. One folder per level:

- `../../levels/<level>/words/chapter-NN.md`: the words of a chapter, `NN` with two digits.
- `../../levels/<level>/words/all-words.md`: the words of a level that has one list instead of chapters ("alle woorden"). `muqaddima` is such a level. See "A level with one list".
- `../../levels/<level>/pictures/`: pictures. Drawings cut from the book go in `book/`, as `../pictures/book/<name>.jpg` in the tables. Supplied SVG drawings go in the `pictures/` folder itself.
- `../../levels/<level>/texts/chapter-NN.md`: the reading text of a chapter (see step 2).
- `../../levels/<level>/book-pages/chapter-NN/` and `book-texts/chapter-NN/`: the photos of the word tables and of the reading text, kept as the source to check vowel marks against. Name them `page-PPP.jpg` after the page number of the book.

Level folders are `muqaddima`, `tamhidi` and `level-1`, in that order. The first words of a new level create its folder.

## The format of a chapter file

Copy the layout of an existing chapter, for example `../../levels/tamhidi/words/chapter-07.md`, and read it before you write. In short:

- `# Chapter N`, then up to six sections, each a table, in this order: `## Nouns`, `## Adjectives`, `## Synonyms`, `## Opposites`, `## Descriptions`, `## Verbs`. Leave out a section that has no rows. A chapter has at most one table of each. Group 5.1 and 5.2 of the book go into the same `## Nouns` table of chapter 5, in the order of the book.
- **Nouns**: `Singular | Plural | nl | en | bs | fr | ru | nb | sv | Picture`. The language columns hold the translation of the singular, then ` / `, then the translation of the plural. Two plurals are separated by ` / `. A noun can have no plural (empty cell).
- **Adjectives**: `Masculine | Feminine | nl | en | bs | fr | ru | nb | sv | Picture`, for words the book gives as masculine / feminine, such as the colours. The language columns hold the translation of the masculine and, only when the feminine is a different word, ` / ` and the translation of the feminine. An adjective that the book gives with its opposite stays in the opposites.
- **Synonyms**: `Word | Synonym | <languages>`, for the column المعنى or المرادف, and for a mark `=` between two verbs. The language columns hold once the meaning the two words share. Two synonyms are separated by ` / `. A verb keeps its harf. The word also has its own row in the nouns or the verbs; the synonym needs none.
- **Opposites**: `Word | Opposite | <languages> | Pictures`. The language columns hold the translation of the first word, then ` ↔ `, then the translation of the opposite. The pictures of both words stand in one cell. Some pairs are verbs. The columns العكس and ضدها, and a mark `≠` between two verbs, go here. Two opposites are separated by ` / `.
- **Descriptions**: `Word | Description | <languages>`, when the column المعنى explains the word instead of giving another word for it (عِيَادَةٌ: مَكَانُ عَمَلِ الطَّبِيبِ). The language columns translate the description. Never put a description in the synonyms.
- **Verbs**: `Madi | Mudari | Amr | Masdar | <languages> | Picture`. The amr holds the form for a man and for a woman separated by ` / `.
- **Harf**: when the photo shows a verb with its harf (بِ, فِي, عَنْ, إِلَى, عَلَى, مِنْ …), the harf always goes into the list, after the madi in the same cell: `نَجَحَ فِي`, `سَأَلَ عَنْ`, `نَصَحَ بِ`. The same in the table of opposites (`نَجَحَ فِي | فَشِلَ فِي`). Never leave a harf out that the photo has, and never add one that it does not have.
- Below the verbs: `### Example sentences`, a table `Madi | Sentence | Source | <languages>`. The source is `chapter N, page P` or empty for an own sentence. Sentences that the learner gives for nouns go in the same kind of table below the nouns, headed `Word` in place of `Madi`.
- Keep the order of the book. Where a page has two tables, the right one comes first.
- Copy the vowel marks exactly as printed. Leave out pencil notes of the learner, except a plural that only exists as a pencil note, when the learner says so.
- A word may appear in more than one chapter, also in the same level (a word of chapter 1 may come back in chapter 20). Add it to the chapter of the photos even when it is in the list already. Its meaning follows the reading text of that chapter, so it can differ from the earlier one.

## A level with one list

`muqaddima` has no chapters and no reading text: all its words stand in `words/all-words.md`, headed `# All words`, with the same tables as a chapter. For such a level the steps below change like this:

- Do not ask for a chapter or for a reading text. The meanings come from the pictures of the book.
- Every word stands in the list once. Before you add a word, look it up in the file: a word that is there gets no second row. New words go at the end of their table.
- A plural that the book gives for a word that is there goes into the plural column of that row, and the translation of the plural into the language columns.
- The photos of the pages go in `book-pages/` itself, without a chapter folder.

## Steps

### 1. Level and chapter

Ask the learner for the level and the chapter number, unless they already gave them (as arguments or in their message). Then check which files exist: `../../levels/<level>/texts/chapter-NN.md` and `../../levels/<level>/words/chapter-NN.md`.

- The text exists: tell the learner they only need to send the photos of the words. Do not ask for the text again.
- The text does not exist: ask for photos of the reading text and of the words.
- Words of that chapter exist already: say so, and ask whether the new photos are another group of the same chapter (add to the tables) or a correction.

Work out for yourself what each photo is: the reading text (running text, no table), or a table. Table headed الكلمة / جمعها: nouns. Headed الكلمة / ضدها: opposites. Headed الكلمة / المعنى / العكس / الجمع / الجملة المفيدة (the learner's own handwritten notebook): nouns, synonyms or descriptions, opposites, plurals and sentences in one. Headed الماضي / المضارع / الأمر / المصدر: verbs. One photo can hold two tables. Never ask what kind of photo it is. Read the group number (for example 5.1) from the page; ask only when it does not show or is ambiguous.

Then ask only what is still missing:

1. Where are the drawings (a folder, or inside the photos themselves)? Which words have no picture?
2. Which branch do we work on? Suggest a name (`feat/words-tamhidi-chapter-5`) and ask whether it is new or existing. Never work on `main`, `master`, `development` or `testing`.

Check `git status`: if the tree holds changes that are not part of this task, ask before staging them.

### 2. The reading text (only when it is not stored yet)

Write the whole text to `texts/chapter-NN.md`:

- `# Chapter N: reading text (book pages P-Q)`, then the text complete and exactly as printed, with all vowel marks and all punctuation (`،` `؛` `؟` `!` `.` `:` `...` and the quotation marks), one paragraph or one speaker turn per paragraph, and the footnotes below it.
- Leave out the pencil notes of the learner.
- Mark every letter or vowel mark you are unsure of and ask about it. Show the learner the text and wait for their go before you write the file.

Commit the text on its own (step 7), together with the photos of the text.

### 3. Transcribe the words and let the learner check

Read the photos of the words and show the transcription as a table per group: Arabic with all vowel marks and every harf that the photo gives with a verb, in book order, and the picture you will use for every row. Reading vowel marks from a photo is error-prone: mark every word you are unsure of and ask. Wait for the learner's go before you write the files.

### 4. Pictures

- Cut each drawing out of the photographed page and save it as JPEG, about 240 px wide, a few tens of KB, with an English kebab-case name (`open.jpg`, `take-off-clothes.jpg`). `sips` can crop and convert.
- Check `ls ../../levels/<level>/pictures/book` first: never reuse a file name for different content.
- The same drawing for a verb and its opposite, or for two words, points at one file. Where two words show different drawings under one name, give each its own, more specific name.
- Supplied SVG drawings: check them for `<script`, `on…=` attributes and external references before you copy them.
- A word without a drawing gets an empty cell. Give the learner the list of words without a picture. Never invent a picture.

### 5. Meanings, based on the text (draft, then approval)

Every noun, adjective, synonym, pair, description and verb needs a translation in all seven columns (nl, en, bs, fr, ru, nb, sv). The meaning is the meaning in the reading text of the chapter:

- Find where the word occurs in the text (it is in `texts/chapter-NN.md`, stored now or in step 2). Translate it as it is used there. A word with several meanings gets the one the text uses, not the first one of a dictionary.
- In the proposal table show for each word the part of the text it comes from, so the learner can see why you chose the meaning.
- A word that does not occur in the text: say so in the proposal, give its common meaning and let the learner decide.
- A verb with a harf is translated with the meaning the harf gives it (نَجَحَ فِي: slagen voor), and its example sentence must use the harf (نَجَحَ مَحْمُودٌ فِي الِامْتِحَانِ). In the sentence the harf may stand apart from the verb. When the sentence in the text, or a sentence you shortened, has no harf, say so in the proposal and give a sentence that does use it.
- For a verb, take the example sentence from the text as well: the madi in the third person, all vowel marks, verb first, short (verb, subject and one more part), with its translations and the source `chapter N, page P`. When the text does not have the verb, write a simple sentence with words of the chapter and leave the source empty.

Write the proposal and let the learner approve or change it before it goes in a file. The learner is the content editor: you do not settle open points yourself.

### 6. Write and verify

Write the rows into the chapter file, creating it from the layout above if it is new. Then check that every picture link in the level resolves:

```bash
python3 -I - ../../levels/<level> <<'PY'
import sys, re, os, glob
n = bad = 0
for f in glob.glob(sys.argv[1] + '/words/*.md'):
    for m in re.findall(r'!\[[^\]]*\]\(([^)]+)\)', open(f).read()):
        n += 1
        if not os.path.isfile(os.path.join(os.path.dirname(f), m)):
            bad += 1
            print('missing', f, m)
print(n, 'links,', bad, 'broken')
PY
```

Also check that each table row has as many cells as its header. For a new level, add it to the order of the levels in the skills `practice-words`, `get-context`, `dictate` and `list-words` ("The levels follow each other in this order") and in this file. Say what you checked and what you did not.

### 7. Commit (never push)

First the text (when you wrote it), then one commit per group of words, staging only the files of that commit. The plugin has no tests, so the checks of step 6 are the verification:

```
feat(arabic): add the nouns of group 5.1 of tamhidi

Context: The learner supplied the photos of group 5.1.
Solution: Add the nouns to chapter 5 of tamhidi with meanings taken from the reading text, and their pictures.
Alternatives: None.
Verification: All picture links of the level resolve; the learner checked the vowel marks.
```

Pictures go in the commit of their group, and so do the photos of the word tables. Keep every photo the learner supplied as a file in `book-pages/` or `book-texts/`. When a photo was only pasted into the chat and is not a file, ask the learner for the file; when they cannot give it, go on without it and say so in the report. No agent attribution, no `Co-Authored-By`, no session links. Do not push: the learner pushes themselves, and nothing goes to `main` from here.

### 8. Report

Two or three lines: what was added (the text yes or no, counts per type), which words have no picture, which words are not in the text, what you did not check, and that nothing is pushed.

## Speaking with a microphone

The learner may answer by voice. A spoken "ja", "goed" or "akkoord" is a go. Vowel marks cannot be checked by ear in a transcript: when the learner checks a transcription by voice, ask them to name the words that are wrong and how, and never take a transcript without vowel marks as a correction of the marks. Photos and the final check of the vowel marks still need the screen; say so when the learner seems to have no screen.

## Do not

- Do not delete or reorder existing words, groups or pictures.
- Do not add dependencies or documentation files.
- Do not change the other skills, except the order of the levels when a new level is added.
