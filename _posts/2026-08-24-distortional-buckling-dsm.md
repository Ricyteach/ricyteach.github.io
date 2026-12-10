---
layout: article
title: "Distortional Buckling and the Direct Strength Method"
description: "Cold-formed steel members fail in three buckling modes. The third mode, distortional buckling, has no hot-rolled analog and frequently governs in thin sections. This article describes the mode and how the Direct Strength Method evaluates it."
related:
  - "where-is-the-neutral-axis"
service_page: "/structural-engineering/"
---

An engineer trained on hot-rolled steel checks a known set of failure modes for a beam or column. The member yields, or it buckles globally, by flexural buckling in a column or by lateral-torsional buckling in a beam. Local buckling is also one of those failure modes, but it usually does not govern for the compact wide-flange shapes that make up most of the American Institute of Steel Construction (AISC) Steel Construction Manual, so it receives little attention. Those checks are sufficient for hot-rolled members. Cold-formed members also require a check for distortional buckling, a mode that has no real hot-rolled analog and that frequently governs in thin sections. If the engineer omits the distortional buckling check for a cold-formed member, the design can be unsafe.

## Three distinct modes

Cold-formed members fail in three distinct buckling modes, which are distinguished by the deformation of the cross-section.

In local buckling, the flat plate elements buckle in short-wavelength ripples while the fold lines (the corners and bends) remain straight. In global buckling, the whole member translates or twists over its full length while the cross-section keeps its shape. Distortional buckling occurs at a wavelength between those of the other two modes, and in it the cross-section itself changes shape. In a typical lipped channel, the flange and its stiffening lip rotate as a unit about the flange-to-web junction, and the web bends to accommodate the rotation. The mode is named for this distortion of the cross-section.

Hot-rolled design practice has no corresponding check for this intermediate mode, and the distortional mode frequently controls the design of the thin, lipped, stiffened sections used in cold-formed framing and solar racking.

## How the design method affects the required checks

The edition of the specification that governs a project determines which checks the engineer is required to perform. Cold-formed steel in North America is designed to AISI S100, which is a different specification from the AISC 360 used for hot-rolled steel. AISI S100 is written on the premise that local buckling is a normal occurrence.

For most of its history, AISI design used the Effective Width Method, which accounts for local buckling by reducing each plate element to an "effective" width and computing capacity on the reduced section. The Effective Width Method does not address distortional buckling directly, and for years distortional buckling was not explicitly checked at all. An engineer who applies the older method without a separate distortional check can therefore omit the mode that governs.

The Direct Strength Method added an explicit check for distortional buckling. It was introduced into AISI S100 in the 2004 edition as Appendix 1, and the traditional method remained in the specification alongside it. In place of effective widths, the Direct Strength Method requires the engineer to compute the elastic buckling load or moment separately for the local, distortional, and global modes and to use those values in strength curves. In the 2016 edition of AISI S100 the specification was reorganized so that the Direct Strength Method and the Effective Width Method both appear in the main body as recognized, co-equal approaches, and that arrangement continues in the 2020 edition. An engineer working to a current edition of AISI S100 therefore has an explicit check for distortional buckling.

## How the elastic buckling values are computed

Computing those elastic buckling loads by hand is impractical for a real section, so the engineer pairs the Direct Strength Method with a finite strip analysis. The standard program is CUFSM. I run a Python implementation, pyCUFSM, which produces the signature curve that separates the local, distortional, and global modes and supplies the buckling stresses that the Direct Strength Method requires. With the finite strip elastic buckling results used as input to the Direct Strength Method, the distortional buckling check becomes routine and defensible.

My earlier article, [Where the Neutral Axis Is Located in a Cracked Concrete Beam](/articles/where-is-the-neutral-axis/), was about determining the behavior of a section from first principles. This article applies the same practice to stability: I identify which buckling mode governs, and I use a method that evaluates that mode. Cold-formed steel design is a principal part of my [structural engineering services](/structural-engineering/).
