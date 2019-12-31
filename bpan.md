# `bpan` - Brownian Stereo Panning

Apply Brownian Stereo Panning to Event Stream.

## Examples

```lisp
(s 'some ()
  (bpan beat)
  (cyc 'beat "bd ~ ~ ~ sn ~ ~ ~"))
```