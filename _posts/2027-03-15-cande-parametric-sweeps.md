---
layout: article
title: "Parametric Sweeps for Buried Structure Analysis"
description: "A single soil-structure interaction analysis gives results for one set of assumptions, and the soil assumptions are the least certain inputs. This article describes what a sweep across cover height, wall thickness, and soil stiffness shows that a single run does not show."
related:
  - "what-is-cande"
  - "running-legacy-software"
service_page: "/cande-buried-structures/"
---

When I explained [what CANDE is](/articles/what-is-cande/), I wrote that the results of the program cannot be more reliable than the soil assumptions entered into it. This article describes a consequence of that statement for how I run the analysis.

A buried structure analysis has two categories of input. The first category is known with confidence: the geometry of the pipe or culvert, the material properties, the wall thickness or gage, and the live load model. The second category is estimated: the stiffness of the backfill, the degree of compaction that the contractor will actually achieve, the properties of the native soil beside the trench, and the friction at the interface between the structure and the soil. The second category frequently controls the result, and nobody can measure its values before construction.

A single run uses one set of values from each category and produces one result. The result is numerically precise, and it depends on several estimated values.

## What a sweep shows

In a sweep, I run the model across a range of values for an input in place of a single value. The sweep shows how the response changes across the range of the input.

A sweep of cover height shows where the governing condition changes. Shallow cover under live load and deep cover under dead load are different design conditions, and many structures have an intermediate range of cover in which neither condition is severe. A design checked only at the maximum specified cover can omit the shallow condition entirely, and designs checked only at shallow cover that omit the deep condition are equally common.

A sweep of wall thickness or gage shows how much margin the selected section has. Two designs can both pass while one is in a region where the response changes little with the input and the other is in a region where a small change in an assumption causes the response to exceed the limit. The reports for the two designs both show passing results, and a sweep is needed to show which design is sensitive to the assumptions.

A sweep of soil stiffness is the most informative of the three. It is also the sweep that engineers perform least often. I run the same structure with the backfill modulus varied across the plausible range for the specified material and compaction. The results show how much of the design depends on the contractor achieving the compaction in the specification. If the results change little across the range, the design is not sensitive to the compaction achieved, and I can state that in the report. If the results change a great deal, the design depends on field quality control, and I state that dependence in the report.

## Sensitivity to the assumptions is the main result

The owner of a buried structure most needs to know which assumption the design depends on.

If thrust and deflection are insensitive to backfill modulus across the range of realistic values, the structure will behave acceptably even if installation is imperfect. If the deflection doubles between the low and high ends of the same range, the installation specification is a structural requirement. In that case I include an explicit note on the drawings and specify a different level of inspection during construction.

A single run produces a passing report in both cases, with a value that satisfies the criterion, so it does not show which case applies.

## Why this required automation

Running a model across three ranges requires a few dozen to a few hundred analyses, which is impractical by hand. I can work this way because I [automated the operation of the program](/articles/running-legacy-software/).

The obstacles were those described in my article on running software that has no scripting interface, plus one that is specific to CANDE. The design criteria results, which are the checks that state whether thrust, buckling, plastic penetration, and seam strength are satisfied, do not appear in the structured output file. They appear only in the printed text report. A batch process that collects results from the structured output alone assembles a table that looks complete but omits the engineering conclusions. An engineer finds that omission only by comparing the table with the text report.

For that reason my automation reads the text report. For at least one run in every batch, I check the extracted values against the program's own display before I read any of the other results.

## What I do with the output

The result of a sweep is a set of tables and a short written interpretation. The interpretation states the governing cover condition, the margin at the selected section, how much the result depends on backfill quality, and the range of installation conditions under which the design remains adequate.

That document is more useful than a single analysis. It frequently costs less than the sequence of separate analyses that an owner commissions when the cover height changes, then the gage changes, and then someone asks what the result would be if the compaction is lower than specified. Performing all of the analyses at once takes one batch that runs overnight.

A sweep also makes the review easier. A reviewer of a single analysis has to decide whether to accept the soil assumptions. A reviewer of a sweep can see how the results change when the soil assumptions vary across their plausible range.

If you have a buried structure, a culvert rehabilitation, or a relining project where the installation conditions are uncertain, a sweep across the range of conditions is more useful than a single analysis. That work is the main part of my [buried structure practice](/cande-buried-structures/).
