---
layout: article
title: "When the Software Has No Scripting Interface"
description: "Generating a valid input file is one part of automating an analysis. Most standard engineering programs cannot be operated from a script, and some of the results an engineer needs are written only to a printed text report."
related:
  - "teaching-ai-file-formats"
  - "sap2000-ai-tool"
service_page: "/sap2000-ai-automation/"
---

The earlier articles in this series about [SAP2000](/articles/sap2000-ai-tool/) and [LPile](/articles/teaching-ai-file-formats/) addressed the same problem: producing an input file that the program will accept and that represents what the engineer intended. Solving that problem produces an input file, and to obtain results an automated process must also run the program, wait for the program to finish, and read the results from its output. Automating those steps is usually more difficult than producing the input file.

## Why these programs cannot be scripted

Most of the standard software in structural and geotechnical engineering was written for one person at one keyboard who analyzes one model at a time. That was a reasonable design, and for decades it was all that users needed. As a result, these programs have no application programming interface, no scripting language, and no command line option that instructs the program to solve a file and then exit.

A few of the large commercial packages do offer a programming interface, and when one exists I use it. Most of the programs I run do not have one. For those programs, automation means operating the program through its user interface as a person would, and that introduces problems that are unrelated to engineering.

## The specific obstacles

Some of these obstacles are unusual, and none of them is documented in any place where a user would expect to find it.

One analysis program I use does not exit when it finishes. It completes the run, writes its output, and remains open. A simple loop that starts the program and waits for it to exit completes exactly one file and then waits indefinitely. An engineer who does not know this sees the automation work on a single test case and then stop responding the first time it is given a batch of files.

Several programs open a dialog box partway through a run to ask a question that a person at the keyboard would answer without noticing it. With no person present, the dialog box remains open indefinitely, and every later step in the process stops with it. The automation therefore has to detect windows as they appear and respond to them, which is programming work of a different kind from the analysis.

One program accepts the base name of a file and does not accept the full file name. Passing the full name with its extension produces a failure, and the error message does not clearly state the cause. Another program does not start while an interactive session of the same program is open, because its automation server allows only one instance. The automation has to check for that condition and report it clearly. Another program opens a file dialog during the run, and an incorrect response to that dialog can rename the project file that was being analyzed.

Reading the output is a further difficulty. Several of these programs write a structured results file that contains a large amount of information and omits the specific values an engineer needs. The design criteria checks, which state whether the section passes, appear only in the printed text report intended for a human reader. To obtain those values, the automation has to parse a report that was formatted for a printed page, with headers, page breaks, and column alignment that shifts with the magnitude of the numbers.

## What the automation consists of

For each program, the working automation is a short list of plain facts: how to launch the program without a window covering the screen, how to confirm that the run has finished, which dialogs appear and how to answer them, how to close the program so that the next run starts from a known state, and where in the printed report each number is located.

Each of these details is programming work, and each must be correct. A run that fails partway without an error message and leaves an old output file on disk causes the automation to read the results of an earlier run as though they belonged to the current input file. I check for that failure more carefully than for any other. For at least one case in every batch, I verify every value the automation extracts against what the program displays on screen. I do not accept numbers that no person read directly until that comparison has been made.

## The benefit of the automation

The automation allows an engineer to investigate questions that take too much time to investigate by operating the program by hand. When running a model takes ten minutes of the engineer's attention, the engineer runs the model once, with the best estimate of the inputs, and designs to that result. When running a model takes only unattended computer time overnight, the engineer can run fifty models and learn how sensitive the result is to the assumption that was least certain.

With that information the engineer knows how much margin the design has, which is more useful than knowing only that the design works and is more difficult to obtain. A parametric study that would have taken a week of operating the program by hand becomes a batch that I start and leave to run unattended.

The automation can still fail in one specific way. Automation that operates a user interface depends on that interface remaining unchanged, so a vendor update can break it, and every one of these automations has broken at least once. Rebuilding an automation after an update takes a few hours, and I accept that cost because the only alternative is to operate the program by hand for every run.

If your work involves running the same analysis many times with different input values, the automation I describe here is intended for that situation, and it is a large part of my [analysis automation practice](/sap2000-ai-automation/).
