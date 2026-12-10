---
openawf: 0.1.0
version: 1.2.3
summary: Review a diff against its request.
output:
  outcomes:
    pass:
      type: object
      properties:
        diff: { type: string }
      required: [diff]
    changes:
      type: object
      properties:
        notes: { type: array, items: { type: string } }
      required: [notes]
---
# Review

Read the diff against the request. Emit `pass` when it is correct and
complete. Otherwise emit `changes` and return a list of review notes.
