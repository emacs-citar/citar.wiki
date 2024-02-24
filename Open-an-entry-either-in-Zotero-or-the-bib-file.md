It is possible to configure `citar-open-entry-function` so that it uses `citar-open-entry-in-zotero` instead of the default `citar-open-entry-in-file` (https://github.com/emacs-citar/citar/issues/736). 

If you want to be able to access both options, you can add an action to the `citar-embark-map`: `(define-key citar-embark-map (kbd "z") #'citar-open-entry-in-zotero)` for example in the `citar-embark` `use-package`form:
```
(use-package citar-embark
  :after citar embark
  :ensure t
  :no-require
  :config 
  (citar-embark-mode)
  (define-key citar-embark-map (kbd "z") #'citar-open-entry-in-zotero)
  )
```

Now `e` will open the entry in the bib file and `z` in Zotero.