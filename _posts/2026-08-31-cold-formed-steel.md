---
layout: article
title: "Cold-Formed Steel Is a Separate Discipline From Hot-Rolled Steel"
description: "Cold-formed steel is designed to a different specification that is built on different premises from the hot-rolled specification. This article describes the behaviors that have no counterpart in hot-rolled work and that produce design errors when an engineer applies hot-rolled practice."
related:
  - "distortional-buckling-dsm"
  - "where-is-the-neutral-axis"
service_page: "/structural-engineering/"
---

The most common mistake I see engineers make with cold-formed steel is designing it as a small hot-rolled section, with the same design practice and the same code assumptions applied to thinner metal. That approach produces design errors, and those errors are often unconservative. Cold-formed steel is a separate discipline with its own specification, and several of the differences produce an incorrect design when the engineer applies hot-rolled practice.

## A different specification with different premises

Hot-rolled steel is designed to AISC 360. The current edition is the 2022 edition, and the 2016 and 2010 editions are still in use depending on the adopted building code. Cold-formed steel is designed to AISI S100, the North American Specification. The two documents are built on different premises. AISC 360 assumes sections stocky enough that they can usually reach yield, so it treats local buckling as a special case. AISI S100 assumes that the plate elements are thin, that they buckle before the section yields, and that the member almost never develops the full gross-section capacity. The entire method in AISI S100 is organized around that assumption.

## The behaviors without a hot-rolled counterpart

The following behaviors have no real counterpart in routine hot-rolled work.

Local buckling is the normal case in cold-formed design. The thin flat elements buckle early, so post-buckling behavior governs the capacity. The engineer accounts for it either by reducing the section to effective widths or, in the Direct Strength Method, by an elastic buckling analysis. I wrote separately about the third buckling mode, [distortional buckling](/articles/distortional-buckling-dsm/), which hot-rolled training does not cover.

Web crippling is a limit state that the engineer has to check. A concentrated load or a reaction at a support can crush the thin web locally. AISC 360 also requires a web crippling check for a hot-rolled beam at concentrated loads and reactions, but the webs of rolled shapes are thick enough that the check seldom governs. In cold-formed members the check frequently governs at bearing points and load points.

The cold work of forming changes the properties of the steel. Bending the corners raises the yield strength locally, and the specification permits the engineer to use the increased strength under the conditions that the specification states. Hot-rolled design has no equivalent allowance.

Connections in cold-formed steel differ from hot-rolled connections. The engineer works with screws and the occasional weld or bolt in thin material, and checks tilting, bearing, and pull-out limit states that are specific to thin sheet. The bolt and weld assumptions of hot-rolled detailing do not apply.

## The governing edition of AISI S100

The edition of AISI S100 that governs a project can change how the engineer is required to evaluate these limit states. The Direct Strength Method entered AISI S100 in the 2004 edition as an appendix and was fully integrated into the main body alongside the Effective Width Method in the 2016 edition, and that arrangement continues in the 2020 edition. The building code adopted by the jurisdiction references a specific edition, so the engineer should confirm which edition governs the project and should not assume that it is the newest one. An older approach that uses only the Effective Width Method and a current Direct Strength Method approach with an explicit distortional check can produce different required sections for the same member.

## An example from my own work

I built a hat-section calculator that runs the AISI checks across a range of dimensions and loads, so that the local and distortional limit states are evaluated by calculation every time instead of being estimated by inspection. Cold-formed sections are given lips and intermediate stiffeners specifically to resist the buckling modes described above, and I built the calculator to evaluate those modes directly.

If you have cold-formed work, particularly in racking, framing, or any thin-gauge structure, I recommend hiring an engineer who designs it as cold-formed steel under AISI S100. I do that work as part of my [structural engineering services](/structural-engineering/).
