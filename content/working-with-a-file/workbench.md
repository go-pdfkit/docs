---
title: "The browser workbench"
weight: 70
---

[`playground`](https://github.com/go-pdfkit/playground) is a PDF workbench that
runs in a browser tab and nowhere else, at
<https://go-pdfkit.github.io/playground/>.

Open a file, turn its pages, rotate one, drop one, lay it out two to a sheet,
write across it, strip what runs rather than shows, save it back out — and
none of it leaves the machine, because **there is nowhere for it to go**. The
whole tool is one wasm binary the browser downloads once and a service worker
then keeps, so the second visit works with the network off and so does the
first, once loaded.

```sh
GOOS=js GOARCH=wasm go build -o web/main.wasm .
```

then serve `web/` over HTTP.

## What you can open

A PDF, of course. Also, because somebody who hands a file to a PDF workbench
wants a PDF of it:

- **a picture** — PNG, JPEG, GIF, WebP, TIFF, BMP, and the less common ICO,
  ICNS, PNM, QOI, JPEG 2000 and JBIG2. It becomes one page the size of the
  picture.
- **a drawing** — an SVG. It goes on the page **as paths**, so it stays sharp at
  any size and prints at any size. If the drawing uses a gradient, a clip path
  or an embedded photograph, those cannot be turned into path operators, so the
  page is a *picture* of the drawing instead — and the workbench says which of
  the two you got, because only the first keeps its sharpness.
- **a comic archive** — a `.cbz`, or any zip of pictures. Each picture becomes a
  page, in the order their **names** put them, so page 10 follows page 2 rather
  than page 1.

A `.docx` and an `.odt` are zips too. Opening one says what was found —
*"no pictures in the archive"* — rather than guessing; those formats convert
through `doc2pdf` rather than here.

Whatever you opened, the document is a PDF from that point on: every verb on the
ribbon works on it and Save hands back a PDF. A file called `book.cbz` opens as
`book.pdf`.

The **second** file may be any of these too. **Add a file after this one**, **Lay
another file over these** and **Mix another file in** take a picture, a drawing
or an archive exactly as Open does — so a scan goes after a document, a
signature lays over a page, and a photographed back page interleaves with the
front ones.

## The ribbon carries the verbs; the panel carries what they are told

The commands are a ribbon of twelve tabs — **Home**, **Pages**, **Sheet**,
**Marks**, **Stamp**, **File**, **Contents**, **Redraw**, **Protect**, **Read**, **Mark
up**, **Hand over**. Home holds the document itself: Open, Save, Rotate,
Previous, Next, Delete, and Fill in for a document that carries a form.

**Marks** and **Stamp** are two halves of one subject, split because the Marks
panel ran out of room: Marks writes the same thing across every page by a rule —
a watermark, a page number, a Bates serial — and Stamp puts something where you
*choose*. That is the question the *Where it goes* chooser asks, and a picture
asks it too, so the picture is there with them. `{page}`, `{pages}` and `{n}`
are filled in for **any** stamp, not only for *Number them*, which is what makes
a stamp at *top centre* a header with a page number in it; *Head and foot them*
writes both at once, each from its own box, with an empty box writing nothing
there.

**Pages** holds **Arrange the pages**: every page as a grid of tiles where the
page was. Press one to pick it up, press the page it should go **in front of**,
and it goes there. The tile that is lit is the one being held, not the one being
read. Two presses rather than a drag, because a drag over a grid inside a scroll
view has to hit-test tiles against a moving viewport and decide what a press
that moved four pixels meant — and because what is held has to be visible
between the two, which a tile and a status line can say and a drag cannot.

The page picked up is also **the page the other verbs act on**, so turning or
deleting the page you can see in the grid is a press on the tile and a press on
the ribbon. Any change to the document puts down what was held: a number is not
a page, and deleting page 3 while holding page 5 would leave the next press
moving something nobody pointed at.

**The page menu opens over a tile**, too. A secondary press on one gives the
same short menu the reading carries — *Rotate*, *Delete*, *Insert a blank
page*, *Hand over this page*, *Show the page again* — and it acts on **the page
under the pointer**, not
over the page the reading happens to be showing. The grid always knew where its
tiles were; the menu now asks it before falling back to the reading, because a
tile *is* a page and pointing at one is the plainest way to say which.

⛔ **It goes to that page first, and its top row names it.** The verbs act on
the page being read, so a menu that opened without moving would sit over tile 7
and turn page 1. The greyed *Page 7* at the top is there for the opposite
mistake: a menu opened over the wrong tile has to be readable as such before
anything is pressed.

**Contents** is the table of contents a reader navigates by, which the rail down
the left has always shown and the ribbon could only ever drop. *Bookmark this
page* adds one entry to the tree already there — titled with the passage you
selected, if you selected one, and pointing at the page that passage is on.
*Bookmarks from a file* writes a whole tree from a text file: a title, a tab and
a page number a line, two spaces of indent per level, which is the file
`pdfops outline -from` takes, read by the library's own `ops.ParseOutline`
rather than by a second parser written here.

*Write a contents page* is the other kind of table of contents: the **printed**
one, a page at the front with a line for each bookmark, its page number at the
right and dots leading to it, built from the entries the rail is already
showing. The numbers account for the page it adds. It does not rewrite the
bookmarks — `ops` carries a document's own outline over and remaps each entry to
the page object it still points at, so the tree follows its pages across the
insertion, where writing it back from the workbench's own walk would lose the
entries that point nowhere and anything past the thousand it reads.

The last three are the ones worth telling apart. **Read** is where you look at
what a page says — read it, search it, copy it — and nothing on it changes the
document. **Mark up** is where you act on the words you selected: mark them,
draw on them, comment on them, alter them, or **make a fillable field for
them**. **Hand over** is where you ask for a copy of the document in some other
form.

*Make a field for this* turns a printed form into one somebody can fill in. A
blank form is a page of **questions** — *Surname*, *Date of birth* — so selecting
the question names the field and places it under those words in one gesture: a
box to type in, or a tick. The name is the words without their punctuation,
because a field's name travels outside the document, into exported data and into
whatever script fills the form. The placement is **checked** against the paper
rather than clamped onto it — under the words, or above them for a question on
the last line — and a tick is a square.

*Add files after this one* takes as many as you choose, in the order you chose
them, through a second file input carrying `multiple`. The one every other verb
shares stays single on purpose: they all want exactly one file, and a picker
allowing several would hand back a list the code took the first of in silence. A
file among them that cannot be read stops the merge and says which.

That one sentence decides where every control goes. *Turn them* is a verb and
sits on the ribbon; *a quarter / a half / three quarters* is what it is told
and sits in the panel beside the page. **A tab is a panel**: choosing *Marks*
opens the Marks settings beside the page, because a group of verbs and the
settings those verbs read are the same subject seen twice.

Beside the page rather than over it, because nearly every verb changes the
document and the document is drawn from what would be saved — typing a crop box
and watching the page come back cropped is the whole point.

### Comparing this document with an earlier version

**Compare with a file**, on the Read tab, asks for another version and reads
what changed between it and the one on the screen: pages added or dropped,
words, pictures and comments. It is a **reading**, like the text and the grids
— it replaces the picture of the page, and pressing the verb again puts the
page back.

⛔ **The direction is said out loud, in the report.** A comparison has two
documents in it, and a reader who has the order backwards reads every addition
as a deletion. The file chosen is the **earlier** version, the document open is
the later one, and the heading says *"the left page is draft1.pdf; the right
page is this document"* rather than leaving it to be worked out from the page
numbers.

⛔ **Any change to the document drops the report.** It names pages and
differences; after a page is dropped it names pages that are not there, while
looking exactly as authoritative as it did a second earlier.

What it compares is what **Save** would write — a form that has been filled in
is saved as the file it came from with the answers appended, and those are not
the same bytes as the rebuilt document.

### Turning by an angle that is not a quarter

**Turn them by an angle**, beside *Turn them*, takes the angles the cycle
button cannot say: any number of degrees, clockwise, added to whatever the page
already carries.

⛔ **The paper grows and nothing is cut off.** A page turned thirty degrees
comes back on a bigger sheet, because a sheet that stayed the same size would
have two corners of the page over its edge. The status line says so —
*"turned 1 by 30 degrees — the paper grew to hold the corners"* — since that is
the part nobody expects. It is the one difference from **straightening a
crooked scan**, which keeps the paper it was given: a fraction of a degree on a
page whose text sits well inside its margins costs nothing.

A quarter, a half or three quarters still go through the page's own `/Rotate`
and change nothing else about the file, so text that was selectable stays
selectable.

⛔ The two controls **share a row**, which is not a matter of taste: given a row
of its own the angle pushed the Pages panel forty-four pixels past the bottom
of its box, and a last control that can only be scrolled to is a control people
do not find. The workbench has a test that measures exactly that.

Every verb is one
[`toolkit.Action`](https://pkg.go.dev/github.com/go-widgets/toolkit#Action),
so a verb that cannot run greys on every surface showing it: the arrows at the
ends of a document, Delete on a document of one page, Fill in without a form,
everything with nothing open.

### What the file says about itself

The **File** tab both shows and writes the document information dictionary.
*Show what it says* puts every entry of it where the page was, with how big each
page is and whether the structure had to be rebuilt to read the file at all;
*Say so in the file* writes the six text entries the panel offers boxes for —
title, author, subject, keywords, creator, producer — and an empty box removes
that entry, which is the only way to clear one without dropping them all.

Two rules the panel keeps, both earned:

- a box is filled from the **uncut** value. The panel clips what it *shows* to
  120 runes and an ellipsis, and a box filled from that and written back would
  cut the file's own value down by way of displaying it. An entry too long for a
  box is shown instead, under a caption saying so, and written back exactly as
  it came.
- the two **dates** are shown as the file wrote them and cannot be typed. A PDF
  date is `D:YYYYMMDDHHmmSSOHH'mm` (ISO 32000-1, 7.9.4), nothing in this fleet
  parses one, and a box to type a date into is a box in which somebody writes
  something no PDF reader will show.

## Finding your way around

Down the left there is a rail you can widen by dragging its divider. It holds
two views of the same question — *where am I, and how do I get where I want* —
one above the other, with a divider of their own:

- the document's own **table of contents**, its `/Outlines` tree, each row
  indented by its depth and pressable to go to its page;
- the **minipages**, one numbered tile per page, each the shape of its own
  page, with the one you are reading marked.

A document that carries no outline gets **the links it carries** in the top
pane rather than nothing. Most documents carry no outline, so a contents view
offered only to the minority is one nobody finds — this one shipped that way
once and was reported missing by somebody running the build that added it.

The fallback was a list of pages first, and that was the wrong thing. A link is
structure the **author** wrote: *this phrase leads there*. A list of pages is
arithmetic over the document — the same list for every file of the same length,
telling a reader nothing they could not get by counting.

Each row says **the words the link sits on**, because that is the only name a
link has: a PDF link is a rectangle and a destination, and nothing in it is a
title. A link with no words under it — an image that is a link, a link over a
blank area of a scan — keeps its row and names where it goes instead.

A link that **leaves** the document is shown and not followed. Pressing it says
where it would go, at the bottom of the window. Nothing leaves this tab, and
that includes you.

Past a thousand links the last row says how many were left out, because a list
that stops without saying so misrepresents the document.

A list of pages is still what a document carrying neither an outline nor a link
gets. A document that labels its pages something other than their position —
`iv`, `A-2`, a plate number — says both, because the label is what its own index
refers to and the position is what every other control counts in.

**Widening the rail redraws the minipages at their new size.** Each tile is a
page put through the renderer at the rail's width, so they are re-made when you
let go of the divider rather than on every frame of the drag — dragging a rail
to a width you have not chosen yet should not render the whole document a dozen
times on the way there. Until you let go, the tiles are the pictures you had,
scaled into the new boxes.

For a release they never came back. Dropping the pictures so they could be made
*again* at the new width was only half the arrangement, and nothing performed
the other half: you were left with the pictures made for the old width,
stretched. A second defect sat under it — a repaint arriving in the middle of
the gesture rebuilt the band, and with it the divider you were holding, so the
drag stopped after one frame. Both were found by driving a real browser and
performing a real drag, which is now part of every check: the one thing that
could not be done from a test was the gesture the feature is made of.

## Selecting the words on a page, and marking them

### Finding a word, which is the same thing as selecting it

Type into **Find** on the Read tab and press it: the workbench turns to the
first page carrying the word or phrase and **lights it up as though you had
dragged across it**. **Find the next one** steps through the rest and starts
again after the last.

That is the useful part. Because a match *is* a selection, everything that works
on a selection works on what was found — copy it, highlight it, strike it out,
or redact it, without touching the mouse.

A phrase may run across several words on a line (*"first chapter"* finds it),
and the search ignores capitals. It does not match across a **line break**: one
selection covers one stretch of one line, so a phrase found across two lines
could not be lit or marked as the thing it claims to be.

### Selecting by hand

Drag across a page to select its text. **Copy the words** on the Read tab puts
it on the clipboard and Escape lets go; a press anywhere else — the scrollbar,
the rail, the panel, a form being filled in — keeps the press it always had.

With words selected, the same tab offers **Highlight**, **Underline**, **Strike
out** and **Squiggle under** — the wavy line that means *look at this again*,
which is what a reviewer draws under a sentence they are not striking out. Each
says how much it marked — *"highlighted 17 characters on 1 page"* — and lets the
selection go, because a mark lands in the file rather than on the screen, and a
verb that worked in silence is one you press twice.

All four are real text-markup annotations, so another reader's PDF viewer shows
them, their notes can be read, and any of them can be taken off again.

### Drawing on a passage

Three verbs on the Mark up tab draw in red over the words you selected:

- **Box them** — a rectangle round the passage, with a little paper between the
  border and the glyphs.
- **Ring them** — an ellipse round it, the way somebody circles a word on paper.
- **Point at them** — an arrow from the margin, stopping just short of the
  words. It comes from whichever side has room; if neither margin is wide
  enough, the workbench says how many points it needs rather than drawing a
  line through the passage, which would be a strike-out and has its own verb.

None of them is drawn *on* the words: a shape over the glyphs hides exactly what
it is drawing attention to. All three are annotations, so the page underneath is
untouched and each comes off again by dropping it.

### Saying something about a passage

A mark says *look here* about words somebody else wrote. To say something of
your own, type it into **Comment** and press one of:

- **Put a note on it** — a sticky note, the kind that shows as an icon and opens
  into a pop-up. It goes in the margin beside the passage, never on top of it,
  because the icon is opaque and would hide exactly the words it is about. If
  neither margin nor the space above the line has room for it, the workbench
  says so rather than covering them.
- **Write in the margin** — the comment itself, written beside the passage where
  a reader would pencil one, a little smaller than the text it comments on. A
  margin too narrow to read a comment in is refused, with its width, rather than
  filled with one word per line.

Both are signed with the **Author** from the File tab, and both leave the page
untouched: the comment is an annotation, so dropping it gives the paper back
exactly as it was.

A page is a **picture**, so none of this comes for free. The viewer shows
rasterised pages and nothing in it is text; the glyphs are read separately and
placed where they are drawn, from the same layout the pages are rendered from,
so the text cannot drift from the picture it sits on through a scroll, a zoom, a
page flip or a resize. Rendering the pages as vectors later would not change
that: a PDF renderer turns every glyph into an outline before it paints, so the
output holds paths and no text at all.

The selection is grouped **one run per word**. A PDF sets glyphs one at a time —
a real page measured here has 152 runs for four lines — so a reader who selected
a line and copied it once got `t h e f i r s t c h a p t e r`. A PDF never draws
a space either; it moves the pen. Where a word ends is therefore a judgement
about the gap to the next glyph, and a face that reports an unbelievable width
for its own space is distrusted.

A mark is an **annotation, not ink**. ISO 32000-1 §12.5.6.10: a text-markup
annotation carries `QuadPoints`, the corners of the quadrilaterals it covers, in
the page's own user space. The page's content stream is untouched, so the words
under a highlight stay selectable, searchable and extractable, and the mark can
be deleted again by anything that edits annotations. There is one quadrilateral
per run, so the mark has the same shape as what you saw lit rather than one box
drawn around it all — and one annotation per page, because no annotation can
span two of them.

That the mark lands where the highlight was is the one thing worth insisting on.
The rectangles written into the file are **the rectangles the selection paints**:
the toolkit returns them and drawing the highlight is a loop over that same
list. Deriving them twice — once to light the screen, once to write the file —
would mean two implementations of one rule, and the first time they disagreed
the saved document would be wrong while the screen looked right.

The count is characters rather than quadrilaterals for the same reason a reader
can check it. A quadrilateral is not something you can see, and how many there
are depends on how the file was produced: the page measured here would report
three for one line of text, and a page drawing that line in one go would report
one.

## Replacing the words

**Replace the words**, beside Redact, puts what you typed into **Replace with**
in place of the words you selected — and the rest of the line stays where it
was. A shorter replacement does not pull the following text left, and a longer
one does not push it right.

⛔ It replaces **one piece of text as the page drew it.** A PDF does not hold
words; it holds drawing operations, and a page is free to make each one a line,
a word or a single letter. Documents from a word processor usually draw a line
or a phrase at a time, and those replace cleanly. Documents from a typesetter
often place every letter separately, and there the workbench says so rather than
guessing:

> this page draws those words in 15 separate operations, and they can only be
> replaced one at a time: select one piece of the text, or redact the passage
> and write the replacement in the margin

It also says no, with the reason, when the words are inside a form shared with
other pages, when the font is one whose character codes cannot be worked
backwards, when the replacement uses a character the page's own font does not
have, and when it would change the number of spaces — in that last case the
line really would move, and silently.

⛔ **This is the one verb that changes what the document says.** A mark comes
off, a comment comes off, a redaction announces itself. This puts words in the
author's mouth, so the status line names both: *"replaced "Hello" with "Hi" on
page 1"*.

## Redacting a passage

{{< callout type="warning" >}}
**Known problem: text drawn turned, slanted, mirrored or stretched can stay in
the file even when Redact reports success.** Do not rely on it for sensitive
documents. It affects the library's `Redact`, which this workbench uses, in
every release from v0.28.0 on, including the current one, until this notice is
removed:
[go-pdfkit/ops issue #133](https://github.com/go-pdfkit/ops/issues/133).
{{< /callout >}}

**Redact**, on the same tab as the selection, takes the selected words **out of
the file**. It is the only verb there that destroys anything, and the only one a
saved document cannot be talked out of.

⛔ **It is not a black rectangle.** A rectangle drawn over a paragraph is the
standard data leak: the text stays in the page's content stream, so anyone can
copy it out from under the box, and a command-line reader prints it. So this
removes the operator that drew the text, and says which it did — *"removed 17
characters from 1 page — WARNING: rotated text can stay in the file (ops
#133)"*.

ISO 32000-1 §12.5.6.23 is explicit about the difference. A conforming reader
applying a redaction *"shall remove all traces of the specified content"*, and
*"clipping or image masks shall not be used to hide that data"*.

{{< callout type="warning" >}}
**If you redacted a document with a build before 8 November 2026, re-make it.**

Until then the removed words were still in the saved file — not on the page and
not visible to any PDF reader, but present in an object nothing referenced,
where `grep` finds them:

```console
grep -a 'the words you removed' yourfile.pdf
```

A match means the file was written by an affected build. The fix is in
go-pdfkit/ops v0.30.0 and in the workbench release that takes it; the defect and
the affected range are written up in
[ops#74](https://github.com/go-pdfkit/ops/issues/74).

⛔ Re-redacting the file you already have is not enough if you shared it: the
leak is in the copy you sent, so that copy is the one to replace.
{{< /callout >}}

⛔ **And it refuses, out loud, where it cannot remove the words completely.** The
refusal names the page and the reason, because that reason is the useful part: a
reader told *"this line is drawn in one piece, and taking it would take more
than you asked for"* can select the whole line instead. A workbench that
swallowed the refusal and drew a box over the words would be the leak.

It refuses a passage that is:

- inside a **form XObject** — those bytes are shared with every page that draws
  it, so cleaning one page would change the others;
- across a **picture this release cannot rewrite** — see below: most are
  destroyed now, a JPEG is not;
- under an **annotation** — a note, a highlight or a form field holds text of
  its own, which can be the very words;
- drawn by **one operator that also draws words outside the selection** —
  removing it would take text nobody asked about. A redaction betrays its
  reader in two directions, and removing too much is the quieter one.

The commonest refusal is the one you walk into: **highlight a passage, then
decide to redact it.** The highlight is an annotation over those words and its
note can quote them, so it has to go first.

### What happens to a picture under the region

A redaction across a picture **destroys the picture's own samples** and writes
the picture back. It is not covered and it is not masked, because §12.5.6.23
says in so many words that *"clipping or image masks shall not be used to hide
that data"* — and a mask is the image-shaped version of the black rectangle
this verb exists to replace.

That is the difference between a workbench a reader of **scanned paper** can
use and one they cannot. A scan is one picture across the whole page, so until
this the refusal *"across an image"* met every selection they ever made.

{{< callout type="warning" >}}
**This page said that before it was true, and the gap was the JPEG.** Every
scanner writes `DCTDecode`, so a reader who opened their own scan still met a
refusal while this paragraph told them the case was handled. The page they
could redact was the page nobody has. Fixed in
[ops v0.38.0](https://github.com/go-pdfkit/ops/releases/tag/v0.38.0), and the
test that now stands for it feeds a **JPEG** rather than the unfiltered picture
the old one used.
{{< /callout >}}

It is done for a picture whose samples are plain or a **JPEG**, eight bits a
component, grey or RGB, drawn upright and drawn once. A turned one, one drawn
twice, one carrying a mask or a palette are refused **by name**, with the
reason.

A JPEG is written back as **plain samples**, not as another JPEG. Re-encoding
re-quantises block by block, so the blanked picture would come back with every
block changed — the whole photograph degraded in order to destroy a corner of
it. What is written instead is exactly what a reader of the original would have
seen, with the region destroyed; it is the only rewrite that cannot be accused
of changing what was *not* redacted. The picture loses its compression and the
file grows, which is the trade.

Two refusals belong to that path: a **CMYK** JPEG, because there is no faithful
conversion to RGB without the output profile the file does not carry, and
anything past **100 megapixels**, because a JPEG declares its size in a handful
of bytes and a decoder then allocates `width × height × 3` — thirty-nine bytes
can ask for 1.2 GB, so the size is read from the header and refused before
anything is decoded.

{{< callout type="warning" >}}
**A redacted page looks the same whether this worked or not.** The region is
painted after the samples are destroyed, so what you see is black either way.
The only way to tell is to read the saved file — which is what the library's own
test does, walking **every object** of it and decoding each one, because a
picture's samples are compressed and a plain search cannot see them.
{{< /callout >}}

Where the words are is decided **once**, by the same arithmetic the marking
verbs use. Marking and redacting are opposite acts — one is written over the
page and comes off again, the other takes the text out — but they are the same
question about *where*, and a reader who highlights a line and then redacts it
gets the same words both times.

## Drawing a picture on the pages

**Draw a picture on them**, on the Marks tab, puts a signature on a contract, a
logo on a letterhead or a seal on a certificate. Choose where it goes and how
wide it should be, in points, and then choose the picture.

The width is what sizes it, and only the width: the picture keeps its own
proportions, so a wide logo stays wide. The default is 144 points — two inches,
which is about what a signature wants on a letter.

It goes on **every page** unless *Which pages* beside it says otherwise, the
same as a watermark or a stamp.

## Redrawing the pages, and what it costs

The File tab has a group called **Redraw the pixels**: **Turn them inside out**
for reading at night, **Drop the colour**, **Draw them on a colour** (cream for
reading, grey for proofing, black for the night), **Brighten or deepen them**,
and **Make them look scanned**. On the Read tab, **Hand it over as a comic**
writes the pages as a `.cbz`, the archive a comic reader opens as a book.

⛔ **Every one of them replaces each page with a picture of it.** Afterwards
nothing can select a word, search the document or read it out, and the file
gets bigger rather than smaller. Each tip says so before you press, and the
status line says so after: *"⚠ the pages are pictures now: their text cannot be
selected, searched or read out any more"*.

That is not a shortcoming of these verbs. Turning light into dark is an
operation on pixels and there is no other way to do it. It is said this loudly
because the trade is invisible at the moment you make it: the page looks right,
you save, and what you have kept is a photograph of a document.

So: redraw to **read**, and keep the original. Redraw to **send** only when a
picture is what you meant to send.

Three things worth knowing before you press:

- **The scanner always does the same thing.** Two runs over the same file give
  the same pages — the skew, the grain and the fade are fixed, not random — so
  a redrawn file can be compared, cached or checksummed like any other.
- **Brightness and contrast are percentages**, and *contrast 100 means leave it
  alone*. 0 would flatten every page to grey, so it is read as 100 instead.
- **Choose the colour before pressing** *Draw them on a colour*: with *leave it
  white* chosen the verb says so rather than redrawing the pages for nothing.

**Hand it over as a comic** and **Hand over every page, zipped** hold the same
one picture per page. The difference is the name: a comic reader opens the
`.cbz` and not the `.zip`.

**Split and hand them over** is on this tab too, and gives the pieces in one zip
for the same reason: a browser asks about each download separately, so a
200-page document split into twenties was ten prompts, each refusable on its own
— leaving somebody with four pieces and no way of knowing which four. One piece
is handed over as the PDF itself, since a zip holding a single file is a
wrapper to open for nothing. Nothing is changed by it: the pieces are copies of
what stays open, which is the sentence every verb on this tab answers to.

A **stamp** may say what it is being drawn on. `{page}`, `{pages}` and `{n}` are
filled in for every stamp, not only for *Number them* — so a stamp at *top
centre* reading `Report — {page} of {pages}` is a header with a page number in
it, and one at *bottom centre* is a footer. *Head and foot them* writes both at
once from two boxes of their own.

## Every change is applied, written, and read back

Before it is drawn. So what is on the screen is what would come out of Save,
rather than a picture of what was meant to happen.

**A change.** Going to a page is not one: the only difference it makes is
which number is lit, and it used to pay that whole bill anyway — on a
forty-page sample, one press on a minipage wrote 8 422 bytes, parsed them back
and re-rendered twenty pages, both of which grow with the file. A test counts
the writes a navigation makes and fails on any; its control is a verb, which
must still make them.

## Which build you are running

The status line names it, bottom right, on the empty workbench as well as an
open document: `v0.19.0-2-g0aecb79` is the tag it was cut from and how far
past it the commit is.

That is the one question you cannot answer by looking, because **an old binary
and a missing feature are the same screen** — and this family has already paid
for it: a cache-first service worker once kept five releases in a row from
everybody who had visited before, and it was reported as the layout
regressing. The deploy passes `git describe` through `-ldflags -X` and then
greps the built wasm for the string, because a `-X` naming a variable that no
longer exists is accepted in silence.

## A canvas has no DOM, so the workbench says where its controls are

Everything is painted into one framebuffer, so anything driving the workbench
from outside has nothing to find by name. `window.pdfkitControls()` publishes
the ribbon's own answer: every tab, every verb the tab now shows, whether each
may be used, and where the page and the panel are.

It exists because the alternative is guessing. The browser check used to sweep
the old button strip from `x=0` to `x=1000` and call whichever press opened a
file picker *Open* — which could never say **which** verb it had run, and is
out of reach entirely once controls sit on several rows of several tabs.

## How it is checked

The workbench is a plain Go type with no build tag, so a native test drives
the whole of it against a byte buffer: it opens a document built in the test,
presses a control **where the ribbon drew it** rather than calling its handler,
and looks at what got drawn. `Ribbon.ControlRect` is the ribbon's own answer to
where a control ended up, so the press follows the layout instead of a second
copy of it.

Then in a real browser, over the DevTools protocol with nothing eyeballed:
Chrome loads the shell, the wasm starts, the file picker is intercepted and
handed a PDF, and the pixels **where the page is drawn** are read back to prove
it arrived. The check then chooses the *Marks* tab, watches its panel appear,
presses the watermark verb, returns to *Home*, saves, and parses `(DRAFT) Tj`
out of the bytes that came back.

That check runs in CI, and it earned its keep at once — a file arriving from
the browser has no event to be drawn on, so the canvas simply never changed.
It earned it twice: its page band was written as *fractions of the canvas*, and
the moment the band above the page grew, the pixel every other pixel was
compared against was a pixel of the ribbon. **A band a caller works out for
itself goes stale silently — it still counts pixels, of something else.**
