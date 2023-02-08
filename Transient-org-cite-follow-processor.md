![image](https://user-images.githubusercontent.com/1134/143768807-7ba4aced-a641-4577-af95-2f6bbb71ea23.png)

If you would rather not use `embark-act` in the buffer, and prefer `hydra` or `transient`, here's how you can create such a processor; this example using transient (though the screenshot above is using `pretty-hydra`).

```elisp

;;; citar-menu.el --- Description -*- lexical-binding: t; -*-
;;
;;; Code:
(require 'org-element)
(require 'transient)
(require 'citar)
(require 'citar-org)

;; First, create at-point functions for the key commands.
;; A hydra would use the same functions.

(defun citar-menu-open-entry ()
  "A hydra interface to 'citar-open-entry'."
  (interactive)
  (citar--open-entry (citar-key-at-point)))

(defun citar-menu-open-note ()
    "A hydra interface to 'citar--open-note'."
  (interactive)
  (let ((key (citar-key-at-point)))
    (citar-open-notes (list key))))

(defun citar-menu-open-library-file ()
  "A hydra interface to 'citar--library-file-action'."
  (interactive)
  (let ((key (citar-key-at-point)))
    (citar-open-files (list key))))

(defun citar-menu-open ()
    "A hydra interface to 'citar-open'."
  (interactive)
  (let ((key (citar-key-at-point)))
    (citar-open (list key))))

;; Next, create the transient menu definition.

(transient-define-prefix citar-menu-transient ()
  ["Reference(s)\n"
   ["Open"
    ("f" "library files" citar-menu-open-library-file)
    ("e" "BibTeX entry" citar-menu-open-entry)
    ("n" "notes" citar-menu-open-note)
    ("o" "files or links" citar-menu-open)]

   ["Edit"
    ("i" "Insert or edit" citar-insert-edit)
    ("d" "Delete key/citation" citar-org-delete-citation)]])

;; Finally, create and register the org-cite processors.

(defun citar-menu-follow (&optional datum _)
  "Follow function to use a hydra for citar.
DATUM is the org element."
  (interactive)
  (when (null datum) (setq datum (org-element-context)))
  (if (eq 'citation-reference (org-element-type datum))
      (citar-org-citation-reference/body)))

(defun citar-menu-transient-follow (&optional datum _)
  "Follow function to use a transient menu for citar.
DATUM is the org element."
  (interactive)
  (when (null datum) (setq datum (org-element-context)))
  (if (eq 'citation-reference (org-element-type datum))
      (citar-menu-transient)))

;;;###autoload
(org-cite-register-processor 'citar-transient
  :follow #'citar-menu-follow)

(org-cite-register-processor 'citar-transient
  :follow #'citar-menu-transient-follow)

(provide 'citar-menu)
;;; citar-menu.el ends here
```
