This provides a mapping from possible `org-cite` style names to different export formats.

For `citeproc-org`, the asterisk represents a suggested supported style.

|  org-cite substyle | org-cite shortcut | natbib      | biblatex    | citeproc-org |
|-------------------:|:-----------------:|-------------|-------------|--------------|
| default (no style) |                   | \citep      | \autocite   |    default   |
|               text |         t         | \citet      | \textcite   |       *      |
|             author |         a         | \citeauthor | \citeauthor |       *      |
|              title |         ti        |             | \citetitle  |       *      |
|               year |         y         | \citeyear   | \citeyear   |       *      |
|           locators |         l         |             | \pnotecite  |       *      |
|             nocite |         n         |             | \nocite     |       *      |


Note that CSL implementations like `citeproc-el` are based around biblatex autocite-like functionality as default. 
The CSL style controls how the default cite command is formatted. 
While this is less-flexible than biblatex, for example, it's simpler for the user, as you use the same base command regardless of whether you are using an author-date, numeric, or note-based style.

## Sub-styles

Nicolas suggested this, which would be a good way to handle some of the natbib and biblatex variants. 
Possible examples: 

- alt
- full
- caps
- bare (the reverse of parentheses; so `locators/bare` would map to biblatex `\notecite`, for example, while `locators` without the sub-style would map to `\pnotecite`; it seems to me better to have removing enclosing punctuation be the sub-style, rather than adding it, but then does that mean for default style we'd do `[cite//bare:@doe]`?)