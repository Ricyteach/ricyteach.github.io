---
layout: article
title: "Editing a Drawing You Did Not Draw"
description: "Changing a drawing that somebody else produced means operating AutoCAD itself through its automation interface. This article describes what that involves, how it differs from generating a drawing, and the rule that I never modify the original file in place."
related:
  - "drawings-from-code"
  - "running-legacy-software"
service_page: "/structural-engineering/"
---

[Drawings Written in Python](/articles/drawings-from-code/) described producing drawings from code, where the geometry, layers, dimensions, and sheets all come from a program I wrote. That approach assumes that my program creates everything in the drawing, starting from an empty file. Drawings Written in Python also listed existing conditions and renovations among the kinds of work for which generation is unsuitable.

In many cases the drawing already exists. Another designer produced it, it arrived as an AutoCAD file, and the task is to change part of it: move the existing construction to its own layers so it plots lighter than the new work, add callouts to a detail, repair a table, and plot the sheets. For that work, I operate AutoCAD itself from a script.

## A different technical problem

Generating a drawing means writing a file in a known format. The program that writes the file controls everything in it, and the drafting application only reads the result.

Editing an existing drawing starts from a file that contains many objects and settings my code did not create: the other designer's layers, blocks, text styles, dimension styles, table styles, and plot settings. The dependable way to change part of that file while leaving everything else as it was is to have AutoCAD make the change, since the file format is AutoCAD's own. The work therefore consists of operating a running AutoCAD session from a script. I do that from PowerShell, through the automation interface that AutoCAD provides so that other programs can control it.

That makes it a version of the problem described in [When the Software Has No Scripting Interface](/articles/running-legacy-software/), with one difference. AutoCAD does have an automation interface, so the script can send commands through it directly. The rest of When the Software Has No Scripting Interface still applies. The application has a state, it can be busy, it can open a dialog box that requires a response, and the script has to confirm that each step finished before it starts the next one.

## What the work consists of

Bulk layer reassignment is the first task. A received drawing may put existing and new construction on the same layers, or use a layer scheme that differs from the standard the rest of the set follows. A script can select every object that meets a set of criteria and move it to the correct layer quickly, and the same work done by hand is slow and prone to error. The reassignment also establishes the lineweight hierarchy, in which existing work plots lighter than new work, so that a reader of the sheet can tell the two apart.

Annotation is the second task. Multileaders are callouts with a leader line that points to an element. The script places each multileader with its text and leader endpoints specified, using the drawing's own multileader style so that the new callouts match the annotation already on the sheet. Hatching a wall or a slab in section is the same kind of task.

Correcting table grid visibility is a smaller task. As Drawings Written in Python described, a table can contain all of its data and show none of its grid lines, because the table style controls the visibility of the lines separately from the content. Correcting it means changing the style, or the overrides on the table itself, inside the drawing.

Plotting is the last step. The script plots each layout to a Portable Document Format (PDF) file with the plot style and scale that make the lineweights appear as intended.

## I never modify the original file in place

For every drawing I receive from someone else, I leave the original file unchanged. In each session the script works on a copy, and I save the result under a new file name.

I follow this rule for three reasons. First, the file as received is the record of what the other party sent, and it has to remain available exactly as it arrived. Second, a scripted edit that stops partway through, because of a dialog box, a crash, or an error in the script, leaves a partly edited drawing, and I must not confuse that drawing with the original. Third, keeping both files makes a comparison possible. I can set the plot of the edited drawing beside the plot of the original and account for every difference between them.

## Checking an edit

An edit to an existing drawing can change objects that I did not intend to change. A selection by layer, color, or object type can include objects that met the criteria by accident, such as a note the original drafter placed on the wrong layer. A style change made to correct one table changes every table that uses that style.

My check therefore covers more than the objects I meant to change. I compare the contents of each layer before and after a reassignment, plot every affected sheet, and read those plots against the plots of the original. I begin the check after the script reports that it has finished, and I do not issue the drawings until I have read the plotted sheets.

## Responsibility for the result

The script operates AutoCAD under my direction. I decide which changes to make, review every result on the plotted sheet, and remain professionally responsible for the drawings I issue. Where the drawings are signed by another licensed professional, I identify my changes and take responsibility only for the work I perform. If you have drawings from another designer that need to be revised, annotated, reorganized, or plotted as part of an engineering scope, that work is part of my [structural engineering services](/structural-engineering/).
