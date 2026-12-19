# Wikipedia's 1,000 vital articles

The introduction of each of about 1,000 articles that Wikipedia's editors list as the most vital: history, science, people, places, arts and everyday life.

This folder holds 999 text files, one per article, built on 2026-12-19. It is an example collection
for [KnowCold](https://github.com/lucimante/knowcold), a local tool that searches your own documents
by meaning as well as by words. Point KnowCold at this folder to see what it does with a real
collection before you add your own.

## Try these searches

Each one finds its article by what it means: the words of the search are not the article's words.

- "what makes a bun swell in the oven" finds [Bread](Bread.md)
- "a safe injection that teaches the body to fend off a germ" finds [Vaccine](Vaccine.md)
- "digging up ruins to see how people once lived" finds [Archaeology](Archaeology.md)

## Where it comes from

Each article is on the list of [Wikipedia's vital articles](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles),
the articles Wikipedia's editors consider most important. The lists read on 2026-12-19:

- [Wikipedia:Vital articles/Level 3](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_3) (revision 1392358036)

Each file has the article's introduction (the section before its first heading) as plain text,
the article's address, and the revision it was read at. `knowcold-example.json` describes the
folder; `revisions.tsv` lists the revision of every file.

## License and attribution

The text is from Wikipedia and its contributors, licensed under the Creative Commons
Attribution-ShareAlike 4.0 license (https://creativecommons.org/licenses/by-sa/4.0/). Each file says so and links to its article, and
to its page history, where its authors are listed. Plain text was made from each article, and only its
introduction was kept. If you share files from this folder, keep the credit and share them under the
same license. The full license text is in `LICENSE`.
