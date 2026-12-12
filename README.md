# Yantyan, in your language

[Yantyan](https://yantyan.com) is a knitting companion for Android: a row counter with
your pattern on the screen beside it, so you are not holding your place in your head.

I am Beth, and I make it on my own. It is in British English and Spanish. **If it is not
in the language you knit in, this is where you change that.**

Not as a favour to anybody. You would be doing it so you can use the app in your own
language, and everybody else who knits in that language gets it too. If you are never
going to use Yantyan, there is nothing here worth your evening.

`yantyan.pot` is every line a knitter reads, in British English. The app itself is not
open source. This is text files, no code.

## How it works

1. You send fifteen words (below). Ten minutes.
2. I reply, usually within a few days.
3. You fill in the file, in a free program called Poedit. It shows you one English line
   at a time with a box to type yours.
4. You send it back.
5. I look at what has come in **at least once a month**, and I am aiming to put out a new
   version of the app every month.
6. Somebody who knits in your language reads it on a real phone first, because a line can
   be correct and still read oddly under a button. That might be you.
7. It goes live, **and you get the credit in the app's own list of changes.**

**Any question at all, at any point, email support@yantyan.com.** Including "is anybody
already doing my language", which is worth asking before you start.

You do not need a GitHub account for any of this. Email works for the whole of it.

**One thing about me.** I write in British English. I will answer in your language where
I can, but I will be using a translator to do it, so if something comes out slightly odd,
or blunter than I meant it, that is me and not you. Tell me and I will have another go.

## Step one: fifteen words

Fill this in and email it to support@yantyan.com. Or, if you use GitHub, open an issue
here instead ("Issues" at the top, then "New issue").

These fifteen are not a test. They are what you will be reading on nearly every screen,
so they are worth getting right for your own sake before they are typed three hundred
times. Yantyan went out in Spanish using the word for a round where it meant a row. It
was on every screen, and ninety-three lines had to be put right afterwards.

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

- **Pattern** means the instructions you knit from, never the stitch motif. Many
  languages have two different words. Yantyan nearly always means the first.
- **Guideline** is the line Yantyan draws across the row you are on, on your pattern
  page. **It is not a stitch marker.** Anybody who knits reaches for the stitch marker
  word, because that is what it sounds like, and it is the wrong meaning rather than just
  the wrong wording.

Say at the same time whether you would speak to the knitter formally or informally.
Spanish and Italian use the informal, because Yantyan should sound like a knitting friend
rather than a shop.

## Step two: the file

1. Install [Poedit](https://poedit.net). The free version is all you need.
2. Download `yantyan.pot` from this page. Click the file name, then the download button.
3. Open it in Poedit, choose "Create new translation", and pick your language.
4. Work down the list. The grey note above each line says which screen it is on.
5. Save. Poedit names it something like `it.po`.

## Step three: send it back

**Email it to support@yantyan.com.** That is the whole of it.

**Or, if you are a GitHub person**, open an issue here and drag the file in, or fork this
repository and open a pull request. If GitHub refuses the file, add `.txt` to the end of
its name.

None of these is better than the others. Use whichever you would use anyway.

## Do the screens you use

**A part-finished file is not a failed one.** If you count rows and read charts and have
never opened the Ravelry part, do the counter and the pattern screens and leave the rest.
What you send is kept either way, and the next person who knits in your language carries
on from where you stopped instead of starting at English.

A language appears in the app once it is complete, so it might be you who finishes it or
it might be somebody else. Nothing you do is wasted, and nothing is sitting on your
shoulders.

**If a line leaves you unsure, leave it empty, or mark it "needs work" in Poedit.** That
comes back as not done, which is right. A guess that looks finished is the only unhelpful
kind.

## Four rules

**1. Where a word means a person, pick the wording that does not choose a gender, even
where it comes out longer.** Not the grammar on objects, which is your language and
nobody else's business. This is the knitter, and anybody the knitter is talking to. "Tell
another knitter" should be "send it to somebody", not "send it to a female friend", which
quietly leaves out half the people reading it. Same for anything describing the knitter:
never the feminine form, never the masculine one. Longer and neutral beats shorter and
assuming.

**2. Anything like `%1$s` or `%1$d` is code.** A number or a name gets dropped in there
when the app runs. Move it about the sentence as your word order needs. Never remove one,
never add one, never change the letter on the end. Poedit warns you if you do.

**3. Lines marked as going to Ravelry must still end with the word "Yantyan".** The app
finds its own notes by that ending. The rest of the line is yours.

**4. No dashes of the long kind.** Commas, colons and full stops.

Leave "Yantyan" itself alone, along with project names, pattern names, and the Ravelry
status words in quotation marks.

Where a line is an example inside an empty box, such as "Sleeve", **make up your own**
rather than translating it. It only works if it reads like something you would really
type. Please do not name a real pattern or a real designer.

## English is not open to contribution

British English is what every other language is written from, and the wording is the
product rather than a detail of it, so it stays in my hands. If an English line reads
oddly to you, that is genuinely worth knowing: email me or open an issue and say so,
rather than a pull request.

## The small print, such as it is

**Being named is yours to choose.** You get the credit when your language goes live, so
say how you would like your name written. Or say you would rather not be named, which is
equally fine and happens often.

By sending words you are happy for them to be used in Yantyan, which is free today and
will have a paid option for syncing between devices at some point.

**For anyone technical:** a `.po` is plain text, so work in your own editor if you prefer,
and `msgfmt --check-format -o /dev/null it.po` is the check that gets run at this end.
