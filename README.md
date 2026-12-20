# KnowCold examples

Example document collections for [KnowCold](https://github.com/lucimante/knowcold), a local tool that
searches your own documents by meaning as well as by words. Each folder is a ready-made collection you
can index to see how KnowCold works before you add your own documents.

| Folder | Files | What it is |
| --- | --- | --- |
| [larkfield-bike-share](larkfield-bike-share) | 14 | Made-up documents of an invented company, in every kind KnowCold reads: PDF, Word, Excel, PowerPoint, web page and text. The example that comes with KnowCold: it indexes in a few seconds. Free to use for anything (CC0). |
| [wikipedia-vital-1000](wikipedia-vital-1000) | 999 | The introduction of each article on Wikipedia's list of 1,000 vital articles. It indexes in under half a minute. |
| [wikipedia-vital-10000](wikipedia-vital-10000) | 10,004 | The same for Wikipedia's list of 10,000 vital articles (the 1,000 among them). A bigger example; indexing takes a few minutes. |

Each Wikipedia folder has one Markdown file per article, a `README.md` with three searches to try, a
`knowcold-example.json` that describes the folder for programs, a `revisions.tsv` that lists the
Wikipedia revision each file was read at, and a copy of the license. Larkfield Bike Share has its 14
documents, a `README.md`, a `knowcold-example.json` and its `LICENSE`. Wikipedia's lists are at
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

## Downloads

Each folder is also one file of the release, which is what the KnowCold app downloads:
`https://github.com/lucimante/knowcold-examples/releases/download/v2/<folder>.tar.gz`, and
`examples.json` beside them lists the examples with their sizes, reading times and suggested searches.
`catalog.json` here is what the app shows of each example; the release is built from it and the folders.

## License and attribution

Larkfield Bike Share is made up and dedicated to the public domain under CC0 1.0 (its `LICENSE`).

All the text of the Wikipedia folders is from Wikipedia and its contributors, licensed under the Creative Commons
Attribution-ShareAlike 4.0 license (<https://creativecommons.org/licenses/by-sa/4.0/>). Each file names its
article, links to it and says so. Only the introduction of each article is kept, as plain text. If you share
files from those folders, keep that credit and share them under the same license. The license text is in
`LICENSE`. KnowCold is not affiliated with Wikipedia or the Wikimedia Foundation.
