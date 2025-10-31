[Pandoc](https://pandoc.org/) is software that lets you convert files from one markup format into another. Some of the languages support bidirectional conversion, while others are only one-way. The list of supported formats is very impressive.

Pandoc is [open source](https://github.com/jgm/pandoc). However, the 'language' of Pandoc is not there! This is because Pandoc has been split into pieces, and that particular information is in [pandoc-types](https://github.com/jgm/pandoc-types) instead. In particular, in `src/Text/Pandoc/Definition.hs`.

This will not be a systematic analysis of Pandoc's internal format! But more of an analysis of 'interesting bits' that illustrate the kinds of information that lives in such an over-language. I will use `code` formatting when the exact name of the structure is being used.

A `Pandoc` document is defined as having some `Meta` information and a list of `Blocks`. This in turn is a map from arbitrary `Text` to `MetaValue`, i.e. a key-value map. The latter can themselves be maps, lists, booleans, strings, list of `Inline` of `Block`s. This is obviously not particularly semantic and is more like 'raw data'. However, some keys are pre-defined:
- "title"
- "author"
- "date"

`Block`s are thus the more interesting structure. Here, it probably simplest to just see the exact definition:
https://github.com/jgm/pandoc-types/blob/2cca136340fafd78daf4ea4e1c7405f234ee6cd0/src/Text/Pandoc/Definition.hs#L273-L308


