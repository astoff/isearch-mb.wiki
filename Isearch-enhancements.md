## Auto-wrap (Emacs ≤ 27)

In isearch, if you search forward, and there's no match, you have to hit `C-s` again to let it search from the beginning (called "wrap"). This advice makes it wrap automatically:

```elisp
;; Ref: https://stackoverflow.com/questions/285660/automatically-wrapping-i-search/36707038#36707038
(define-advice isearch-search (:around (fn) auto-wrap)
  "Auto-wrap for isearch commands."
  (funcall fn)
  (unless isearch-success
    ;; `isearch-repeat' calls `isearch-search'.  We need to use the unadvised
    ;; version, or when the wrapped search also fails, it will call
    ;; `isearch-repeat' in turn and reach max callstack depth.
    (cl-letf (((symbol-function 'isearch-search)
               (ad-get-orig-definition #'isearch-search)))
      (isearch-repeat (if isearch-forward 'forward 'backward)))))
```

**Note:** In Emacs 28, there is a customization variable `isearch-wrap-pause` to control this behavior.

## Case fold info in isearch-mb prompt

This advice makes isearch-mb prompt show `[Case Fold]` when case fold is on:

```elisp
(define-advice isearch-mb--update-prompt (:around (fn &rest args) show-case-fold-info)
    "Show case fold info in the prompt."
    (cl-letf* ((isearch--describe-regexp-mode-orig
                (symbol-function 'isearch--describe-regexp-mode))
               ((symbol-function 'isearch--describe-regexp-mode)
                (lambda (regexp-function &optional space-before)
                  (concat (if isearch-case-fold-search "[Case Fold] " "")
                          (funcall isearch--describe-regexp-mode-orig
                                   regexp-function space-before)))))
      (apply fn args)))
```

See also https://github.com/astoff/isearch-mb/pull/19

## Fix lazy-count info for Emacs < 28

For Emacs 27 or earlier, when starting a search, the lazy count info shows `0/total-count`. After `isearch-repeat-forward/backward`, the current count becomes non-zero.

This is a dirty hack that fixes it. Use it at your own risk!

```elisp
(when (version< emacs-version "28")
  (define-advice isearch-lazy-highlight-buffer-update (:around (fn &rest args) fix)
  "Fix the problem of current count being 0 when starting the search."
  (cl-letf* ((my-opoint nil)
             (window-group-start-orig (symbol-function 'window-group-start))
             ((symbol-function 'window-group-start)
              (lambda (&optional window)
                (setf my-opoint (point))
                (funcall window-group-start-orig window)))
             (gethash-orig (symbol-function 'gethash))
             ((symbol-function 'gethash)
              (lambda (key &rest args)
                (if (integerp key)
                    (apply gethash-orig my-opoint args)
                  (apply gethash-orig key args)))))
    (apply fn args))))
```

See also https://github.com/astoff/isearch-mb/issues/20