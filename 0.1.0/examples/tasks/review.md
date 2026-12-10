---
openawf: 0.1.0
version: 0.1.0
sha: null
summary: Judge the diff against the guidelines.
effort: high
output:
  outcomes:
    pass:
      type: object
      properties:
        summary: { type: string }
      required: [summary]
    changes:
      type: object
      properties:
        unmet:
          type: array
          items:
            type: object
            properties:
              guideline: { type: string }
              file: { type: string }
              reason: { type: string }
            required: [guideline, file, reason]
      required: [unmet]
---

# Review

Check the diff against each guideline. Emit `pass` when every guideline
is met. Otherwise emit `changes` and return the unmet guidelines with
the lines involved.
