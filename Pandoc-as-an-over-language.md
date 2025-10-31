[Pandoc](https://pandoc.org/) is software that lets you convert files from one markup format into another. Some of the languages support bidirectional conversion, while others are only one-way. The list of supported formats is very impressive.

Pandoc is [open source](https://github.com/jgm/pandoc). However, the 'language' of Pandoc is not there! This is because Pandoc has been split into pieces, and that particular information is in [pandoc-types](https://github.com/jgm/pandoc-types) instead. In particular, in `src/Text/Pandoc/Definition.hs`.

This will not be a systematic analysis of Pandoc's internal format! But more of an analysis of 'interesting bits' that illustrate the kinds of information that lives in such an over-language. I will use `code` formatting when the exact name of the structure is being used.

A `Pandoc` document is defined as having some `Meta` information and a list of `Blocks`. This in turn is a map from arbitrary `Text` to `MetaValue`, i.e. a key-value map. The latter can themselves be maps, lists, booleans, strings, list of `Inline` of `Block`s. This is obviously not particularly semantic and is more like 'raw data'. However, some keys are pre-defined:
- "title"
- "author"
- "date"

`Block`s are thus the more interesting structure. The code is clear enough:
```haskell
-- | Block element.
data Block
    -- | Plain text, not a paragraph
    = Plain [Inline]
    -- | Paragraph
    | Para [Inline]
    -- | Multiple non-breaking lines
    | LineBlock [[Inline]]
    -- | Code block (literal) with attributes
    | CodeBlock Attr Text
    -- | Raw block
    | RawBlock Format Text
    -- | Block quote (list of blocks)
    | BlockQuote [Block]
    -- | Ordered list (attributes and a list of items, each a list of
    -- blocks)
    | OrderedList ListAttributes [[Block]]
    -- | Bullet list (list of items, each a list of blocks)
    | BulletList [[Block]]
    -- | Definition list. Each list item is a pair consisting of a
    -- term (a list of inlines) and one or more definitions (each a
    -- list of blocks)
    | DefinitionList [([Inline],[[Block]])]
    -- | Header - level (integer) and text (inlines)
    | Header Int Attr [Inline]
    -- | Horizontal rule
    | HorizontalRule
    -- | Table, with attributes, caption, optional short caption,
    -- column alignments and widths (required), table head, table
    -- bodies, and table foot
    | Table Attr Caption [ColSpec] TableHead [TableBody] TableFoot
    -- | Figure, with attributes, caption, and content (list of blocks)
    | Figure Attr Caption [Block]
    -- | Generic block container with attributes
    | Div Attr [Block]
    deriving (Eq, Ord, Read, Show, Typeable, Data, Generic)
```

There are various kinds of text, lists, 'header', tables, figures and 'divisions'. As Pandoc is an over language for documents, these things should make sense. The exact variations (plain text, paragraph, block of lines, code block, raw block, block quote) of text-like things reflects the fact that the target languages make non-trivial differences along such lines.

Similarly, an `OrderedList` has attributes `(Int, ListNumberStyle, ListNumberDelim)` comprising the start number, the style and delimiters. The style themselves range over `DefaultStyle`, `Example`, `Decimal`, `LowerRoman`, `UpperRoman`, `LowerAlpha` and `UpperAlpha`, giving us a taste of the variations found in markup languages.

The encoding of tables is quite a bit more complex, and so the details will be skipped, as not particularly informative for our purposes.

But many of the various kinds of text delegate their contents to `Inline`, which is something worth digging in to.
```haskell
data Inline
    = Str Text            -- ^ Text (string)
    | Emph [Inline]         -- ^ Emphasized text (list of inlines)
    | Underline [Inline]    -- ^  Underlined text (list of inlines)
    | Strong [Inline]       -- ^ Strongly emphasized text (list of inlines)
    | Strikeout [Inline]    -- ^ Strikeout text (list of inlines)
    | Superscript [Inline]  -- ^ Superscripted text (list of inlines)
    | Subscript [Inline]    -- ^ Subscripted text (list of inlines)
    | SmallCaps [Inline]    -- ^ Small caps text (list of inlines)
    | Quoted QuoteType [Inline] -- ^ Quoted text (list of inlines)
    | Cite [Citation]  [Inline] -- ^ Citation (list of inlines)
    | Code Attr Text      -- ^ Inline code (literal)
    | Space                 -- ^ Inter-word space
    | SoftBreak             -- ^ Soft line break
    | LineBreak             -- ^ Hard line break
    | Math MathType Text  -- ^ TeX math (literal)
    | RawInline Format Text -- ^ Raw inline
    | Link Attr [Inline] Target  -- ^ Hyperlink: alt text (list of inlines), target
    | Image Attr [Inline] Target -- ^ Image:  alt text (list of inlines), target
    | Note [Block]          -- ^ Footnote or endnote
    | Span Attr [Inline]    -- ^ Generic inline container with attributes
    deriving (Show, Eq, Ord, Read, Typeable, Data, Generic)
```
Here we see to appearance of certain kinds of formatting, as well as more "semantic" kinds: `Cite`, `Math`, `Link`, `Image` and `Note`. `Math` delegates is formatting to LaTeX (even though the comment says TeX...)

Of course, compared to semantics in domains like logic, mathematics and programming languages, the 'semantics' here is quite a bit shallower. But Pandoc is extremely effective, and so it is reasonable to conclude that this level of 'semantic breakdown' of document formats is enough.

What is worth remarking is how little information there is about things such as:
- precise placement
- fonts
- colour
- width and height of a page (or any other element).

and many other items that are about precise formatting.

In other words, this over language answers the question _what are the kinds of things that show up in documents_? It is *not* a _formatting_ language, but rather a _document contents_ language, divided up in lightly-semantic pieces.
