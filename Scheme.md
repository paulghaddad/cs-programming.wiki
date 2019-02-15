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

### `lambda`

`lambda` is used to create procedures in the same way as `define`, except no name is specified for the procedure:

```
(lambda ((formal parameters)) (body))

(lambda (x) (+ x 4))
```

The only difference is that the procedure has not been associated with any name in the environment. In fact, they are equivalent:

```
(define (plus4 x) (+ x 4)) ~ (define plus4 (lambda (x) (+ x 4)))
```

And a `lambda` is used anywhere a defined procedure can be used:

```
(plus4 4) ~ ((lambda (x) (+ x 4)) 4)
```

### `let`

Another use of `lambda` is in creating local variables in procedures.

```
(let (((var1) (exp1)) # (var1) have the value (exp1), etc, in the body
      ((var2) (exp2))
      ...
      ((varn) (expn)))
     (body))
```

A `let` expression is simply syntactic sugar for the underlying `lambda` application:

```
((lambda ((var1)...(varn))
    (body))
 (exp1)
 ...
 (expn))

~

(let (((var1) (exp1))
      ...
      ((varn) (expn)))
     (body))
```

Furthermore, the scope diagrams below make it clear that the values of the bound variables are calculated _outside_ the scope of the variables themselves (the body of the `let`).

![Scope Diagrams](https://github.com/paulghaddad/cs-programming/blob/master/etc/scope-diagrams.png)

## Debugging

### Printing a session transcript with a trace

```
(transcript-on "lab1")
(load "pigl.scm")
(pigl ’scheme)
(trace pigl) ;;; you can specify which procedures to trace
(pigl ’scheme)
(transcript-off)
(exit)
```

After the above commands, you'll find a file, `lab1`, with the transcript.
