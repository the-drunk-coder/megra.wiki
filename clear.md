# `clear` - Clear Session

Stops and deletes all or some present generators.

## Examples

```lisp
(clear) ;; stop everything and clear the current state

(clear 'gen1 ... 'genN) ;; selectively stop generator and clear state
```