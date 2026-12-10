---
layout: article
title: "When a Two-Dimensional Frame Model Is Enough"
description: "Many structural questions are planar, and a small plane frame program answers them with less setup and a model that is easier to check. How I build and run those models from a specification, and where a plane model stops being valid."
related:
  - "sap2000-ai-tool"
  - "running-legacy-software"
service_page: "/sap2000-ai-automation/"
---

Many structural questions are planar. Examples are a portal frame resisting wind in the direction of its rafters, a continuous beam over three or four supports, a pile bent loaded in the plane of its piles, a simple roof truss, and a braced bay in the wall of a steel building. Each of these is a structure whose members, supports, and loads lie in one plane, and whose response of interest occurs in that plane.

For problems of that kind, a full three-dimensional analysis package requires input that contributes nothing to the answer. The model needs a third coordinate for every node, restraints against out-of-plane movement that the real structure receives from other members, a section orientation for every member, and output for the out-of-plane degrees of freedom, which are zero in a planar problem. Each of those inputs can be entered incorrectly, and none of them changes the forces in the members.

## When a plane model is valid

A plane frame model has three degrees of freedom at each node: two translations in the plane and one rotation about the axis perpendicular to it. It is a valid model when the members, the supports, and the loads all lie in one plane, when each member bends about a principal axis perpendicular to that plane, and when something outside the model prevents the frame from moving out of that plane. Under those conditions, a linear analysis of the same frame in three dimensions gives the same in-plane forces as the plane model. For a frame whose stability depends on its own bending stiffness, the design specification also requires second-order effects to be accounted for, either by the analysis or by amplifying the results of a first-order analysis.

The engineer should examine the condition about out-of-plane restraint most closely. In a portal frame, the girts, purlins, and wall bracing provide it. In a truss, the purlins and bracing at the panel points provide it. The plane model is valid only if that restraint exists, so the engineer has to confirm that it exists in the structure. The engineer also has to account for the unbraced lengths between those points in the member design.

## What a small plane frame program does well

The program I use for these models is EngiLab Frame.2D, a plane frame analysis program. A model in a program of this kind is small, so I can build it and run it quickly and check it completely. I can look at every node and every member, and I can sum the reactions against the applied loads by hand. A moment diagram for a continuous beam or a portal frame has a shape that an engineer recognizes, and when a diagram has the wrong shape, I can trace the shape to the input that caused it.

That ease of checking is the main reason I use the program, because I can review the whole model and find input errors before I use the results.

## Building the model from a specification

I build these models the same way I build SAP2000 models, as I described in [Why I Built an AI Tool That Writes SAP2000 Models](/articles/sap2000-ai-tool/). I write a structured description of the frame, meaning its geometry, sections, supports, and loads, and an artificial intelligence tool writes the program's text input file from that description.

EngiLab Frame.2D has no scripting interface, no command line option to solve a file, and no results file. To run a model, the tool therefore has to operate the program's own interface the way a person would and read the results back from it. This is the class of problem described in [When the Software Has No Scripting Interface](/articles/running-legacy-software/).

The text format also has a specific hazard. A name line in the file is allowed to be empty, and an empty name line looks the same as the separator between sections of the file. A hand edit that mistakes one for the other can shift every field after it, so that each later value is read into the wrong place. The tool that writes the file has to be built to account for this, and I check the model against the specification before I use its results.

## Running a study as a batch

Once writing and running a model are automated, I can run a set of related models as one study. In a span study, I run the same frame at several spans to show where the governing member or the governing deflection changes. In a section comparison, I run the same geometry with candidate sections to show the margin each one provides. In a load study, I vary one load to show how sensitive the result is to the value that was least certain.

Each variant is written from the same specification with one input changed, which keeps the variants consistent with each other. I review the results of every variant, and I check representative cases against a hand calculation.

## The limits

A plane frame program does not compute torsion, out-of-plane behavior, or diaphragm action. These are outside its formulation, and the engineer must avoid treating a problem as planar when it involves one of them.

Torsion appears when a beam is loaded away from its shear center or supports a slab on one side only. A plane model reports no torsion in those members because its formulation does not include torsion.

Out-of-plane behavior includes lateral-torsional buckling of a beam and weak-axis buckling of a column. The plane analysis gives the in-plane forces. The member checks under the governing design specification then use the out-of-plane unbraced lengths, which the engineer determines from the actual bracing.

Diaphragm action is the way a roof or floor distributes lateral load among the frames below it. A building with frames of different stiffness, or with end walls much stiffer than the interior frames, shares lateral load through the diaphragm in proportions that a single frame model cannot determine. An engineer who analyzes one interior frame under its tributary wind load is assuming that the diaphragm redistributes nothing, and the engineer has to justify that assumption for the building in question.

I build a three-dimensional model when one of these effects is significant. Otherwise I use the plane model, because it gives the same in-plane forces and has fewer inputs for me to check.

## Who is responsible for the answer

The artificial intelligence tool writes files and operates the program, and I decide whether the problem is planar, write the specification, review the model and every result, and remain professionally responsible for the work I issue. That division applies throughout my [analysis automation work](/sap2000-ai-automation/).
