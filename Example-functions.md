## pdf-tools integration

### Search contents of PDFs

If you run this and select candidates, this will pass the list of any associated PDF files to pdf-tools to search across all of them.

![image](https://user-images.githubusercontent.com/1134/145481202-54a8f70c-0654-4f0b-ac24-e0f2ca6a4107.png)

```elisp
(defun ex/citar-search-pdf-contents ()
  ;; from localauthor
  "Search pdfs."
  (interactive)
  (let* ((refs (citar-select-refs))         
         (files (citar-file--files-for-multiple-entries refs citar-library-paths '("pdf")))
         (string (read-string "Search string: ")))
    (pdf-occur-search files string t)))
```