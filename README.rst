Snowball Stopword List
======================

This repository contains a set of stopwords lists, intended for use in
textual information retrieval systems.  They're maintained by the Snowball
project, but they should also work well if you aren't using Snowball's
stemming algorithms.

These files are in a simple textual format where ``|`` starts a comment
which lasts to the end of the line, and stopwords are either on separate
lines, or separated by spaces and/or tabs.  In some cases a list contains
duplicate words (for example, where all cases of a stopword are listed
in a table, but the forms for some cases are the same).

Here's a GNU sed and GNU sort command pipeline to produce a list of
just the words, with duplicates removed:

::

   sed 's/[ \t]*|.*//;s/[ \t]\+/\n/g;/^$/d' stopwords/finnish.txt|sort -u

Repository History
------------------

These stopword lists were originally in the snowball-website repository,
and this repo was created using git-filter-repo to preserve the history.
We did a quick pass to update commit messages to make sense in the new
context.  This is also why the older commits have ``AuthorDate`` and
``CommitDate`` more than 20 years apart!
