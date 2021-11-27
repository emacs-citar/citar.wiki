# CVs and annotated bibliographies

Posted on [reddit](https://www.reddit.com/r/orgmode/comments/r2rg2x/comment/hm7ctsp/?utm_source=share&utm_medium=web2x&context=3), a very cool solution, that should be easily-adapted for CVs, annotated bibliographies, or reading lists. 
This solution should also work in the `csl` and `natbib` export processors:

```org
#+title: CV
#+cite_export: biblatex 
#+bibliography: /path/to/my.bib

Some text here. [cite/n:@*]

#+print_bibliography:
```