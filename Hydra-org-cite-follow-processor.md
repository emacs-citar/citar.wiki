![image](https://user-images.githubusercontent.com/1134/143768807-7ba4aced-a641-4577-af95-2f6bbb71ea23.png)

If you would rather not use `embark-act` in the buffer, and prefer hydra, here's how you can create such a processor.

```elisp
;;; citar-hydra.el --- Cache functions for citar -*- lexical-binding: t; -*-
(require 'org-element)
(require 'pretty-hydra)
(require 'oc)
(require 'citar)
(require 'citar-org)

(declare-function 'org-cite-register-processor "ext:oc")
(declare-function 'citar--library-file-action "ext:citar")
(declare-function 'citar-open-note "ext:citar")
(declare-function 'citar-get-entry "ext:citar")


;; define some interactive functions for the hydra

(defun citar-hydra-open-entry ()
  "A hydra interface to 'citar-open-entry'."
  (interactive)
  (citar--open-entry (citar-key-at-point)
                     (citar--bibliography-files)))

(defun citar-hydra-open-note ()
  "A hydra interface to 'citar-open-notes'."
  ;; REVIEW needs generalization to work with new note API
  (interactive)
  (let ((key (citar-key-at-point)))
    (citar-open-notes (list key))))

(defun citar-hydra-open-library-file ()
  "A hydra interface to 'citar--library-file-action'."
  (interactive)
  (let* ((key (citar-key-at-point))
         (entry (citar-get-entry key)))
    (citar--library-file-action (list (cons key entry)) 'open)))

(defun citar-hydra-open ()
    "A hydra interface to 'citar-open'."
  (interactive)
  (let* ((key (citar-key-at-point))
         (entry (citar-get-entry key)))
    (citar-open (list (cons key entry)))))

;; hydra definition

(pretty-hydra-define citar-hydra-menu
  (:title "Reference" :color teal :quit-key "q" :idle 0.5)
  ("Open Related"
   (("o" citar-hydra-open "files or links")
    ("n" citar-hydra-open-note "notes")
    ("e" citar-hydra-open-entry "BibTeX entry")
    ("f" citar-hydra-open-library-file "library files"))

   "Edit"
   (("i" citar-insert-edit "insert or edit")
    ("d" citar-org-delete-citation "delete" :color red))))

;; org-cite follow procesor definition

;;;###autoload
(defun citar-hydra-follow (datum _)
  "Org-cite-follow function to use a hydra menu for citar.
DATUM is the org element."
  (when (null datum) (setq datum (org-element-context)))
  (if (eq 'citation-reference (org-element-type datum))
      (citar-hydra-menu/body)))

;;;###autoload
(org-cite-register-processor 'citar-hydra
  :follow #'citar-hydra-follow)

;;; citar-hydra.el ends here
```