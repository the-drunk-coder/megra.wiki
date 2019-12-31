# `always` - Event Stream Modificator

Applies an event stream modificator with probability one.

## Parameters

* modificators (list)

## Syntax

```lisp
(always <modificators>)
```

## Examples

Always apply reverb to events:

```lisp
(s 'some ()
  (always (rev 0.1))
  (cyc 'beat "bd ~ ~ ~ sn ~ ~ ~"))
```