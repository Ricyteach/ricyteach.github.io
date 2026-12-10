---
layout: article
title: "Teaching a Language Model the LPile Input Format"
description: "The LPile input format is unusually difficult: custom floating-point conventions, inconsistent field separators, and required typographical errors. This article describes teaching a language model to produce it."
related:
  - "sap2000-ai-tool"
  - "cande-editor"
service_page: "/sap2000-ai-automation/"
---

When I wrote about building [an artificial intelligence tool that writes SAP2000 models](/articles/sap2000-ai-tool/), the central point was that a language model is good at producing structured text but does not know any particular program's input format. Teaching a language model one format reliably is difficult, slow work that requires thorough knowledge of both the software and the language model. SAP2000 was the first program for which I needed to do that work.

## LPile, and why its input format is unusually difficult

LPile analyzes laterally loaded piles and drilled shafts. It is the standard program for that analysis. Like many standard engineering programs it is old, and its text input format has accumulated decades of peculiarities. The SAP2000 format is strict, and the LPile format is more difficult to produce.

Three examples show the difficulty. Numbers are written in a floating-point style that standard programming libraries do not produce by default, so a program that writes the file cannot print a value in the default way. The way fields are separated changes from one block of the file to the next, so a parser that works for one section corrupts another section without any warning. In at least two places the file has to contain the program's own spelling mistakes exactly, because the software requires them and rejects the corrected spelling.

None of these rules is in any language model's general knowledge, and an error in any of them produces a file that LPile either does not load or reads incorrectly.

## Why each new format takes as much work as the first

Each format has its own rules, conventions, and failure modes, so building a tool for a new program requires as much work as building the first tool did. The only way to obtain a tool that produces valid files every time is to repeat the slow cycle that I went through for SAP2000: generate a file, test it against the real software, find precisely where it failed, correct the tool, and repeat for as long as necessary. I use the same method for each format, and my experience with the ways language models fail also applies to each new format and helps me find the errors.

Finding those errors is necessary because the language model will produce a file that looks reasonable, contains no warning, and is wrong in a way that changes the result. An engineer who cannot read LPile output and recognize a physically implausible result should not automate its input. I am able to recognize an implausible result in LPile output, so I can check what the tool produces. Every result that the tool helps produce goes through the same review as any other analysis of mine, and I am responsible for the outcome.

## The third format

LPile is the third difficult format I have taught a language model to produce, after SAP2000 and the CANDE work behind my [buried-structure preprocessor](/articles/cande-editor/). I now offer this work as a regular capability of my practice. If preparing input files in an old format takes a large share of the time in your office, the preparation can often be automated by someone who understands both the software and the language model well enough to do it safely. Few people have both kinds of knowledge, and I want to do more of this work. The page about my [analysis automation practice](/sap2000-ai-automation/) describes the service.
