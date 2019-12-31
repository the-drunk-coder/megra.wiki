# `chain` - Create Event Processor Chain

Creates an event processor chain without dispatching it to sink.

## Parameters

* name - chain name
* generators - event generators

## Syntax

```lisp
(chain '<name> () 
  <generators>)
```

## Example

```lisp
;; first define a chain
(chain 'some ()
  (always (rev 0.1))
  (nuc 'violin (violin 'a3)))
  
(s 'some ()) ;; dispatch to sink later  
```