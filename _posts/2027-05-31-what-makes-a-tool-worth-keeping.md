---
layout: article
title: "What Makes a Tool Worth Keeping"
description: "I do not rely on a script that ran once and gave a correct answer until I have rebuilt it as a tool. A tool worth keeping has its assumptions written down, its known failure modes handled in its code, and a verification step built in. This article describes the test I apply before building a tool."
related:
  - "ai-toolkit"
  - "legacy-calc-sheets"
service_page: "/sap2000-ai-automation/"
---

Most automation in engineering starts as a script written to finish one task on one project. The script reads a results file, reformats a table, or generates fifty variants of an input file. The script runs and gives a correct answer, and the project proceeds. Sometimes that script is saved and reused on later projects until people rely on it, although no one has decided that it is suitable for use beyond the original project.

This article describes the difference between the script and the tool, and the test I apply before I build a tool.

## A script that worked once

A script written for one project depends on the conditions of that project without stating them. It assumes the units the analysis used, the naming convention of that model, the version of the program that wrote the output, and the order of the columns in a results file. On the project it was written for, every one of those assumptions was true, and the script gave a correct answer.

On the next project, some of those assumptions are false, and the script usually still runs. It reads the wrong column, or converts units that were already converted, and produces a table of numbers that look reasonable. Because the script gives no error message, an engineer may use that table without knowing that it is wrong. A script reused outside the project it was written for is a common source of that kind of wrong answer.

A script of that kind is useful for the project it was written for. After the project, I keep it as a record of what was done, and I do not rely on it again without rebuilding it.

## Three properties of a tool I keep

A tool that I keep has three properties.

Its assumptions are written down. The units it expects, the program versions it has been checked against, the range of inputs it is valid for, and the conditions under which it stops without running are stated in the tool itself, where a person reading it or using it will see them. In [Running an Old Calculation Sheet Without Changing It](/articles/legacy-calc-sheets/), I described establishing the valid range of an old calculation sheet by running it across its inputs. A tool should state that range from the start and should stop when it is given an input outside that range.

Its known failure modes are handled in its code. Every program and file format has behaviors that an experienced user knows and that a new user discovers only through a wrong result. The plane frame program I use, EngiLab Frame.2D, writes a text input file in which a name line may legitimately be empty, and an empty name line looks the same as a section separator. A person who edits the file by hand and mistakes one for the other shifts every field after it into the wrong position. I can build a tool to handle that case correctly every time, including when I am fatigued. Once I have found a behavior of this kind, I write the handling for it into the tool so that I do not have to remember it on each project.

It has a verification step built in. A tool that produces analysis results also produces the evidence that those results are consistent: the sum of the reactions compared with the sum of the applied loads, a value read back from the program's own display compared with the value extracted from its output file, and a result compared with a hand calculation at one point in the range. When the check fails, the tool reports the failure and stops. The check gives me something specific to examine when I review the results.

## The test before building anything

Before I build anything that I intend to keep, I answer three questions.

The first question is how many times the tool will run. A task done once is usually faster by hand, and building a tool for it takes more time than the tool saves. A task that repeats on every job of a certain type, or a study that needs hundreds of runs, can justify the effort of documenting assumptions and building checks. I have to estimate the number of runs realistically, because it is easy to overestimate how often a task will recur.

The second question is what happens when the tool is wrong. A tool that formats a table for my own reference can be wrong without much consequence, because I will notice the error. A tool that generates the input for a structural analysis, or the numbers in a report that I sign, can produce an error that affects a structure and the people who use it. The more serious the consequence, the more verification the tool needs before I can use it, and some tasks would need so much verification that doing them by hand is safer.

The third question is who besides me needs to trust the output. If I am the only reader of the result, my own checking may be enough. If the result goes to a client, a plan reviewer, or another engineer, the tool has to produce output that they can check without knowing how the tool works. That usually means the tool writes its inputs, its assumptions, and its checks into its output, so that the reader sees the same evidence I see.

## Ideas that fail the test

Some ideas fail the test on the first question. A task that seemed repetitive proves to differ every time in ways that require judgment, so a tool would need as much attention per use as doing the work directly.

Some ideas fail on the second question. If I cannot read a program's output reliably, or cannot check its results independently, I would have to verify those results completely by other means, and the tool would then save no work.

Some ideas fail during building. A tool can work on the examples it was written against and then fail on the first real job, because the real input contains a case I did not anticipate. When that happens repeatedly, I conclude that the problem has more variety than the tool can cover, and I return to doing the work by hand through the program's own interface.

The tools described in [Beyond SAP2000: Building an AI Toolkit Across the Whole Deliverable](/articles/ai-toolkit/) and the articles after it passed this test. I direct each tool, I check each tool's results before they are used, and I remain professionally responsible for every deliverable that uses them. For that reason, the verification step is part of every tool I keep. Building and maintaining those tools is part of my [analysis automation practice](/sap2000-ai-automation/).
