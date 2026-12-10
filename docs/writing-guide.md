# Writing guide for articles

Read this guide before writing or editing any article. It adds to the language rules in `CLAUDE.md` and does not replace them. The rules in `CLAUDE.md` and the checks in `docs/check-articles.py` catch banned words and a few sentence shapes. This guide covers the problems that a word list cannot catch.

In December 2026 an audit of all fifty articles found that every article broke these rules, although every article passed the checker. Almost half were rated severe. Each section below describes a pattern that the audit found repeatedly, with an example from the articles and a plain rewrite.

## The standard

Write the way an engineer writes a specification or a letter. Each sentence is a plain, complete statement in first person singular, and it says who does what. Use the full technical term. Each word is used in its literal sense. Plain writing still has to read well, so use connected sentences of ordinary and varied length. A string of short declarations does not meet this standard.

## Patterns to remove

### Closing-line sentences

The most common problem was a short, quotable sentence at the end of a paragraph or section that restates the paragraph as a slogan or a moral. If a sentence would sound good as the last line of a speech, rewrite it. End the paragraph on the last fact or requirement. If the closing sentence only restates the paragraph, delete it.

- Before: "The automation builds the file. The engineer decides whether to believe it."
- After: "The tool writes the input file, and I review the analysis results."
- Before: "Part of the value of asking is finding out you do not need to spend the money."
- After: "If I review your project and find that this analysis is not needed, I will tell you so."

### Contrast reframes in every shape

The rule in `CLAUDE.md` against "X, not Y" also covers these forms:
- the contrast split across two sentences ("The problem was never the model. It was the loads.")
- "That sounds easy. It was not."
- "rather than" used to set up a reversal
- "less X than Y"
- "no longer X"
- the two-sentence pair that sets the tool against the engineer ("The tool does the assembly. The engineering stays human.")

State what is true and stop. When the tool and the engineer both act, write one sentence with the engineer as the subject.

- Before: "The cracks do not interrupt the strain. They interrupt the stress."
- After: "In the cracked concrete the stress is zero, and the strain profile remains linear and continuous through the cracked region."

### Personification

Software, codes, documents, drawings, soil and concrete do not know, care, ask, refuse, get tired, wait, decide or tell. Say what the engineer, the program or the material physically does.

- Before: "the concrete does not care how thick the bolt is"
- After: "concrete breakout governs, and the breakout strength does not depend on the anchor diameter in tension"
- Before: "A machine reading for contradictions does not get tired on page sixty."
- After: "The program applies the same comparison to every page of the submittal."

### Figurative verbs and nouns

Beyond the words that `CLAUDE.md` and the checker list, the audit found these used figuratively: lives, sits, feeds, drives, decides, points to, catches, the hard part, the easy half, downstream, worth its cost, cheap, expensive, along for the ride, only as good as, a story for another article, and "the list" used as a running figure. Use literal verbs such as "is stored in", "is located", "is used as input to", "operates", "determines" and "indicates".

### Fragments and clipped sentences

Write every sentence with its verb and its object. "Two reasons.", "It was not.", "Sometimes they can." and "Speed, without a quality penalty." are not acceptable. A list of fragments becomes either one complete sentence or a bulleted list introduced by a complete sentence.

### Implied verbs and objects

"until it does", "So does the soil.", "and readings across each room can." Repeat the words.

### Requirements without an actor

Never phrase a specific requirement as a general truth. "The anchor layout should be agreed before the slab is placed" becomes "The tank supplier and the foundation engineer should agree on the anchor layout before the contractor places the slab." Name only a party that the facts support.

### Tag clauses for effect

"which is the whole point of the program", "and that is the job", "which is most projects". End the sentence before the tag. If the tag contains a fact, make the fact its own sentence.

### Rhetorical questions

Do not ask a question in order to answer it, including in titles and headings. "When Do You Actually Need PLAXIS?" became "When a Project Needs PLAXIS".

### Casual titles and headings

Titles and headings are plain statements of the subject. "How a Pile Resists a Sideways Shove" became "How a Pile Resists Lateral Load". "When the Dirt Is Not Good Enough" became "Ground Improvement for Sites with Poor Soil".

### Other items

- Use the full technical term: "achieve the minimum installation torque", and not "reach torque".
- Use two sentences in place of one sentence joined by a semicolon.
- Do not use stacked triplets for rhythm ("The model converges. The plots look correct. The member checks report ratios.").
- Do not refer to something discussed earlier by a shortened name. Write "the language model" or "the SAP2000 structural model" in full wherever "the model" could mean either.

## Do not invent facts while fixing style

When a sentence is rewritten for plain language, the rewrite must not add a duration, a count, a ratio, a number of years, a code section, a recommendation or a party that the original did not state. If a sentence contains only rhetoric, delete it. If it contains a fact, keep the fact in plain words.

## Technical statements

Several technical statements that had been published were wrong or imprecise, and the language audit found them only by chance. Before publishing, check every technical claim against the governing standard. Pay particular attention to claims that a check is "never" needed, that a code "requires" a design choice, or that one effect understates "both" parts of a load.

## Checking an article before it is published

1. Run `python3 docs/check-articles.py` and confirm that it reports no findings.
2. Read the article once only for the patterns in this guide. Read the last sentence of every paragraph and every section and ask whether it is a closing line written for effect.
3. For a revision of an existing article, compare it with the previous version and confirm that no technical claim was added, removed, weakened or strengthened.
4. Where possible, have a reviewer who did not write the article perform steps 2 and 3.
