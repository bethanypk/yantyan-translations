# Yantyan: the words

This holds the text of [Yantyan](https://yantyan.com), a knitting companion for Android,
in a format translators can work with. If you would like Yantyan in your language, this
is the place.

`yantyan.pot` is the template: every line a knitter reads, in British English, with a
note above each one saying which screen it appears on.

**The app itself is not open source.** This repository is text files. There is no code in
here.

## If you would like to translate it

**Start by sending fifteen words, before you translate anything.** Open an issue with
this table filled in. It takes ten minutes and it is the part that matters most: a
knitting app lives or dies on its craft vocabulary, and one wrong word lands in hundreds
of places at once. Yantyan shipped in Spanish with the word for a round where it meant a
row, on every screen, and ninety-three lines had to be corrected.

| English | Your language |
|---|---|
| row | |
| cast on | |
| cast off | |
| stitch | |
| needle | |
| work, worked (as in "work a row") | |
| repeat | |
| pass (one time through a repeat) | |
| pattern (the written instructions, not the stitch motif) | |
| chart (the printed grid of squares) | |
| guideline (see below) | |
| frame | |
| reminder | |
| project | |
| "on the needles" | |

Two of those catch people out.

- **Pattern** means the instructions you knit from, never the stitch motif. Several
  languages split those into two different words, and Yantyan nearly always means the
  first.
- **Guideline** is the line Yantyan draws across the row you are on, on your pattern
  page. **It is not a stitch marker.** Every translator who meets this word reaches for
  the stitch marker word, because that is what it sounds like in knitting, and that is
  the wrong meaning rather than merely the wrong register.

Say at the same time whether you would speak to the knitter formally or informally.
Italian and Spanish use the informal, because Yantyan sounds like a knitting friend
rather than a shop.

## Then the translating

1. Install [Poedit](https://poedit.net). The free version is enough.
2. Open `yantyan.pot`, choose "Create new translation", and pick your language.
3. Save it as `<language code>.po`, so `it.po` for Italian, and open a pull request with
   it. Or attach it to an issue, whichever suits you.

A `.po` file is plain text, so work in Poedit or in your own editor. If you want to check
it yourself before sending it, `msgfmt --check-format -o /dev/null it.po` is what gets
run at this end.

## Five rules

- **Where a word stands for a person, pick the wording that does not choose a gender,
  even where it comes out longer.** Not the grammar on objects, which is your language
  and nobody else's business. This is about the knitter, and anybody the knitter is
  talking to. "Tell another knitter" should be "send it to somebody", not "send it to a
  female friend", which quietly leaves out half the people reading it. The same goes for
  anything describing the knitter: never the feminine form, never the masculine one.
  Longer and neutral beats shorter and assuming.
- **Anything like `%1$s` or `%1$d` is code.** A number or a name is dropped in there when
  the app runs. Move it about in the sentence as your word order needs, but never remove
  one, never add one, and never change the letter on the end.
- **Lines marked as going to Ravelry must still end with the word "Yantyan".** The app
  finds its own notes by that ending. Reword the rest however reads best.
- **Leave "Yantyan" alone**, along with project names, pattern names, and the Ravelry
  status words in quotation marks.
- **No dashes of the long kind.** Commas, colons and full stops.

Where a line is an example inside an empty box, such as "Sleeve", **invent your own**
rather than translating it. It only does its job if it reads like something a knitter of
your language would really type. Please do not name a real pattern or a real designer.

**If you are unsure about a line, leave it empty or mark it "needs work" in Poedit and
add a note.** That comes back as not done, which is exactly right. A guess that looks
finished is the only thing that costs anybody anything.

## English is not open to contribution

British English is the source every other language is written from, and the wording is
the product rather than a detail of it, so it stays in one pair of hands. If an English
line reads oddly to you, that is genuinely worth knowing: open an issue and say so,
rather than a pull request.

## How a language reaches the app

Every language is read and approved by Beth, who makes Yantyan, and she is the one who
publishes it. Before that, a knitter who speaks the language reads it on a real phone,
because a translation can be correct line by line and still read strangely in place. So
there is no date to promise. A part-finished pass is still worth having.

**Being named is yours to ask for.** Say so in your pull request or issue, with your name
written the way you want it, and it goes in the app's own list of changes. Plenty of
people would rather the app just worked and their name stayed out of it, which is equally
fine, so it is never assumed either way.

By offering a translation you are happy for it to be used in Yantyan, which is free today
and will have a paid option for syncing between devices at some point.
