---
# TEMPLATE - files starting with "_" are ignored by Jekyll.
# To add a note: copy this file into _notes/, rename it (e.g. state-space-models.md),
# remove the "_" and fill in the fields below.
title: "State-space models"
topic: Controls            # Controls | Mathematics | Physics | Robotics (list in _config.yml -> note_topics)
date: 2026-12-01
pdf:                       # optional, e.g. /files/notes/state-space-models.pdf
pdf_only: false            # true = list only the PDF (no web page body needed)
draft: false               # true hides the note from the Notes page
---

Write the note in Markdown. Equations are rendered with MathJax:

- inline: \\( \dot{x} = Ax + Bu \\)
- display:

$$
G(s) = C(sI - A)^{-1}B + D
$$

Code blocks work too:

```matlab
A = [0 1; -2 -3];
eig(A)
```
