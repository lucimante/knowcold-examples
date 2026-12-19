# Wikipedia's 10,000 vital articles

The introduction of each of about 10,000 articles that Wikipedia's editors list as vital: the 1,000 of the smaller example and about nine thousand more.

This folder holds 10,004 text files, one per article, built on 2026-12-19. It is an example collection
for [KnowCold](https://github.com/lucimante/knowcold), a local tool that searches your own documents
by meaning as well as by words. Point KnowCold at this folder to see what it does with a real
collection before you add your own.

## Try these searches

Each one finds its article by what it means: the words of the search are not the article's words.

- "a pretend capsule that still makes people feel better" finds [Placebo](Placebo.md)
- "giant upright rocks arranged in a field in the south of Britain" finds [Stonehenge](Stonehenge.md)
- "a tall seaside spire that sweeps a beam over the waves at night" finds [Lighthouse](Lighthouse.md)

## Where it comes from

Each article is on the list of [Wikipedia's vital articles](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles),
the articles Wikipedia's editors consider most important. The lists read on 2026-12-19:

- [Wikipedia:Vital articles/Level 4/People](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/People) (revision 1392405050)
- [Wikipedia:Vital articles/Level 4/History](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/History) (revision 1392022394)
- [Wikipedia:Vital articles/Level 4/Geography](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Geography) (revision 1391442209)
- [Wikipedia:Vital articles/Level 4/Arts](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Arts) (revision 1391442180)
- [Wikipedia:Vital articles/Level 4/Everyday life](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Everyday_life) (revision 1390424452)
- [Wikipedia:Vital articles/Level 4/Philosophy and religion](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Philosophy_and_religion) (revision 1392206411)
- [Wikipedia:Vital articles/Level 4/Society and social sciences](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Society_and_social_sciences) (revision 1388854824)
- [Wikipedia:Vital articles/Level 4/Biology and health sciences](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Biology_and_health_sciences) (revision 1392405399)
- [Wikipedia:Vital articles/Level 4/Physical sciences](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Physical_sciences) (revision 1390067974)
- [Wikipedia:Vital articles/Level 4/Mathematics](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Mathematics) (revision 1391846847)
- [Wikipedia:Vital articles/Level 4/Technology](https://en.wikipedia.org/wiki/Wikipedia:Vital_articles/Level_4/Technology) (revision 1392358133)

Each file has the article's introduction (the section before its first heading) as plain text,
the article's address, and the revision it was read at. `knowcold-example.json` describes the
folder; `revisions.tsv` lists the revision of every file.

## License and attribution

The text is from Wikipedia and its contributors, licensed under the Creative Commons
Attribution-ShareAlike 4.0 license (https://creativecommons.org/licenses/by-sa/4.0/). Each file says so and links to its article, and
to its page history, where its authors are listed. Plain text was made from each article, and only its
introduction was kept. If you share files from this folder, keep the credit and share them under the
same license. The full license text is in `LICENSE`.
