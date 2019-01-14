# Scheme Notes

## Constructs

### Define a variable

```
(define pi 3.14159)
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
