## Emacs

This is a suitable `.dir-locals.el` file to work on this project.

```elisp
;;; Directory Local Variables            -*- no-byte-compile: t -*-
;;; For more information see (info "(emacs) Directory Variables")

((nil . ((indent-tabs-mode . nil)))
 (lua-mode . ((lua-indent-level . 2)
              (outline-regexp . "--\\(\\*+\\)")))
 ("data/" (nil . ((fill-column . 78))))
 (auto-mode-alist . (("\\.tags\\'" . lua-mode)
                     ("\\.texlua\\'" . lua-mode)
                     ("\\.rockspec\\'" . lua-mode))))
```
