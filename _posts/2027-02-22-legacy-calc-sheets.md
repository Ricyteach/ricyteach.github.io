---
layout: article
title: "Running an Old Calculation Sheet Without Changing It"
description: "Many engineering offices rely on a calculation sheet that was built years ago by an engineer who has since left, and that nobody is willing to modify. This article explains how such a sheet can be read, run with new inputs, and run across a range of inputs without rebuilding it."
related:
  - "calculator-as-deliverable"
  - "running-legacy-software"
service_page: "/sap2000-ai-automation/"
---

Many engineering offices rely on a calculation sheet, usually written in a mathematics package or a spreadsheet, that was built a decade ago by an engineer who has since left the firm. The results of the sheet have been correct on the projects for which the office has used it, and the engineers in the office have checked it against hand calculations and against real projects many times. Nobody in the office fully understands how it works anymore, and nobody is willing to change it and risk introducing an error that is discovered later.

The office therefore continues to use the sheet without modification. An engineer opens it, changes one input, copies the answer into a report, and closes it again.

## Why rebuilding the sheet is usually a mistake

An engineer who encounters a sheet of this kind usually wants to rewrite it in a modern program, with documentation. In most cases a rewrite is the wrong first step.

The arithmetic of the old sheet can be reproduced in an afternoon, so the value of the sheet to the office is its validation against real projects over years of use. Each time a project later confirmed an answer from the sheet, and each time an engineer found a case that needed a correction and made the correction, the office gained confidence in the sheet. A new implementation has no comparable record, and a comparable record cannot be established quickly.

A rewritten sheet has not been validated when it is first written. The only way to establish that the new version agrees with the old one is to run both across many inputs and compare the results. That comparison requires running the old sheet many times, and running the old sheet many times is difficult without automation.

The first thing the office needs is a way to read the existing sheet and run it repeatedly.

## Reading a sheet without opening it

A calculation sheet stored in a structured file format can be read directly from the file. Its contents are available without running the software, without a license, and without the application opening a window on the screen.

The first use of reading the file is an inventory of the sheet: its inputs, the quantities it computes, and which values are entered and which are derived. Separating entered values from derived values takes the most work, because in most of these file formats an entered value and a computed value look similar. To separate them, the automation has to locate the structure in the file that defines each value, because the displayed numbers do not show which values are inputs. If a derived value is mistaken for an input and edited, the sheet either produces an error or, which is worse, becomes inconsistent without any warning.

Once the inventory exists, an engineer can find out what the sheet assumes without opening it, and the inventory is in a form that can be included in a report.

The second use is comparison. Two versions of a sheet, saved a few years apart under slightly different names, can be compared directly to identify what changed between them. The need to identify changes between versions arises often, and otherwise an engineer has to open both versions and compare them by eye.

## Changing an input and recomputing

Reading the file does not change the sheet. Recalculating the sheet requires running the software, and at that step the [difficulties of controlling a program that has no scripting interface](/articles/running-legacy-software/) apply again.

For the mathematics package I use most, the automation server allows only one instance, so it will not start while an interactive session is open. That behavior is a designed limitation of the program. The automation has to detect the condition and report it plainly, because otherwise an engineer could mistake the failure for an error in the sheet. When the package runs with a hidden window, it does not take control of the screen or the keyboard, so a batch can run while other work continues.

With that arrangement, the automation can change an input, recompute the sheet, read the result, and repeat those steps across a range of inputs. A sheet that was used to compute one answer at a time can then produce a table of results.

## What repeated runs make possible

Repeated runs make three things possible, listed in increasing order of value.

First, a parameter study that used to take an afternoon of manual data entry and copying becomes a batch run that produces a table. The table goes into the report directly. Nobody transcribes numbers between applications, so the transcription errors that manual copying produces do not occur.

Second, a sheet whose valid range was never documented can have its range established by testing. I run the sheet across the inputs and review where the results stop being reasonable, and those points are the limits of the envelope that the sheet covers. Before that testing, the office had no documented range of validity for the sheet. A [parametric calculator](/articles/calculator-as-deliverable/) requires the same definition of its limits before it can be issued to anyone.

Third, a rewrite, if one is needed, can be done safely. Because the old sheet can be run repeatedly, a new implementation can be validated against it at hundreds of points across the whole input space. The office can then rely on the new implementation to the same extent as the old sheet, because the two have been shown to agree.

## What I do not do

I do not modify the original sheet. I work on a copy, the original remains where it is stored, and every result I produce states which version of the sheet generated it. Many people in an office may rely on a sheet of this kind, and those people would quickly lose confidence in my work if I returned a version that behaved differently from the one they know.

If your office has a calculation sheet that nobody is willing to modify, I can usually read it, run it across its inputs, and establish its limits while working only on a copy. That work is part of my [analysis automation practice](/sap2000-ai-automation/).
