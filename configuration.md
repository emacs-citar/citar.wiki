# Embark

Bind the keymap to `embark-act` like so:

``` elisp
(add-to-list 'embark-keymap-alist '(bibtex . bibtex-actions-map))
```

# Which-key

This variable will configure which-key to sort the bindings so the bibtex-action ones are grouped first.

``` elisp
(setq which-key-sort-order 'which-key-description-order)
```