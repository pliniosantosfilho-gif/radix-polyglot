# The Radix Polyglot

A way of reading an ancient poem from its roots. Every line is kept in its own language and then opened, zone by zone, until a reader with no Greek or Latin can see how the modern line was made, and question it.

Directed by Plínio Bezerra dos Santos Filho, Ph.D., and made with Claude (Anthropic) at Candi Press. So far it has carried the *Odyssey*, the *Iliad* and the *Aeneid*, in English and in Portuguese.

[One line, opened](#one-line-opened) · [The sample](#the-sample) · [How the research is done](#how-the-research-is-done) · [Who does what](#who-does-what) · [Limits](#limits) · [The books](#the-books)

## One line, opened

The first line of the *Odyssey*:

| Zone | Odyssey 1.1 |
|:--|:--|
| The source | ἄνδρα μοι ἔννεπε, μοῦσα, πολύτροπον, ὃς μάλα πολλὰ |
| Its sound | *ándra moi énnepe, moûsa, polýtropon, hòs mála pollà* |
| The gloss, in the Greek order | man·to-me·tell!·O-Muse·of-many-turns·who·very·many |
| The roots | ἀνήρ · ἐγώ · ἐννέπω · Μοῦσα · πολύς+τρόπος · ὅς · μάλα · πολύς |
| The modern line | Tell me, O Muse, of the man of many turns, who very greatly |

Below the opened lines, each page gives two more things. The *lectio continua* runs the modern lines together, so that the page can simply be read. The *scholia* are short notes on the harder words, like this one on πολύτροπον: “of many turns”: both much-wandered and much-devising; Dindorf’s scholia weigh which governs.

<img src="images/odyssey-book-1-opening-page.jpg" width="620" alt="The page of the Odyssey, Volume I, where Book I opens: the argument, eleven Greek lines opened in five zones in two columns, the lectio continua and the scholia">

The *Aeneid* follows the same plan. There the second zone is the Latin line scanned, with long vowels marked and elisions tied: [see the page](images/aeneid-book-1-opening-page.jpg).

## The sample

- *Odyssey* 1.1–10: [to read](samples/odyssey_1_1-10.md) · [JSON](samples/odyssey_1_1-10.json) · [CSV](samples/odyssey_1_1-10.csv)
- *Aeneid* 1.1–7: [to read](samples/aeneid_1_1-7.md) · [JSON](samples/aeneid_1_1-7.json) · [CSV](samples/aeneid_1_1-7.csv)

The files are cut from the same data the books are printed from, unchanged.

## How the research is done

1. A text of record. Each poem begins from one printed edition in the public domain: Murray (1919) for the *Odyssey*, Monro and Allen (1920) for the *Iliad*, Greenough (1900) for the *Aeneid*. A verse that the edition does not print keeps its number and an empty place, as at *Odyssey* 16.101. No line is invented to fill it.
2. The witnesses. The *Iliad* was read against Venetus A, the tenth-century manuscript in Venice, through the transcription of the Homer Multitext project. The *Aeneid* was read against the editions of Hirtzel, Fairclough, Conington and, for Books I to VI, Page.
3. The variant register. A computer finds every difference. Then the differences are sorted: accents, spelling habits and scanning noise are set aside, and what changes a word or a form is recorded, line by line.
4. Choosing a reading. The rule is fixed before the work starts. In the *Iliad* the Oxford reading is printed and the manuscript’s is recorded. In the *Aeneid*, two witnesses that stand together against Greenough prevail; where they divide, Greenough stays.
5. Opening the line. Sound, gloss, roots and modern line are drafted from the source, then checked in a second pass against the lexicons and grammars. Each scanned verse of the *Aeneid* also has to pass a metrical test.
6. Cold critics. Readers who did not make the pages, fresh sessions of Claude with only the pages and the source, are asked to find what is wrong and to quote it exactly. A finding is checked at the source before anything changes.
7. The source adjudicates. When a draft, a critic and a dictionary disagree, the line itself decides. What stays uncertain is marked as uncertain in the working files.

A few entries from the registers:

| Place | Text of record | Witness | What was done |
|:--|:--|:--|:--|
| *Iliad* 1.350 | ἀπείρονα πόντον, the boundless sea | Venetus A: οἴνοπα πόντον, the wine-dark sea | Text of record printed, variant recorded |
| *Iliad* 1.265 | the verse naming Theseus | not in the transcription of Venetus A | Verse printed, absence recorded |
| *Aeneid* 1.668 | iniquae | Hirtzel, Fairclough, Conington: acerbae | acerbae printed |
| *Aeneid* 1.670 | Hunc | Hirtzel, Conington: Nunc; Fairclough: Hunc | A tie, so Hunc stays |

## Who does what

The director chooses the texts and the witnesses, sets the rules, rules on the readings, edits, and approves the pages that go to print. He answers for the book.

Claude collates, drafts the zones, the modern lines and the notes, and runs the checks, under those rules. In the *Iliad* and the *Aeneid* the translation is Claude’s, with direction, editing and notes by Plínio Bezerra dos Santos Filho, Ph.D.

## Limits

- We have not handled the manuscripts. They speak here through printed editions and, for Venetus A, through a transcription. The verses found absent there still wait for a look at the folio itself.
- The *Odyssey* follows Murray’s text. We did not collate it against a manuscript.
- In the opening lines of the *Odyssey*, the gloss and the roots pass over some small words, such as δέ and γε.
- The sounded line shows the letters and accents. It is not a reconstruction of ancient speech.
- An AI can be wrong with confidence, and a careful reader can miss it. If you find an error, please open an [issue](https://github.com/pliniosantosfilho-gif/radix-polyglot/issues) with the line and your source.

## The books

English:

- *The Odyssey · Vol. I*: [Amazon](https://www.amazon.com/dp/B0HHJD3T6Q) · [Uiclap](https://loja.uiclap.com/titulo/ua199116/)
- *The Odyssey · Vol. II*: [Amazon](https://www.amazon.com/dp/B0HHJGZ3GC) · [Uiclap](https://loja.uiclap.com/titulo/ua199122/)
- *The Odyssey · Pocket*: [Amazon](https://www.amazon.com/dp/B0HHNB2TVJ) · [Uiclap](https://loja.uiclap.com/titulo/ua199380/)
- *The Iliad · Vol. I*: [Amazon](https://www.amazon.com/dp/B0HNDW1KP6) · [Uiclap](https://loja.uiclap.com/titulo/ua213445/)
- *The Iliad · Vol. II*: [Amazon](https://www.amazon.com/dp/B0HN9BFXCB) · [Uiclap](https://loja.uiclap.com/titulo/ua213447/)
- *The Iliad · Pocket*: [Amazon](https://www.amazon.com/dp/B0HNFLXVKL) · [Uiclap](https://loja.uiclap.com/titulo/ua213790/)
- *The Aeneid · Vol. I*: [Amazon](https://www.amazon.com/dp/B0HPG4WTF4) · [Uiclap](https://loja.uiclap.com/titulo/ua218547/)
- *The Aeneid · Vol. II*: [Amazon](https://www.amazon.com/dp/B0HPD3MTZ2) · [Uiclap](https://loja.uiclap.com/titulo/ua218550/)
- *The Aeneid · Pocket*: [Amazon](https://www.amazon.com/dp/B0HRVTQ7FR) · [Uiclap](https://loja.uiclap.com/titulo/ua218555/)

Portuguese:

- *A Odisseia · Vol. I*: [Uiclap](https://loja.uiclap.com/titulo/ua199126/)
- *A Odisseia · Vol. II*: [Uiclap](https://loja.uiclap.com/titulo/ua199133/)
- *A Odisseia · Bolso*: [Uiclap](https://loja.uiclap.com/titulo/ua199386/)
- *A Ilíada · Vol. I*: [Uiclap](https://loja.uiclap.com/titulo/ua213785/)
- *A Ilíada · Vol. II*: [Uiclap](https://loja.uiclap.com/titulo/ua213788/)
- *A Ilíada · Bolso*: [Uiclap](https://loja.uiclap.com/titulo/ua218558/)
- *A Eneida · Vol. I*: [Uiclap](https://loja.uiclap.com/titulo/ua221306/)
- *A Eneida · Vol. II*: [Uiclap](https://loja.uiclap.com/titulo/ua221308/)
- *A Eneida · Bolso*: [Uiclap](https://loja.uiclap.com/titulo/ua226716/)

All the books, with their covers: [the Candi Press catalogue](https://github.com/pliniosantosfilho-gif/catalogue). Use of the sample: [NOTICE.md](NOTICE.md). [Back to the profile](https://github.com/pliniosantosfilho-gif).
