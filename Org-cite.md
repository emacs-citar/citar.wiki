This provides a mapping from possible `org-cite` style names to different export formats.

For `citeproc-org`, the asterisk represents a suggested supported style.

|     org-cite style | org-cite shortcut | natbib     | biblatex | citeproc-org |
|-------------------:|:-----------------:|------------|----------|--------------|
| default (no style) |                   | citep      |          |    default   |
|               text |         t         | citet      |          |       *      |
|             author |         a         | citeauthor |          |       *      |
|              title |         ti        |            |          |       *      |
|               year |         y         | citeyear   |          |       *      |
|           locators |         l         |            |          |       *      |
|             nocite |         n         |            |          |       *      |
|                    |                   |            |          |              |
|                    |                   |            |          |              |

## Sub-styles

Nicolas suggested this, which would be a good way to handle some of the natbib and biblatex variants.