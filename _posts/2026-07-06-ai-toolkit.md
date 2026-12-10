---
layout: article
title: "Beyond SAP2000: Building an AI Toolkit Across the Whole Deliverable"
description: "An account of the current state of the automation toolkit: what is working, what is in development, and how each tool fits into the production of a deliverable."
related:
  - "sap2000-ai-tool"
service_page: "/sap2000-ai-automation/"
---

The [SAP2000 model builder](/articles/sap2000-ai-tool/) was the first tool I built this way, and I never intended it to be the only one. The same approach works wherever the task consists of structured data and repetitive assembly performed under engineering judgment, and a large share of an engineer's week consists of such tasks. I have therefore been building a family of skills for the other steps in producing a deliverable. This article describes the current status of each skill, including the skills that are not finished.

## Drafting (in development)

A real drawing is to scale, dimensioned, annotated, and readable by a fabricator or a plan reviewer who took no part in the design. I am building tooling that produces drawing exchange format (DXF) drawings from a description. The drawings include scaled details, sections, and framing plans, together with the structural notation that belongs on them: weld and bolt symbols, member tags, schedules, general structural notes, and multi-sheet sets.

The drafting tooling is harder to build than the SAP2000 model builder was, and it is still in development. A drawing can contain a subtle error and still look correct, and that makes verification difficult. The tooling produces real drawings today, but I do not consider it finished, because a drawing that is almost right is not acceptable for issue. As with every other tool described in this article, an engineer checks every drawing before it leaves my office.

## Report writing (working)

Before I can issue a calculation, I have to document it in a report. The written description, the assumptions, the code references, and the limitations language all have to be completed along with the analysis. Historically the documentation is the last part completed, because it is tedious and no other task remains before the package can be sent. I built a skill that assembles formatted engineering reports with consistent structure and language, so that the documentation is completed at the same pace as the analysis and does not delay the package. This skill is in regular use.

## Load combinations (in development)

Generating and tracking load combinations by hand is tedious, and errors are easy to make. The engineer has to generate the full set of strength and service combinations in the governing code, apply them correctly, and track them through the analysis. I am building a skill that generates and checks load combinations for the codes I work in. The skill is not finished, and I am still developing it.

## What these tools have in common

Each of these tools is taught by the same slow, iterative process that I used for the SAP2000 model builder, and with each of them a licensed engineer remains responsible for the result. The tools perform production work, and I make the engineering judgments and review everything the tools produce before it is issued. The tools shorten the assembly, the drafting, the documentation, and the bookkeeping. None of these tasks requires engineering judgment, so I can spend more of the project time on the tasks that do.

My strategy is to automate the parts of the work that are suited to automation, to verify the output, and to build and check the tools myself, because I sign for the result. I do the engineering on every client project myself, and that includes the [SAP2000 and analysis automation work](/sap2000-ai-automation/).
