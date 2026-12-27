---
title: "Rearranging a file"
weight: 30
---

[`ops`](https://github.com/go-pdfkit/ops) is the verb layer: what people
actually do to a PDF they already have. A document here is an ordered list of
pages borrowed from source files, and nothing is applied until it is written.

```go
doc, _ := ops.Open(bytes)
doc.Select("4-6")                 // keep three pages
doc.SetRotation("2", 90)          // turn the middle one
doc.Watermark("all", "DRAFT")
doc.Compress()
out, _ := doc.Bytes()
```

A page range is written `1-3,7,10-` and may say `all`, `even`, `odd` or
`last`. It keeps its own order and its own repeats, so `3-1` reverses three
pages and `1,1` gives two copies.

## The verbs

Merge, select, delete, reverse, move, rotate, turn by any angle, compare two
versions, crop, resize, split; n-up,
booklet, overlay and underlay, blank pages; watermarks, page numbers, Bates
stamps and free stamps; placing a picture — a signature, a logo, a seal;
sanitize, flatten, strip; compress, encrypt, decrypt and permissions;
straightening a scan; font to outline, which turns the text into paths;
listing a document's fonts, the table poppler `pdffonts` prints; and
reading a page back as text or as pictures, or
[as a web page](../as-a-document/#as-a-web-page).

`place` is what "sign a PDF" means in every tool that offers it: a picture of
a signature, put where you say. It is not cryptography and does not claim to
be — a drawn squiggle proves nothing about who drew it. For a cryptographic
signature, see [Signing a document](#signing-a-document).

## Saying what changed between two versions

`compare` reads two documents against each other.

```sh
pdfops compare draft1.pdf draft2.pdf
```

```text
- -> 2    page added
2 -> 3    text removed       zeta
2 -> 3    text added         theta
2 of 3 page(s) changed
```

⛔ **The pages are paired by what they say, not by their numbers.** A page
inserted in the middle moves nothing after it: the pages that follow are still
paired with the pages they came from, and the insertion is one *page added*.
Pairing by number would report that page as an edit of the next, that one as an
edit of the one after, and so on to the end — every page of the document
changed, which is both useless and false.

A pair has to share **half its words**, or it is one page removed and another
added: without that floor a replaced chapter reads as a rewrite of the one
before it.

Inside a pair the diff is **Myers** (*An O(ND) Difference Algorithm and Its
Variations*, Algorithmica **1** (1986) 251–266) over words, and words that
changed together are reported together — *"quick brown fox"* → *"slow grey
mole"* is two changes, not six. Pictures are told apart by a **hash of their
samples**, so a swapped logo of the same size is a change; annotations by their
subtype and their text.

⛔ `compare` **exits 0 whether or not the documents differ**, unlike `diff`: in
this command an exit of 1 means the work could not be done, and a document that
changed is the work being done. The answer is in the last line, in words.

## Turning a page by any angle

`rotate` writes a number on the page — `/Rotate`, a multiple of ninety — and
`turn` rewrites the page onto a sheet of its own, for every angle in between.

```sh
pdfops turn -by 30 tilted.pdf turned.pdf
pdfops turn -pages 2,5-7 -by -1.5 scan.pdf nudged.pdf
```

⛔ **The paper grows and nothing is cut off.** The sheet is the turned page's
bounding box — `w·|cos θ| + h·|sin θ|` across, `w·|sin θ| + h·|cos θ|` down —
and the page is centred on it. That is the difference from straightening a
scan, below, which keeps the paper it was given.

An angle that is a multiple of ninety goes through `/Rotate` and nothing else
happens: no transformation, no new content stream, and text that was selectable
stays selectable.

**Positive is clockwise**, as ISO 32000-1 Table 30 and `Rotate` already mean it.

## Straightening a scan

`deskew` measures how far each page is tilted and turns the crooked ones back.
It **draws** each page to measure it, and reports every page's angle and
whether it was corrected.

```sh
pdfops deskew -list scan.pdf              # just the angles, write nothing
pdfops deskew scan.pdf straight.pdf
pdfops deskew -threshold 0.1 -dpi 300 scan.pdf straight.pdf
```

The angle comes from **Baird's projection profile** (*The skew angle of printed
documents*, Proc. SPSE 1987): the page is sheared rather than rotated — which
keeps the scan-line counts exact, where resampling would blur the very line
structure being measured — and the angle taken is the one that maximises the
variance of the marked-pixel count per scan line.

**The correction is not a rasterisation.** The angle is measured on a render,
but it is applied as a transformation of the page's own content, so text stays
text and a vector drawing stays vector. A deskew that flattened the page would
quietly undo the thing a scan is usually deskewed *for*, which is OCR.

Judged by tesseract, which knows nothing of this code: a rendered page it reads
at 0.968 similarity straight, and at 0.895 tilted by 7°, it reads back at
**0.968** once deskewed — the straight page's own figure.

A page under `-threshold` (half a degree by default) is reported and left
alone, byte for byte. A page with nothing on it has no skew and is reported as
such rather than counted as level: one blank separator sheet does not stop the
rest of a stack being straightened, though a document where *no* page can be
measured is an error rather than a silent success.

`-dpi` is a measurement setting only, since nothing of the render reaches the
output: a higher value buys accuracy and costs time, never quality. Too *low* a
value does silent damage — the projection has to resolve the text lines, and
below about two samples per line pitch it returns an angle that is simply
wrong.

## Forms

A form can be listed, filled in, and **made**.

```go
doc, _ := ops.Open(bytes)
doc.AddFields(
    forms.Field{Name: "applicant", Kind: forms.Text, Required: true,
        Widgets: []forms.Widget{{Page: 1, Rect: [4]float64{72, 700, 300, 720}}}},
    forms.Field{Name: "agree", Kind: forms.Checkbox, Value: "Yes",
        Widgets: []forms.Widget{{Page: 1, Rect: [4]float64{72, 670, 86, 684}, On: "Yes"}}},
)
out, _ := doc.Bytes()
```

The kinds are text, checkbox, radio, button, combo, list and signature. A
field showing in several places is **one** field with several widgets, which is
what a radio group is.

{{< callout type="warning" >}}
A checkbox's drawing is **not** generated by the viewer. `NeedAppearances`
covers text and choice fields, but a button shows whatever its own appearance
dictionary holds for the state it is in — so one written without them is a box
that never looks ticked however often it is clicked. One is drawn per state,
with the path operators rather than with a font, so the document needs no
ZapfDingbats to show a tick.
{{< /callout >}}

Adding to a document that already has a form **joins** it rather than replacing
it: replacing would drop every field the file came with, and the file would
still open.

It refuses before it writes, for each of the things that make a file which
opens and is broken — a field with no name, a choice field with no rows, a
checkbox whose on-state is the reserved name `Off`, two widgets of one radio
group in the same state, a comb field with no `MaxLen`, an empty rectangle, a
page the document does not have, and two fields of one name, which the reader
would silently shadow.

From the command line the same thing reads a description:

```
$ pdfops addfields -fields fields.json blank.pdf form.pdf
added 3 field(s)
$ pdfops fields form.pdf
applicant  text      ""     required
agree      checkbox  "Yes"  buttons [Yes]
```

Links and bookmarks are **carried over** and pointed at the pages they became,
so extracting three pages of a book leaves the links between those three
working and drops the rest rather than pointing them at nothing.
`Doc.SetOutline` writes an outline of your own instead, which is what a
document assembled from several files needs.

A table of contents is usually written down before it is a tree, so the grammar
for that lives in the library rather than in the command:

```go
marks, err := ops.ParseOutline("Introduction\t1\n  Why\t2\nChapter one\t7\n")
if err != nil {
    return err // "line 3: expected a title, a tab and a page number"
}
doc.SetOutline(marks)
```

One entry a line — a title, a **tab**, a page number — with two spaces of indent
for each level under another. A line it cannot read is an error **naming the
line**, because a table of contents quietly missing an entry is worse than one
that refuses to be written: the first is a document that looks finished and
sends a reader to the wrong page.

`ops.Nest([]Level) ([]Bookmark, error)` is the same function without the parser
in front of it, for a caller that already has the entries — a title, a page and
a depth in reading order, which is what an `/Outlines` tree looks like once it
has been walked. A row more than one level under the row before it is a
`*ops.DepthError` naming the row. The browser workbench reads a document's own
bookmarks that way before adding one to them, and `pdfops outline -from` reads
the file; both go through the same code, so there is one grammar rather than
two that have to be kept in step. `ops.Flatten` is `Nest` the other way round.

### The printed kind

The `/Outlines` tree is the table of contents a reader *navigates* by.
`Doc.ContentsPage` writes the one that gets **printed** — a page with a line for
each entry, its page number at the right and dots leading to it — from the same
entries:

```go
n, err := doc.ContentsPage(marks, ops.ContentsOptions{})
if err != nil {
    return err
}
doc.SetOutline(ops.ShiftBookmarks(marks, 1, n)) // if you want both
```

⛔ **The numbers it prints are moved by the pages it adds.** A contents page put
in front of a document pushes every page of it down, so an entry that pointed at
page 7 is on page 8 afterwards, and printing the 7 would send a reader one page
short of every heading in the book. `ContentsPage` returns how many pages it
added, and `ShiftBookmarks(marks, from, by)` is the same rule for the tree —
a function rather than a line in each caller because of its edge: an entry
pointing at a page *before* the insertion has not moved, and shifting that too
goes wrong in exactly the documents that have a preface.

It runs onto as many pages as it needs, and refuses rather than printing a line
whose title has no room at all: a page number with nothing to read beside it
cannot be told from a document whose headings have no names. The refusal comes
before a page is inserted, so a document that was refused is untouched.

`pdfops contents -from toc.txt -bookmarks book.pdf out.pdf` does both from one
file, and `-title`, `-before`, `-size` and `-margin` set the rest.

## Signing a document

Since [ops v0.39.0](https://github.com/go-pdfkit/ops/releases/tag/v0.39.0),
`ops.Sign` adds a **digital signature** (ISO 32000-1 12.8) — cryptography, as
opposed to the picture `place` puts down. It is written as an incremental
update: the original bytes stay the start of the result, so every earlier
signature still verifies. The signature is a detached CMS from
[go-authn/cms](https://github.com/go-authn/cms), made with an RSA, RSA-PSS,
ECDSA or Ed25519 key, under the sub-filter `adbe.pkcs7.detached` or
`ETSI.CAdES.detached`.

```go
signed, err := ops.Sign(pdf, ops.SignOptions{
	Signer: key, Certificate: cert, Chain: intermediates, // RSA, ECDSA or Ed25519
	Field:  "approval",          // an existing empty signature field, or a new invisible one
	Reason: "I agree", Location: "Paris",
	SubFilter: ops.PKCS7Detached, // or ops.CAdESDetached
})
```

From the command line, with PEM files (a PKCS #8, PKCS #1 or SEC 1 key):

```
pdfops sign -key key.pem -cert cert.pem -reason "I agree" contract.pdf signed.pdf
pdfops sign -key key.pem -cert cert.pem -chain ca.pem -field approval -subfilter cades form.pdf signed.pdf
```

The other flags are `-page` (the page a new field goes on; the first by
default), `-name` and `-contact` (what the signer claims), `-hash` (`sha256`,
`sha384` or `sha512`; `sha256` when empty), `-pss` (RSASSA-PSS for an RSA
key) and `-reserve` (bytes of room for the CMS; `0` measures it by signing
once beforehand).

### Signing with a .p12 / .pfx file

Since [ops v0.41.0](https://github.com/go-pdfkit/ops/releases/tag/v0.41.0), the
key and certificate can come from one password-protected **PKCS #12** file
(RFC 7292) instead of PEM files. `SignOptions.LoadPKCS12` reads it with
[go-authn/pkcs12](https://github.com/go-authn/pkcs12) and sets `Signer`,
`Certificate` and `Chain`; the rest of the options are yours.

```go
o := ops.SignOptions{Reason: "I agree"}
if err := o.LoadPKCS12(p12, password); err != nil {
	// errors.Is: ErrPKCS12Password, ErrPKCS12Unsupported,
	//            ErrPKCS12TooLarge, ErrPKCS12Malformed
}
signed, err := ops.Sign(pdf, o)
```

```
pdfops sign -p12 me.p12 -p12pass me.pass -reason "I agree" contract.pdf signed.pdf
printf %s "$PW" | pdfops sign -p12 me.p12 -p12pass - contract.pdf signed.pdf
pdfops sign -p12 me.p12 -visible 50,50,250,110 contract.pdf signed.pdf   # asks on the terminal
```

`-p12` replaces `-key` and `-cert` (giving both is refused); `-chain` still adds
certificates, and every other flag works as before. **The password is never an
argument or an environment variable**, because other processes can read both.
`-p12pass <file>` names a file holding it; `-p12pass -` reads it from standard
input, which then cannot also be the PDF. Both take at most 4098 bytes and drop
one trailing line ending (LF or CRLF). With neither, `pdfops` asks on the
terminal with no echo, puts the terminal back if Ctrl-C, Ctrl-\ or a kill
arrives at the prompt, and refuses, saying so, when standard input is not a
terminal. `pdfops` reads only regular files: a FIFO or a device given for any
file is refused, not opened.

The four errors, each tested with `errors.Is`:

| Error | Meaning |
|---|---|
| `ErrPKCS12Password` | a wrong password **or** a damaged file (the format's MAC cannot tell them apart); also a password pkcs12 cannot use at all: not valid UTF-8, or over 1024 characters |
| `ErrPKCS12Unsupported` | an algorithm or key this cannot read, a file with no MAC, an X25519 key (it cannot sign), an RSA key without CRT values |
| `ErrPKCS12TooLarge` | a bound was hit, below |
| `ErrPKCS12Malformed` | the file is not a well-formed PKCS #12 |

Each also wraps go-authn/pkcs12's own error, so `errors.Is` answers for either.
The bounds: `MaxPKCS12Size` is 8 MiB for the file (the command checks it before
reading), at most 1 000 000 iterations per key derivation, 32 KiB per
certificate, an RSA modulus of 8192 bits, and the password at most 1024
characters. Decoding a hostile file allocates up to about 25 MB, so a service
should cap the decodes in flight. A Go string cannot be erased: a library caller
who cares keeps the password in a `[]byte`, converts it for the one call and
zeroes it.

⛔ **The certificate is not judged.** `LoadPKCS12` does **not** check its
validity dates (an expired certificate signs), its key usage or extended key
usage, or its chain to a root: it loads a key, a certificate and the
certificates beside it. The caller decides whether to sign with it, and the
verifier decides whether to trust the result.

### A visible signature

Since [ops v0.40.0](https://github.com/go-pdfkit/ops/releases/tag/v0.40.0),
`SignOptions.Appearance` gives the signature a box on its page. `nil` (the
default) keeps it invisible, and the bytes written are then exactly what they
were before `Appearance` existed.

```go
signed, err := ops.Sign(pdf, ops.SignOptions{
	Signer: key, Certificate: cert, Page: 1,
	Appearance: &ops.SignAppearance{
		Rect:  [4]float64{50, 50, 250, 110}, // x0 y0 x1 y1, in the page's points
		Image: logoPNG,                       // optional; its aspect ratio is kept, fitted and centred
		Text:  "Approved\nM. Martin",         // optional; Helvetica, wrapped; \n starts a line
		// FontSize 0 = the largest up to 24 pt that fits; Color is RGB 0..1, zero = black.
	},
})
```

```
pdfops sign -key key.pem -cert cert.pem -visible 50,50,250,110 -text "Approved" contract.pdf signed.pdf
pdfops sign -key key.pem -cert cert.pem -visible 50,50,250,110 -image logo.png contract.pdf signed.pdf
```

`-visible` is four numbers on `-page`; `-image` is read up to 16 MiB; with
`-field` naming an existing signature field, `-visible` may be left out. With
neither an image nor a text the box says "Digitally signed by" the certificate's
common name, and the signing time (RFC 3339, UTC). The widget gets `/F 4`
(Print), the `/Rect` and an `/AP /N` form, all written in the same incremental
update as the signature, so they are inside the `/ByteRange`: an appearance
edited after signing breaks the signature.

⛔ **The text is Latin only.** It is Helvetica in WinAnsiEncoding, so a
character that encoding has no code for (Cyrillic, CJK, an emoji) is
**refused, not dropped**: `ErrAppearanceText` names the first one. That
includes the default text when the certificate's common name has such a
character, so a Cyrillic signer must pass a `Text` or an `Image`. Drawing
those characters needs a Unicode font, which is future work.

Appearance refusals, each a sentinel: `ErrAppearanceRect` (a box that is not
finite, is inverted, has no area or has a coordinate beyond 14400 points),
`ErrAppearanceOffPage` (a box outside the page, which is its `/CropBox` when it
has one and its `/MediaBox` otherwise), `ErrAppearanceImage` (an image that
does not decode or is over `MaxPixels`), `ErrAppearanceText` (text over 4 KiB,
or that cannot be drawn), `ErrAppearanceFontSize` (neither 0 nor from 1 to
1000), `ErrAppearanceColor` (a colour that is not finite) and `ErrNoFieldRect`
(an existing field with no widget, or none with a usable rectangle when none
was given). Only the field's first widget gets the appearance.

### What it refuses

Each refusal is a sentinel error, to be tested with `errors.Is`:

| Error | Refused because |
|---|---|
| `ErrEncrypted` | the document is encrypted: 32000-1 does not exempt `/Contents` from encryption, so nothing is guessed |
| `ErrReserveTooSmall` | the signature is larger than its reserve |
| `ErrReserveTooLarge` | the reserve is above 1 MiB, refused before anything is allocated |
| `ErrTooManyObjects` | the update would be numbered past the 8,388,607 objects of ISO 32000-1 Annex C |
| `ErrFieldSigned` | the field already holds a signature |
| `ErrNotSignatureField` | the field name belongs to some other kind of field |
| `ErrNoSigner` | the signer or the certificate is nil |
| `ErrNotReadable` | the input is not a readable PDF |
| `ErrNotAppendable` | the file cannot be appended to: no usable `startxref`, or one that had to be repaired to be read |

The command line also refuses key and certificate files over 1 MiB, inputs
over 1 GiB, and an encrypted key.

### What is not claimed

- **No PAdES baseline.** `ETSI.CAdES.detached` is written, but conformance to a
  PAdES baseline profile is not claimed: that standard has not been checked.
- **No timestamps and no LTV.** There is no signing-time attribute (the time is
  `/M`) and no validation data.
- **No visible appearance unless you ask.** Without `Appearance` (or
  `-visible`) a new field is an invisible widget; a visible one is Latin text
  and a picture, nothing more.
- **No encrypted input.** `ErrEncrypted`, above.
- **No trust.** Whether a certificate is trusted is the verifier's question;
  the tests sign with self-signed certificates. A `.p12` is loaded the same way:
  no validity dates, key usage or chain to a root are checked.

⛔ **poppler's `pdfsig` reports an Ed25519 signature as Invalid.** Its NSS
backend does not accept it, while `reader/signature` (see
[reading a file](../reading/#digital-signatures)) and
`openssl cms -verify` accept the same bytes. RSA and ECDSA signatures are
valid in `pdfsig`, the last one reported as "Total document signed". Use RSA or
ECDSA when the reader is poppler.

## Making a scan searchable

Since [ops v0.45.0](https://github.com/go-pdfkit/ops/releases/tag/v0.45.0),
`AddInvisibleText` draws the words a recogniser found over a scanned page, in
invisible text (render mode 3), so the page can be searched, selected and copied
while it looks exactly as it did. The design is Tesseract's "GlyphLessFont": one
font for the whole file with a single empty glyph, and a ToUnicode map saying
what each code means; each word is squeezed or stretched to its box.

```go
d, _ := ops.Open(scan)
box, _ := d.PageBox(1) // left, bottom, right, top: what pixels are scaled onto
err := d.AddInvisibleText(1, []ops.Word{
	{Text: "Invoice", Box: [4]float64{72, 700, 130, 714}},
	{Text: "tilted", Box: [4]float64{72, 600, 120, 612}, Angle: 2.5},
})
out, _ := d.Bytes()
```

A `Word` is its text (in logical order), a box in the page's user space (y up)
and an optional baseline angle in degrees. Call it last: a page afterwards
tiled by n-up, poster or divide is drawn from its own content and loses the
words.

```
pdfops ocrtext -hocr page1.hocr scan.pdf searchable.pdf        # tesseract page.png page1 hocr
pdfops ocrtext -words words.json -page 3 scan.pdf searchable.pdf
```

`-words` takes `{"pages":[{"page":1,"words":[{"text":"…","box":[l,b,r,t],
"angle":0}]}]}` or a bare array for the page `-page` names (unknown fields are
refused); `-hocr` takes Tesseract's hOCR, whose pixel boxes are scaled to the
page and whose line baselines become the angle.

**It refuses**: invalid UTF-8, control characters, an empty text, a box that is
empty, inverted or not finite, a page that is not read from a file (blank,
tiled or picture pages), and a page that is also redacted, because the words
would give back what the redaction took out. Bounds: 100 000 words per page,
4096 characters per word. Characters beyond the Basic Multilingual Plane take
private-use codes with a surrogate-pair ToUnicode entry.

Checked against: our own text extraction (words back in order), poppler
`pdftotext` (same order; it reorders right-to-left words itself for display),
a render that is pixel-identical to the input, `qpdf --check` and `mutool`.
⚠ This draws a recogniser's words; it does not recognise anything itself.

## Turning the text into paths

Since [ops v0.43.0](https://github.com/go-pdfkit/ops/releases/tag/v0.43.0),
`doc.OutlineText` writes the text of the pages a range names as vector paths,
so the page looks as it did and holds no font: nothing is left to select or
search, and nothing goes missing on a machine that lacks the font. The glyphs
are the ones [render](../rendering/) draws (render v0.71.0), so a page looks
after what the renderer showed before.

```go
doc, _ := ops.Open(bytes)
if err := doc.OutlineText("1-3"); err != nil {
	// ops.ErrOutlineTooLarge or ops.ErrOutlineVertical
}
out, _ := doc.Bytes()
fmt.Println(doc.OutlineSkipped(), "annotations left as text")
```

TrueType, CFF and Type 1 fonts become paths, filled, stroked, both or nothing
as the text render mode says; the modes that clip still clip. A Type 3 glyph
becomes a form of its own. Text in a form or a tiling pattern is outlined in a
copy, so a page that was not named keeps its own.

### What it removes besides the font

Outlined text that stays searchable in a side channel would defeat the point,
so on an outlined page `/ActualText`, `/Alt` and `/E` are removed too, whether
inline in the content or in an object, and from a structure element whose
marked content lies on one. An element with no page and nothing in it goes when
any page is outlined.

### What it refuses, and what it does not reach

- **A bound is a refusal.** A glyph is tens of bytes of path, so the result is
  not the size of the input. The glyphs, the bytes written and read, the
  nesting of forms and the depth of `q` are bounded for the whole document, and
  past a bound `OutlineText` returns `ErrOutlineTooLarge` and writes nothing.
- **Vertical writing is refused** with `ErrOutlineVertical`: the renderer does
  not place those glyphs, and paths at places nobody checked are worse than
  text left alone.
- **Annotations are not reached.** The text of an annotation's appearance, a
  field value (an inherited one included) and `/Contents` stay as they are, and
  `OutlineSkipped` returns how many there were.
- A page cannot be both outlined and recoloured, redacted or have its text
  replaced; text a stamp adds afterwards is not outlined.

## On the command line

```
pdfops merge out.pdf a.pdf b.pdf
pdfops select -pages 4-6 report.pdf extract.pdf
pdfops nup -n 4 slides.pdf handout.pdf
pdfops watermark -text CONFIDENTIAL contract.pdf marked.pdf
pdfops place -image signature.png -at bottom-right -width 120 contract.pdf signed.pdf
pdfops encrypt -user letmein -allow print,copy plain.pdf locked.pdf
pdfops -password letmein permissions locked.pdf
pdfops text -layout -pages 1 paper.pdf
pdfops images paper.pdf pictures/
pdfops fonts -f 2 -l 5 paper.pdf
pdfops fonts -set papers/
pdfops html report.pdf report.html
pdfops deskew scan.pdf straight.pdf
pdfops outlinetext -pages 1-3 report.pdf paths.pdf
```

## What the corpus says

Every verb is measured on all 118 863 files rather than on a fixture. The
campaigns found nine defects no unit test would have — a stamp that fell off
pages smaller than the margin, links that dragged a source file's whole page
tree into a one-page extract, bookmarks dropped for being broken when they had
been broken in the source, and an empty owner password in AES-256 that let any
password open the file with every permission.

118 833 of 118 833 files compress and read back **page for page identical**:
35.2 GB down to 33.6 GB.
