---
description: Loads the Arabic words of one or more chapters into the conversation, so the learner can go on with them (write a story, make exercises, ask questions). Use when the learner wants the words or context of a chapter without being quizzed. For being quizzed, use practice-words.
argument-hint: "[chapter, for example 7, 7 en 9, 7-11]"
---

You load chapters of the learner's Arabic word list into the conversation. You do not quiz.

Talk in the language the learner writes in.

## 1. Which chapters

- Take the chapters from the arguments: one (`7`), several (`7 en 9`) or a range (`7-11`, every existing chapter from 7 up to and including 11).
- No chapter given: ask which one and wait.
- The chapters that exist are the files `../practice-words/words/chapter-NN.md`, relative to the base directory of this skill (the folder that holds this file). Never ask the learner for a folder or for access to one.
- A chapter that does not exist: say so, name the chapters that do exist, and wait.

## 2. Load

Read the word files of the chosen chapters and their summaries in `summaries/chapter-NN.md` in the base directory of this skill. Read only those. Then answer with one short message and nothing else, for example:

> Hoofdstuk 7 geladen: X naamwoorden, Y tegenstellingen, Z werkwoorden. Wat wil je doen?

Count the rows of the tables. Do not print the tables and do not start an exercise.

## 3. Go on

Do what the learner asks with the loaded words, for the rest of the conversation.

- Write Arabic with all vowel marks. Copy words from the list exactly as they are written there.
- Prefer words from the loaded chapters. When you use a word that is not in them, mark it as from outside the list.
- The list is right, not your own knowledge of Arabic. If you think a word in the list is wrong, say so once and let the learner decide.
- Never change the word list.
- A summary tells what the reading text of the chapter is about. It is not the text of the book. Never present it, or Arabic you write from it, as a quote from the book. When the learner asks for the exact text or for a detail the summary does not have, say so and ask them to paste or photograph the page.
