---
layout: article
title: "Using AI to Check an Engineer's Work"
description: "Artificial intelligence can be used to find inconsistencies in a submittal package. In this application the program makes no design decisions, and an engineer reviews every item it reports."
related:
  - "ai-toolkit"
  - "sap2000-ai-tool"
service_page: "/structural-engineering/"
---

Artificial intelligence (AI) can be used in engineering to produce something, such as a model, a calculation, or a drawing. I have written about [the tools I built](/articles/sap2000-ai-tool/) for that purpose. I also use AI in a second way in my [structural engineering work](/structural-engineering/). In that use the AI program only checks a design that an engineer has already produced.

## Finding mistakes in a submittal package

A submittal package that arrives for review typically contains a set of drawings, a capacity analysis, and the supporting documents, and a large part of my review is verifying that these documents agree with one another. I check that the support type called out in the analysis matches the support type shown on the drawings, that the code edition referenced in one place matches the edition used in another, that the stated capacities exceed the demands, and that each member is described the same way everywhere it appears.

A mismatch in any of these items is an ordinary inconsistency, and it can cause real problems in a submittal package. A human reviewer can miss one when the package is a hundred pages long and the two conflicting statements are on pages twelve and eighty-seven.

## Why AI is suited to consistency checking

AI is well suited to this task because the task involves no design decisions. Reading a large, detailed document in full and identifying the places where it contradicts itself is literal cross-referencing work, and an AI program is good at finding such contradictions. Used this way, the program reports discrepancies for a human to examine, and each item it reports is a question of this form: "This number here does not seem to match that number there. Is that intended?"

I use the program as a second reader that reads the entire package and compares statements on widely separated pages. Using the program makes my review more thorough. The program makes no engineering decisions, and I remain the engineer of record.

## Why checking is a lower-risk use of AI

The risk in using AI to produce engineering work is that an AI program will produce a wrong result that appears correct and that a human will accept it. In a checking role, the program audits a design that a human has already made, and a human reviews every question that the program raises. If the program reports a discrepancy that is not an error, the reviewer needs only a few minutes to confirm that and dismiss the item. If the program reports a real inconsistency, the reviewer has found an error that would otherwise have been issued with the package.

In my practice I use AI in both ways. I use it to produce engineering work, with [verified tooling and a licensed engineer reviewing every result](/articles/ai-toolkit/), and I use it to check submittal packages. If the idea of AI in engineering concerns you, I can show you the checking work first.
