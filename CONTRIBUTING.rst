Contributing a new stopword list
================================

The Snowball project is primarily about stemmers, but historically we've
offered stopword lists for many of the languages we offer stemmers for.
It's a bit of scope creep, but these lists have needed very little on-going
maintenance effort, so we're continuing to offer them, now in a separate repo.

Tne concept of stopwords seems to apply to all languages, but stemming doesn't,
so we also welcome contribution of stopword lists for languages we don't have
stemmers for.

The file should be in the `stopwords/` subdirectory, named to match the
language name used for the corresponding stemmer (so e.g. for French, the
stemmer source is `french.sbl` so the stopword file should be
`stopwords/french.txt`).  If there is no corresponding stemmer, use the
most common English name for the language.

The stopword file should be UTF-8 encoded, without a byte-order mark.  The file
can contain comments - see `README.rst` for the format and a command to get
a simple list of just the words.

One potential issue with stopword lists is cases where a stopword has another
meaning - some English examples: "can" is also a metal container, "may" is
also a month, "will" is a legal document saying how to deal with a deceased
person's estate, "might" also means "power", "must" is the fruit juice that's
fermented to make wine, "us" is an abbreviation for United States (at least
if stopping happens after case folding).  Please review your list with this
in mind.  It's better not to include a stopword than for a search system to
remove a word which may carry useful meaning.
