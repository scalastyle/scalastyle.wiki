This page contains proposed rules for Scalastyle, for the category Types

# Types

## Type Annotation
Checks that types are annotated with the colon in the correct place
This passes:
`def method(): Int = 1`
This fails
`def method() : Int = 1`
Rationale: This is standard behaviour in the scala library, and avoids confusion in certain circumstances.
