---
layout: article
title: "Drawings Written in Python"
description: "I produce some dimensioned, scaled drawings from code instead of in a drafting session. This article describes the work that method suits, the work it does not suit, and the settings that are more difficult to set correctly than most people expect."
related:
  - "calculator-as-deliverable"
  - "ai-checking-work"
service_page: "/structural-engineering/"
---

A drawing and a calculation describe the same structure. On most projects they are produced by different means and at different times, and someone updates the drawing when the calculation changes. If that person misses a change, the drawing and the calculation disagree.

For one category of drawing, that separation is unnecessary. If the geometry of a detail follows directly from the calculation that sized it, a program can generate the drawing from the same data, so the dimensions on the drawing always match the values in the calculation.

## What this suits

Repeated details are the first case. Examples are a foundation detail that appears in twenty variants across a product line, a connection detail parameterized by member size, and a base plate layout that follows from the anchor design. Each of these is the same drawing with different numbers, and drafting each variant by hand is slow and allows inconsistencies between the variants.

Drawings that follow from a calculation are the second case. When the shaft depth, the reinforcement, and the concrete section are results of an analysis, the detail that shows them is a graphical presentation of those results. If I produce the detail from the analysis output, a change to the analysis changes the drawing automatically.

Drawing sets that have to be produced many times are the third case. A company that sells an engineered product needs a stamped drawing for each order. Generating the set from the order parameters is the only approach that remains economical after the first dozen orders.

## What it does not suit

Generation from code does not suit work that requires layout judgment. Deciding how to divide a building into sheets, what to show in a section and what to omit, and how to arrange details so that a reviewer can follow them is the discipline of drafting, and those decisions cannot be reduced to parameters.

It does not suit a detail that is drawn once. Parameterizing a detail takes substantial effort, and for a single detail on a single project that effort exceeds the effort of drawing the detail. I use a drafting session for one-off work, and I expect to continue doing so.

It does not suit geometry that is irregular. Existing conditions, field-measured structures, and renovations rarely have the regularity that makes generation worthwhile.

## The parts that are harder than they appear

Most of the effort in generating a drawing goes into the settings and conventions that make it readable, and comparatively little goes into computing the geometry.

Layers and line weights have to follow a consistent standard. A drawing in which every line has the same weight contains all of the required information, but it is very difficult to read. A readable drawing uses heavy lines for cut material, medium lines for visible edges, and light lines for hidden edges and for dimensions, and the program has to be written to apply that convention.

Text height depends on the plot scale, and an incorrect text height is a common error in generated drawings. Text is specified by its height on the printed sheet, and the model is drawn at full size in model space. The sheet is laid out in paper space, and a viewport is a window on the sheet that shows the model at a chosen scale. The text height in model space therefore depends on the scale of the viewport through which the text will be seen. If the height is set incorrectly, the annotation plots either far too small or far too large, and the error cannot be seen until the sheet is plotted.

Dimension styles have the same dependency on scale in several settings at once. The arrow size, the extension line offset, the text gap, and the overall scale factor all have to be set consistently with the plot scale. A dimension style that is correct in one viewport is incorrect in a viewport at a different scale.

Paper space and viewports are the most frequent source of errors in drawings from code, because the geometry is drawn at full size in model space and the sheet shows a scaled view of that geometry. The setup of the sheet, the title block, the viewport, and the scale determines whether a plot is usable, and that setup is entirely separate from the code that draws the structure.

Tables and multileaders, which are notes connected to the drawing by leader lines, have their own difficulties. One specific example is a table that contains all of its data and shows none of its grid lines, because the table style controls the visibility of the lines independently of the content.

I confirm each of these settings by plotting the sheet and reading it.

## Verification of a generated drawing

Verification is the reason I have been slower to call the drawing generation work finished than my analysis automation tools, as I said in the article [Beyond SAP2000: Building an AI Toolkit Across the Whole Deliverable](/articles/ai-toolkit/).

An error in a generated calculation is usually apparent. The numbers are implausible, the units are inconsistent, or the solution fails to converge. A generated drawing can be complete and neatly formatted and still show a connection that cannot be built. The drawing itself gives no indication of that error.

The checking therefore has to be external to the drawing and systematic. The dimensions on the drawing are compared against the values in the calculation that produced them. That comparison is literal cross-referencing between two documents, which is well suited to the kind of [consistency checking](/articles/ai-checking-work/) I wrote about earlier. I check the geometry for constructability, because an automated check does not detect that a bolt cannot be installed where a weld already is. I also plot the sheet and read it as a plan reviewer would read it, because a drawing also has to be legible at the plotted scale before I issue it.

## What it is for

The benefit applies to one class of error. A drawing produced from the same data as the calculation cannot contradict the calculation. The class of error in which the detail shows a reinforcement pattern that the calculation superseded two revisions earlier can no longer occur in the deliverables to which this method applies.

The method works well with the [parametric calculator work](/articles/calculator-as-deliverable/), in which the calculation and the drawing are both outputs of the same engineering, performed once.

If you have a repeated detail, an engineered product line, or a drawing that repeatedly disagrees with the calculation behind it, this method addresses that situation. I offer it under my [structural engineering services](/structural-engineering/).
