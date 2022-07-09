If you have one very large library that changes a lot, consider splitting it in two, perhaps with a script like this.


```bash
#!/bin/bash

BIG=library.bib
SMALL=new.bib

# size of small before script actually does anything
MAXSIZE=5000

# Get file size
FILESIZE=$(stat -c%s "$SMALL")

if ((FILESIZE > MAXSIZE)); then
    # when $SMALL reaches a certain size, move its content to $BIG
    cat "$SMALL" >> "$BIG"
    echo "" > "$SMALL"
fi
```