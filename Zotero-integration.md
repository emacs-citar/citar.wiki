# Linking from Citar to Zotero

Better BibTeX has a [feature](https://retorque.re/zotero-better-bibtex/installation/preferences/export/) to enable outside linking to an item in Zotero via "select links", which you can then use from the command line like:

```console
❯ xdg-open "zotero://select/items/@citekey"
```

Such a feature is easy to integrate with Citar.

```elisp
(defun citar-link-type-zotero (citekey)
  "Return a Better BibTeX compatible zotero select link."
  (concat "zotero://select/items/@" citekey))

(defun my/open-in-zotero (citekey)
  "Open a reference item in Zotero."
  (interactive (list (citar-select-ref)))
  (let ((link (citar-link-type-zotero citekey)))
    (citar-file-open-external link)))
```