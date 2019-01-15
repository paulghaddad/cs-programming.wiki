# Scheme Notes

## Constructs

### Define a variable

```
(define pi 3.14159)
```

### `cond`

```
(define (abs x)
  (cond ((> x 0) x)
        ((= x 0) 0)
        ((< x 0) (- x))))
```

`cond` can also be used with `else`:

```
(define (abs x)
  (cond ((< x 0) (- x))
        (else x)))
```

### `if`

```
(if (predicate) (consequent) (alternative))
```

Example:

```
(define (abs x)
  (if (< x 0)
      (- x)
      x))
```

### Logical composition operations

```
(and (e1) ... (en)) # value of the last one is returned if all are true
(or (e1) ... (en)) # first value that's true is returned
(not (e))
```

## Printing a session transcript with a trace

```
(transcript-on "lab1")
(load "pigl.scm")
(pigl ’scheme)
(trace pigl)
(pigl ’scheme)
(transcript-off)
(exit)
```

After the above commands, you'll find a file, `lab1`, with the transcript.
