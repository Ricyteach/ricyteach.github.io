---
layout: article
title: "The Signature Curve"
description: "The finite strip analysis behind the Direct Strength Method produces one plot for a cold-formed steel section. How to read its local, distortional, and global regions, what changes the curve, and what the strength equations add."
related:
  - "distortional-buckling-dsm"
  - "cold-formed-steel"
service_page: "/structural-engineering/"
---

[Distortional Buckling and the Direct Strength Method](/articles/distortional-buckling-dsm/) described the three ways a cold-formed steel member buckles, which are local, distortional, and global, and mentioned the finite strip analysis that supplies the elastic buckling loads for the Direct Strength Method. This article covers that analysis and the plot it produces, called the signature curve.

## What the finite strip method computes

The finite strip method divides the cross-section into narrow strips that run the full length of the member. Across the section, the deformation of each strip is described by the displacements and rotations at its two edges. Along the length, the deformation is assumed to follow a sine curve of a chosen half-wavelength, meaning the distance along the member between two points of zero buckling displacement.

The engineer applies a reference stress distribution to the section: uniform compression for a column, or a linear distribution from compression to tension for a beam in bending. For one half-wavelength, the analysis solves for the factor by which that reference stress must be multiplied to cause elastic buckling, and for the shape of the buckled section at that load. Repeating the solution across a range of half-wavelengths produces the signature curve.

The program I use is a finite strip elastic buckling solver that is a validated port of the Constrained and Unconstrained Finite Strip Method (CUFSM) program, the standard program for this analysis. It writes files that the original CUFSM program can open for plotting.

## Reading the curve

The horizontal axis is half-wavelength, usually on a logarithmic scale. The vertical axis is the buckling load factor, which converts directly to a buckling load or moment. For a typical lipped channel in compression, the curve has three regions.

At short half-wavelengths there is a first minimum, which is local buckling. The flat plate elements of the section ripple in short waves while the corners and fold lines stay straight. The half-wavelength at this minimum is on the order of the width of the most slender flat element, typically less than the depth of the web, and the load at the minimum is the local critical load.

At intermediate half-wavelengths there is a second minimum, which is distortional buckling. The flange and its lip rotate together about the junction of the flange and the web, and the web bends to allow that rotation, so the shape of the cross-section changes. The half-wavelength is several times longer than the local one, and the load at this minimum is the distortional critical load.

At long half-wavelengths the curve descends steadily without a minimum. This branch is global buckling, in which the whole member bends, twists, or both, while the cross-section keeps its shape. Because this branch has no minimum, the engineer reads the global critical load at the half-wavelength corresponding to the member's unbraced length. In the classical form of the method the ends are simply supported, and the engineer accounts for other end conditions separately. When the unbraced lengths for bending about each axis and for twisting differ, one reading from the curve does not represent them all, and the engineer checks each one.

Some curves do not have three distinct regions. A channel without lips has no distortional minimum, and in some sections the local and distortional minima merge. The engineer then identifies each mode from the buckled shapes. The constrained form of the method, which is the source of the word "constrained" in the program's name, can restrict the deformation to one class of mode at a time so that each critical load can be found separately.

## What changes the curve

The lip is the clearest example of a feature that changes the curve. Without a lip, the free edge of a flange is unsupported, and the flange buckles locally at a low stress. A lip stiffens that edge and raises the local minimum. A lip that is too short provides little restraint against rotation of the flange, and the distortional minimum stays low. Lengthening the lip raises the distortional minimum until the lip becomes a slender plate that buckles locally.

Intermediate stiffeners, the small folds rolled into a wide web or flange, divide a wide plate into narrower ones. Local buckling of a plate depends on the ratio of its width to its thickness, so narrower plates buckle locally at a higher stress. A stiffener can also introduce a distortional mode in which the stiffener moves out of plane with the plate around it.

Thickness raises the curve by a different amount in each region. The elastic local buckling stress of a plate increases with the square of the ratio of thickness to width, so a thicker section has a much higher local minimum. The distortional minimum also rises with thickness. On the global branch, flexural buckling stress changes little with thickness, since it depends on the overall dimensions of the section. Torsional and flexural-torsional buckling stress rises with thickness, because the resistance of an open section to twisting increases with the cube of its thickness, and that effect is largest at long half-wavelengths.

Section designers place lips and stiffeners to raise the buckling stress of particular modes, a point that the article [Cold-Formed Steel Is a Separate Discipline From Hot-Rolled Steel](/articles/cold-formed-steel/) made when describing the shapes of the sections.

## Strength from the elastic buckling loads

The signature curve gives elastic buckling loads, and the strength check is a further calculation. The Direct Strength Method in AISI S100, the North American specification for cold-formed steel published by the American Iron and Steel Institute, uses the local, distortional, and global elastic buckling loads, together with the load that causes the full section to yield, to calculate a nominal strength for each mode. Those equations account for the strength a thin plate retains after it buckles locally, for the smaller reserve after distortional buckling, and for the interaction of local and global buckling.

The analysis is also based on a perfectly straight member, elastic material, the chosen reference stress distribution, and the end conditions of the method. Holes in the web, connections, and concentrated loads at supports are outside the analysis, and the engineer addresses them separately.

## Directing the analysis

The solver computes the curve, and I choose the reference stress for each load case, choose the half-wavelengths at which each critical load is read, confirm from the mode shape that each minimum is the mode it appears to be, and use the results in the strength check. I review every result and remain professionally responsible for the design. Cold-formed steel design of this kind is part of my [structural engineering services](/structural-engineering/).
