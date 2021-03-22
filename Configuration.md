## UI

The `bibtex-completion-display-formats` variable is your friend. 
See [the docs](https://github.com/tmalsburg/helm-bibtex#customize-layout-of-search-results), but here's an example:

``` elisp
(setq! bibtex-completion-display-formats
  '((t . "${=has-pdf=:1} ${=has-note=:1}	${author:24} ${title:64} ${year:4}")))
```

### Using icons instead of plain-text symbols

#### All-the-icons

TODO

#### Nerd-fonts

TODO

## Embark

Bind the keymap to `embark-act` like so:

``` elisp
(add-to-list 'embark-keymap-alist '(bibtex . bibtex-actions-map))
```
### Easy access to the keybindings from `embark-act`

You have, again, options.

#### Default embark prompter

You can setup the default prompter per the [embark README](https://github.com/oantolin/embark#showing-a-reminder-of-available-actions).

[This commit](https://github.com/oantolin/embark/commit/2324b6d45b7fed2f9d9a7f22d60250fca5a7903f) also adds an option to use prefix completion.

#### Which-key

This variable will configure which-key to sort the bindings so the bibtex-action ones are grouped first.

``` elisp
(setq which-key-sort-order 'which-key-description-order)
```

### tablist-mode

For marking candidates in the `embark-collect` buffer. 
TODO Still need code to bind this to embark.

### ` embark-collect-direct-action-minor-mode`

This allows you to bypass the `embark-act` command and invoke actions directly within a collect buffer.