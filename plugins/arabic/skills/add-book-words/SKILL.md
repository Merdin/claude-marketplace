---
description: Adds new words from photos of the book to the stored word list of a level, as Markdown: nouns with plurals, pairs of opposites and verbs with their forms, example sentences, translations and pictures. Use when the learner sends photos of a book page or word table (for example "group 5.1", "new verbs", "new opposites"), starts a new level, or asks to add a chapter, group or words to the list.
---

You add words from photos of the book to the word list that comes with this plugin. The learner gives you the keyboard for the word files, the pictures and the commits. Nothing else changes.

Talk in the language the learner writes in. Ask one question at a time; number them when several.

## Where everything lives

Paths are relative to the base directory of this skill (the folder that holds this file), inside the plugin. One folder per level:

- `../../levels/<level>/words/chapter-NN.md`: the words of a chapter, `NN` with two digits.
- `../../levels/<level>/pictures/`: pictures. Drawings cut from the book go in `book/`, as `../pictures/book/<name>.jpg` in the tables. Supplied SVG drawings go in the `pictures/` folder itself.
- `../../levels/<level>/texts/chapter-NN.md`: the reading text of a chapter (see step 6).

Level folders are `tamhidi` and `level-1`, in that order. The first words of a new level create its folder.

## The format of a chapter file

Copy the layout of an existing chapter, for example `../../levels/tamhidi/words/chapter-07.md`, and read it before you write. In short:

- `# Chapter N`, then up to three sections, each a table: `## Nouns`, `## Opposites`, `## Verbs`. A chapter has at most one table of each. Group 5.1 and 5.2 of the book go into the same `## Nouns` table of chapter 5, in the order of the book.
- **Nouns**: `Singular | Plural | nl | en | bs | fr | ru | nb | sv | Picture`. The language columns hold the translation of the singular, then ` / `, then the translation of the plural. Two plurals are separated by ` / `. A noun can have no plural (empty cell).
- **Opposites**: `Word | Opposite | <languages> | Pictures`. The language columns hold the translation of the first word, then ` ↔ `, then the translation of the opposite. The pictures of both words stand in one cell. Some pairs are verbs.
- **Verbs**: `Madi | Mudari | Amr | Masdar | <languages> | Picture`. The amr holds the form for a man and for a woman separated by ` / `.
- Below the verbs: `### Example sentences`, a table `Madi | Sentence | Source | <languages>`. The source is `chapter N, page P` or empty for an own sentence.
- Keep the order of the book. Where a page has two tables, the right one comes first.
- Copy the vowel marks exactly as printed. Leave out pencil notes of the learner, except a plural that only exists as a pencil note, when the learner says so.
- A word that is already in the list is reused, not added twice: search the files of the level before you add (`grep`).

## Steps

### 1. Intake (ask before you write anything)

Look at the photos first and work out what each one is. Never ask whether it is nouns, verbs, opposites or a text:

- Table headed الكلمة / جمعها: nouns. Headed الكلمة / ضدها: opposites. Headed الماضي / المضارع / الأمر / المصدر: verbs. One photo can hold two tables.
- Running text with no table: a reading text. It gets no word rows. It is used for the example sentences of the verbs (step 5), and stored only when the learner asks (step 6).
- Chapter and group: read the group number (for example 5.1) from the page. Ask only when the photo does not show it or it is ambiguous.

Then ask only what the photos do not answer:

1. Which level are these words in? If it is a new level, what is its folder name?
2. Where are the drawings (a folder, or inside the photos themselves)? Which words have no picture?
3. Which branch do we work on? Suggest a name (`feat/words-chapter-5`) and ask whether it is new or existing. Never work on `main`, `master`, `development` or `testing`.

Check `git status`: if the tree holds changes that are not part of this task, ask before staging them.

### 2. Transcribe and let the learner check

Read the photos and show the transcription as a table per group: Arabic with all vowel marks, in book order, and the picture you will use for every row. Reading vowel marks from a photo is error-prone: mark every word you are unsure of and ask. Wait for the learner's go before you write the files.

### 3. Pictures

- Cut each drawing out of the photographed page and save it as JPEG, about 240 px wide, a few tens of KB, with an English kebab-case name (`open.jpg`, `take-off-clothes.jpg`). `sips` can crop and convert.
- Check `ls ../../levels/<level>/pictures/book` first: never reuse a file name for different content.
- The same drawing for a verb and its opposite, or for two words, points at one file. Where two words show different drawings under one name, give each its own, more specific name.
- Supplied SVG drawings: check them for `<script`, `on…=` attributes and external references before you copy them.
- A word without a drawing gets an empty cell. Give the learner the list of words without a picture. Never invent a picture.

### 4. Translations (draft, then approval)

Every noun, pair and verb needs a translation in all seven columns (nl, en, bs, fr, ru, nb, sv). Write a proposal table and let the learner approve or change it before it goes in a file. The learner is the content editor: you do not settle open points yourself.

### 5. Example sentences for the verbs (draft, then approval)

Every verb needs one example sentence with its translations and source:

- the madi in the third person, all vowel marks, verb first, short (verb, subject and one more part);
- taken from the reading text of the chapter when it has the verb; otherwise written like that text; otherwise a simple own sentence with words of the chapter, with an empty source.

Add it to the proposal of step 4. The learner approves before you write.

### 6. Reading text (only when the learner asks)

When the learner asks to store the reading text, write it to `texts/chapter-NN.md`: `# Chapter N: reading text (book pages P-Q)`, then the text as printed, one paragraph or one speaker turn per paragraph, with all vowel marks, and without pencil notes. Mark unsure places and ask about them.

### 7. Write and verify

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

Also check that each table row has as many cells as its header. For a new level, add it to the order of the levels in the skills `practice-words` and `get-context` ("The levels follow each other in this order") and in this file. Say what you checked and what you did not.

### 8. Commit (never push)

One commit per group, staging only the files of that group. The plugin has no tests, so the checks of step 7 are the verification:

```
feat(arabic): add the nouns of group 5.1 of tamhidi

Context: The learner supplied the photos of group 5.1.
Solution: Add the nouns to chapter 5 of tamhidi and their pictures.
Alternatives: None.
Verification: All picture links of the level resolve; the learner checked the vowel marks.
```

Pictures and kept book photos go in the commit of their group. Reading texts go in their own commit. No agent attribution, no `Co-Authored-By`, no session links. Do not push: the learner pushes themselves, and nothing goes to `main` from here.

### 9. Report

Two or three lines: what was added (counts per type), which words have no picture, what you did not check, and that nothing is pushed.

## Do not

- Do not delete or reorder existing words, groups or pictures.
- Do not add dependencies or documentation files.
- Do not change the other skills, except the order of the levels when a new level is added.
