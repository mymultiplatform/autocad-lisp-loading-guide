# AutoCAD AutoLISP Loading Guide

This repository explains the safest way to run a custom AutoLISP command in AutoCAD without pasting a full multi-line `defun` into the normal command box.

Not the whole AutoLISP code directly into the normal command box — AutoCAD's command line usually won't handle a multi-line `defun` paste nicely.

Use one of these instead:

## Best method: save as `.lsp`

1. Open Notepad.
2. Paste the LISP code.
3. Save as:

```text
DEL2IN.lsp
```

4. In AutoCAD, type:

```text
APPLOAD
```

5. Load `DEL2IN.lsp`.
6. Then type:

```text
DEL2IN
```

## Quick paste method

You *can* paste a **single-line** LISP expression into the command line, but it is ugly.

For example, this can be pasted directly:

```lisp
(defun c:DEL2IN (/ ss i e d p1 p2 l c)(setq c 0 ss (ssget "_X" '((0 . "LINE"))))(if ss (progn (setq i 0)(while (< i (sslength ss))(setq e (ssname ss i) d (entget e) p1 (cdr (assoc 10 d)) p2 (cdr (assoc 11 d)) l (distance p1 p2))(if (<= l 2.0)(progn (entdel e)(setq c (1+ c))))(setq i (1+ i)))(princ (strcat "\nDeleted " (itoa c) " line(s) 2 inches or shorter.")))(princ "\nNo LINE objects found."))(princ))
```

After pasting that, press Enter. Then run:

```text
DEL2IN
```

But honestly, the `.lsp` file method is way cleaner.

## Example file

This repository also includes a ready-to-load example file:

- [`DEL2IN.lsp`](./DEL2IN.lsp)

## Important warning

Test it on a copy first, because it will delete **all LINE objects** in the drawing that are `2` drawing units or shorter.
