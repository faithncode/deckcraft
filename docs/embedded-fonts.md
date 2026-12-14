# Embedded fonts: make a deck look right on every computer

A `.pptx` file can carry its own fonts. DeckCraft reads them when it opens the file, so slides draw
in the fonts they were designed with, even on a computer where those fonts are not installed.

This includes the compressed fonts (MicroType Express) that PowerPoint writes. DeckCraft 0.19.0 and
0.20.0 from [storytold/deckcraft](https://github.com/storytold/deckcraft) keep those fonts in the
file but draw the text in a stand-in font. This build draws them.

## Use it

1. **Save the deck with its fonts**, in PowerPoint, on a computer that has the fonts installed:
   - **Windows:** File ▸ Options ▸ Save ▸ turn on **Embed fonts in the file**.
   - **Mac:** PowerPoint ▸ Settings ▸ Save ▸ turn on **Embed fonts in the file**.
   - Choose to embed **all characters** if other people will edit the text. The smaller option keeps
     only the characters already in the deck, so newly typed letters can be missing.
   - Save as `.pptx`.
2. **Open the `.pptx` in DeckCraft.** There is nothing to turn on and no font to install.

Saving from DeckCraft keeps the fonts in the file.

## Check that a deck has its fonts inside

On macOS or Linux:

```sh
unzip -l deck.pptx | grep fntdata
```

Each line, such as `ppt/fonts/font1.fntdata`, is one embedded font. No lines means the deck was saved
without fonts: save it again with the option above, or install the fonts on your computer.

To see the result without opening the app, draw a slide with the command-line tool (slides count
from 0):

```sh
deckcraft-cli render deck.pptx --slide 0 slide.png
```

## If the text still looks wrong

| What you see | Why | What to do |
|---|---|---|
| A stand-in font everywhere | The deck has no embedded fonts | Save it again with fonts embedded, or install the font |
| Only some letters look different | Only the characters in use were embedded | Embed all characters, or install the font |
| One font is never embedded | Its maker does not allow embedding, so PowerPoint leaves it out | Install the font, or choose another one |
| A label never changes font | It is a picture, not text | Nothing to fix: it draws as it was made |

DeckCraft reads up to 64 embedded typefaces per file, skips a font part larger than 32 MB, and uses an
installed or bundled font first when it has the same name and style.

Embedded fonts keep their own licences. Embedding lets a deck display them; it does not give you the
right to take the font out and use it elsewhere.

## How it works

| Step | Code |
|---|---|
| Read `p:embeddedFontLst` and the `.fntdata` parts | `crates/pptx/src/read.rs` |
| Unwrap Embedded OpenType, undo the XOR obfuscation | `embedded_sfnt` in `crates/fonts/src/lib.rs` |
| Decompress MicroType Express (LZCOMP, then the Compact Table Format) | `crates/fonts/src/mtx/` |
| Register each face under the name the slides use | `crates/engine/src/fonts.rs` |

The decoder is written from the public W3C submission "MicroType Express (MTX) Font Format". Font data
is treated as hostile: reads are bounds-checked, output is capped at 64 MB, and a damaged font is
skipped while the deck still opens.
