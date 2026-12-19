# KnowCold examples

Example document collections for [KnowCold](https://github.com/lucimante/knowcold), a local tool that
searches your own documents by meaning as well as by words. Each folder is a ready-made collection you
can index to see how KnowCold works before you add your own documents.

| Folder | Articles | What it is |
| --- | --- | --- |
| [wikipedia-vital-1000](wikipedia-vital-1000) | about 1,000 | The introduction of each article on Wikipedia's list of 1,000 vital articles. The first-run example: it indexes in under half a minute. |
| [wikipedia-vital-10000](wikipedia-vital-10000) | about 10,000 | The same for Wikipedia's list of 10,000 vital articles. A bigger example; indexing takes several minutes. |

Each folder has one Markdown file per article, a `README.md` with three searches to try, a
`knowcold-example.json` that describes the folder for programs, a `revisions.tsv` that lists the
Wikipedia revision each file was read at, and a copy of the license. Wikipedia's lists are at
<https://en.wikipedia.org/wiki/Wikipedia:Vital_articles>.

## Using a folder

```bash
knowcold init my-index
cd my-index
knowcold meaning --setup
knowcold add /path/to/knowcold-examples/wikipedia-vital-1000 --link --exclude README.md
knowcold index
knowcold search "what makes a bun swell in the oven"
```

Search by meaning needs KnowCold's `meaning` add-on, set up once with `knowcold meaning --setup`.

## License and attribution

All the text is from Wikipedia and its contributors, licensed under the Creative Commons
Attribution-ShareAlike 4.0 license (<https://creativecommons.org/licenses/by-sa/4.0/>). Each file names its
article, links to it and says so. Only the introduction of each article is kept, as plain text. If you share
files from this repository, keep that credit and share them under the same license. The license text is in
`LICENSE`. KnowCold is not affiliated with Wikipedia or the Wikimedia Foundation.
