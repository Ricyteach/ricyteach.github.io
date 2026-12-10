---
layout: article
title: "Automating Load Combinations: Favorable and Unfavorable Loads"
description: "I am encoding load combination logic in a program so that each structural model starts from a complete combination set. Whether a load is favorable depends on the structure as well as on the governing code, and the engineer has to declare that information."
related:
  - "load-combinations"
  - "sap2000-ai-tool"
service_page: "/sap2000-ai-automation/"
---

An [earlier article on load combinations](/articles/load-combinations/) argued that the load combination set determines whether an analysis answers the right question, and that an error in the combinations cannot be seen in the analysis output. Preparing a combination set by hand is repetitive, procedural work, and I have been building a program to do it. That work has taken longer than the model generation work did, and this article explains the reason.

## The part that is transcribed from the code

Most of a combination set is a direct transcription of the governing code. Given a design philosophy, the set of load cases present on the structure, and the applicable standard, the list of combinations follows from the standard without any engineering judgment. This part of the set includes the strength design combinations, the allowable stress design combinations, the alternative basic set where it applies, and the seismic combinations with their redundancy and overstrength variants. This is clerical work, and a program produces the same complete list on every run. An engineer who types the list by hand can omit a combination or enter a wrong factor.

Encoding that part of the set has three immediate benefits. A combination set generated from a specification is complete, and completeness is the property that a retyped set most often lacks. The set is consistent between projects, so a reviewer who is familiar with one calculation package can read the next one. When the adopted code edition changes, I make the change in one place. Without the program, the same change has to be made in a folder of spreadsheets, each containing a slightly different version of the same list.

## The part that depends on the structure

A load combination is determined by the governing code together with facts about the structure, and those facts are not contained in the code.

The treatment of dead load is an example. The standard assigns a reduced factor to dead load when the effect of the dead load is favorable. To determine whether dead load is favorable in a given combination for a given member, the engineer has to know what that combination checks. For the footing of a moment frame column, the dead load is favorable in the combination that checks uplift on the windward column and unfavorable in the combination that checks bearing on the leeward column. Those are two different combinations applied to the same load case in the same model.

The same condition applies to earth pressure, to groundwater, to superimposed dead loads that may or may not be present when the governing event occurs, and to any load whose sign relative to the demand depends on which failure mode is being checked. A program that applies a single factor to each load case across the whole model produces a combination set that is correct for some members and wrong for others. The errors in such a set are harder to find than the gaps in an obviously incomplete set, because the set appears to be finished.

## How the specification handles favorable and unfavorable loads

The approach I use is to describe each of the structure's load cases by its engineering role before the program generates any combinations.

I declare each load case with the information that the combination logic needs. The declaration states whether the load is permanent or variable, whether its presence is certain or conditional, whether it can reverse direction, and which demands it opposes and which demands it increases. A superimposed dead load from equipment that will definitely be installed is declared differently from one that might be removed during service, even though both are dead load. Lateral earth pressure on the resisting side of a wall is declared differently from earth pressure on the driving side, even though both come from the same soil.

After I make those declarations, the program generates the combinations mechanically, including the favorable and unfavorable variants. Each entry in the resulting combination set is associated with the condition that it checks. I exercise the engineering judgment once, when I declare the load cases, and the declaration records that judgment in a form that an engineer who was not involved when I wrote it can read and review.

The program does not infer the declaration. I write the declaration for each load case, because it is a description of the structure, and describing the structure is the engineer's responsibility. With the program, I write that description once, in one place, in a form precise enough for another engineer to check.

## Connecting it to the model

The last step is to translate the combination specification into a structural model. The specification would have little value if I still had to type a hundred rows into a dialog box to build the model, so the specification is used directly as input to the [model generation program](/articles/sap2000-ai-tool/) I wrote about earlier in this series. The program writes the load cases, the load patterns, and the combinations into the input file together, from the same source. This prevents the error in which the model contains a load case that the combination list does not reference, or the combination list references a load case that the model does not contain.

Generating the model and the combinations from one specification has a second benefit. Because the combinations and the model come from one specification, the specification is a complete statement of what was analyzed, and I include it in the calculation package as documentation. A reviewer can read what the analysis assumed without reconstructing the assumptions from the results.

## Current status of the program

I described this work as in development in the article [Beyond SAP2000: Building an AI Toolkit Across the Whole Deliverable](/articles/ai-toolkit/) earlier this year. This article is a progress report, and the work is not finished.

The part of the program that transcribes the code is working and in use. The part that handles declaration and favorability works for the structure types I have needed it for. That part has been used on real projects, and I extend it each time a project includes a load condition that the program does not yet handle.

If your projects involve repeated analysis under a consistent code framework, the combination set is the part of that analysis in which errors occur most often. Automating it is part of my [analysis automation practice](/sap2000-ai-automation/).
