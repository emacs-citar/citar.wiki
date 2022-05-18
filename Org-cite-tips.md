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

# UI config

## A completion UI with latex commands

The default style editing UI should be self-explanatory enough, and I have plans to improve it in time.
But if you're a hardcore latex users who really would prefer to see the natbib or biblatex commands in the completion UI, you can do something like this:

```elisp
(defvar cmd-style
  '(("citet"  . "/t")
    ("citep" . "/")
    ("Citet" . "/t/c")))

(defun my/citar-natbib-style-choose ()
  (let ((choice
          (completing-read "natbib command: " cmd-style)))
    (cdr (assoc choice cmd-style))))
```

![image](https://user-images.githubusercontent.com/1134/169092406-46f48af7-df4b-4c6a-97cd-496f35eb7eb3.png)
