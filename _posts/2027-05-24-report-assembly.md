---
layout: article
title: "Assembling the Report Without Retyping the Numbers"
description: "When a calculation package is assembled, numbers are copied between applications, and each copy can introduce an error. This article describes template driven assembly from a single job record and from the analysis results themselves, and the parts of the report that I still write by hand."
related:
  - "calculation-package"
  - "ai-toolkit"
service_page: "/sap2000-ai-automation/"
---

In [What a Calculation Package Is For](/articles/calculation-package/), I argued that the package is an argument addressed to a reader, and that a package assembled over several weeks develops internal contradictions. This article is about assembly, which is the step where most of those contradictions start.

The analysis produces numbers in one program, and the report is written in another. The governing reactions appear in a summary table, again in the foundation calculation, and again in a letter to the client. The job number, the client's name, the project address, and the revision date appear on the cover, in the header of every page, on the drawings, and in the transmittal. A person typed or pasted each of those entries, and each entry can contain an error.

## Transcription errors as a category

A transcription error is a correct number recorded incorrectly somewhere else. Examples include two digits reversed, a value copied from the previous revision of the output, a reaction in kips pasted into a table labeled in pounds, and a job number left over from an earlier report because the new report was made by copying the old one.

These errors have three properties that justify treating them as a separate category. They are independent of the quality of the engineering, so careful analysis does nothing to prevent them. They are hard to find by reading, because a reader cannot tell from the table alone whether a number was copied correctly. Their frequency also rises with the number of copies, so the longest packages are the most likely to contain them.

The [consistency checking](/articles/ai-checking-work/) I have written about compares a document against itself and against its sources, and it finds many of these errors after they occur. This article describes a method of assembly in which a person does not copy the values, so that these errors are not introduced.

## The job record

The first part of the method is a single record for each job that contains the identifying information once: the job number, the client, the project name and location, the scope, the revision history, and the dates. The report template reads from that record. The proposal and the cover letter read from the same record.

When the revision date changes, I change it in the record, and every document generated afterward has the new date. When a client's name is misspelled, I correct it once. A report made from a template and a record has no leftover text from an earlier job, because no earlier job's report was used as its starting point.

## Reading results from where they were produced

The second part of the method is reading analysis results directly from the files the analysis programs write. The reactions are read from the analysis output. The governing ratio and the limit state that produced it are read from the design check. The pile head deflection is read from the lateral pile program's report file. The tooling generates each table in the report from those values, with their units.

Each table that the tooling generates also identifies its source: the output file the values were read from and the revision of the model that produced that file. A reviewer can then trace any number in the report back to the analysis, and when the model is revised, the tooling generates a revised table without anyone retyping it.

Most analysis programs write their results to text or structured files, and that makes this method practical. The method depends on reading those files exactly as the program wrote them, including the units and the order of the columns.

## Consistent formatting

The third part of the method is formatting applied by the template. Headings, numbering, table styles, units, the number of significant figures, figure captions, and the page header are defined once. A report assembled this way looks the same as the previous one, and a reviewer who has read one of my packages knows where to find the load derivation in the next.

Formatting a report by hand takes considerable time. A reviewer who sees inconsistent formatting concludes, with or without justification, that the engineering was done in haste.

## What stays manual

I write three parts of the report myself for each job. The template provides an empty section for each of them.

The narrative states the question, the method, and the answer. A reader uses the narrative to understand the rest of the report, and its content depends on what I learned during the work.

The assumptions are the conditions the design depends on that a reader would not guess. I decide which assumptions to state, because only the engineer who made them knows which ones the conclusion depends on.

The limitations state what the report does not cover and the conditions under which its conclusions no longer apply. They differ for every job, and generic limitations language that does not match the actual work gives the reader no useful information.

A language model can help draft these sections from my notes, and I review and rewrite the draft. I read every sentence in these sections and confirm that I agree with it before I sign the report.

## What I check before I send the report

I still check the report after it is assembled. Before I send it, I compare a sample of the tabulated values against what the analysis program itself displays, confirm that the output files the report cites are the final revision, read the narrative against the numbers, and read the whole report as the person receiving it will. A template can place a correct number in the wrong section, and an extraction can read the wrong column of a results file. These errors are rare. I check for both of them in every report.

## Why I built it

Nothing in this tooling, which I first mentioned in [Beyond SAP2000: Building an AI Toolkit Across the Whole Deliverable](/articles/ai-toolkit/), is technically interesting. The tooling reads the job record and the analysis output files and places the values in a report template. It performs no analysis and applies no engineering judgment.

I built it because report assembly is the step in which errors unrelated to the engineering are introduced into the deliverable, and because it is the step most likely to be rushed, since it is the last task before a package can be sent. When the tooling reads a value from its source, no person copies that value, and a transcription error cannot be introduced at that step.

I direct the tooling, I review what it produces, and I sign the report and remain professionally responsible for every number in it. Report assembly is part of my [analysis automation practice](/sap2000-ai-automation/).
