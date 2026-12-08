---
name: Dataset fact-verification rigor and title conventions
description: Lessons from the user's hand-edit diff of biology.json — concrete fabrication/arithmetic errors caught, and the corrected title style.
---

**Titles:** use the literal name of the work in quotes with its author ("Lamarck's \"Philosophie Zoologique\"", "Das Keimplasma by Weismann") or a plain technical descriptor of the finding ("Discovery of bacterial transformation", "Metchnikoff discovers phagocytosis"). Do not write narrative/cinematic headlines ("X watches Y", "X draws a wall around Y", "Scientists starve rather than eat Y") — that framing belongs only inside body-text openings, never in the title itself. This refines (does not replace) general vivid-writing guidance: titles specifically must stay literal.

**Why fact-checking failed before, concretely (so the failure mode is recognizable):**
- Invented causal biography not tied to the cited event: dramatized Metchnikoff's move to Sicily as recovery from his wife's death/his own suicide attempts — that belonged to a different period of his life. The real trigger was the 1881 assassination of Alexander II and the unrest/crackdown that followed at Odessa University.
- Conflated two separate publications by the same person into one event: described Oparin's major monograph as "a short book" dated 1924. The 1924 pamphlet and the 1936 monograph ("The Origin of Life on Earth") are different works; the foundational one is the 1936 monograph, which also shifts every downstream "N years later" calculation (Haldane's hypothesis is 1929, not "a few years later"; Miller-Urey is 17 years later, not "three decades").
- Dropped a known co-recipient: omitted Paul Ehrlich as Metchnikoff's co-winner of the 1908 Nobel Prize.
- Repeated a popularized-but-superseded detail instead of checking current scholarship: wrote Wallace's 1858 letter was sent from Ternate; more careful modern sources place him on Halmahera.
- Vague time-hedges ("a few years later", "three decades later") were masking unchecked arithmetic — when a precise gap can be computed from two known dates, compute and verify it instead of hedging.

**Why:** the user's complaint was explicit: residual narrative "AI-slop" aside, the deeper problem was fabricated/merged facts and unchecked numbers, and inaccurate historical datasets undermine the whole point of the project ("if our data library won't be accurate with facts, people wouldn't believe the descriptions").

**How to apply:** before finalizing any historical-event description, (1) verify each date, co-discoverer/co-recipient, and named work against a real source rather than memory, (2) if a person has multiple works/publications on the same topic, confirm which one actually matches the claimed date and scope rather than merging them, (3) compute any "N years/decades later" claim from the two actual dates instead of writing a rounded hedge, (4) prefer the literal/technical title style above.
