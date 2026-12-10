---
layout: article
title: "Building a CANDE Preprocessor with Artificial Intelligence in Early 2025"
description: "An account of building a CANDE mesh editor with artificial intelligence in early 2025, when there was no agent that would read a repository and build a feature, and what the work required."
related:
  - "what-is-cande"
  - "sap2000-ai-tool"
service_page: "/cande-buried-structures/"
---

In a [previous article](/articles/what-is-cande/) I explained what CANDE is and why buried structures need soil-structure interaction analysis. This article describes the tool I built to reduce the tedious manual part of preparing a CANDE model.

## The manual work

Preparing a CANDE model requires more than drawing a mesh. Every element has to be assigned a material number and a construction step number, because the program adds the soil in stages and each region behaves differently. A real model has hundreds of elements, and reassigning their materials and steps by hand in a text file is slow and prone to error. The model also needs interface elements, which are special elements that allow the structure to slip against the soil at the boundary between them. Each interface element has a friction value and an orientation that has to be worked out from the geometry. Building interface elements by hand is slower and more prone to error than reassigning materials and steps.

I wanted to do this work by clicking and dragging. I wanted to select a band of elements and set their material in one step, and to draw a box around the structure and create interface elements along it in one step. I built a tool that does both.

## The state of the tools in early 2025

I started this project in early 2025, when artificial intelligence coding tools were far less capable than they are now. There was no agent that would read a repository and build a feature. I worked in a chat window. The language model did not understand the CANDE file format, and it could not test a desktop graphical user interface.

The first working version was a single Python file. I iterated that file through roughly twenty-six rounds before I was willing to call any of them Version 1. Every round followed the same cycle. I described exactly what I needed, received code, ran it, observed it fail or behave slightly incorrectly, described the failure precisely, and started the next round. Later I had the code restructured into a proper model-view-controller layout so that the program could be extended, and the interface-element and friction features were added at that time.

The project was possible because I knew exactly what the tool needed to do, including how CANDE expects the mesh to be oriented and how its color palette corresponds to materials, and I could tell immediately when the output was wrong. The language model supplied the code, and I supplied the specification and judged whether the code was correct. I have divided the work in the same way in every tool I have built since.

## What the tool does now

The tool opens a CANDE input file and draws the mesh in the orientation that CANDE uses, with the vertical axis pointing up. The user selects elements by clicking, by dragging a box, or by filtering on material or step. Box selection distinguishes a left-to-right drag from a right-to-left drag in the way that users of computer aided drafting (CAD) software already know. The tool draws an animated dashed outline around the selected elements, and the outline stays visible against every color in the palette. The user reassigns materials and steps to a whole selection at once. To create interface elements, the user selects the beam elements along the structure and enters a friction value, and the tool generates the interface elements and calculates their orientation. When the user saves, the tool writes the file without disturbing the formatting of anything the user did not change.

## Why I describe this tool

I describe this tool for two reasons. The first reason is that a client with [buried-structure work](/cande-buried-structures/) is hiring an engineer who has built his own tools to prepare CANDE models correctly. The second reason is that this project was the first use of a method I have followed since. In that method an engineer directs a language model to build exactly the tool he needs and verifies every output. I later applied the same method to much harder formats and much larger problems, including [a tool that builds full SAP2000 models from a plain-language description](/articles/sap2000-ai-tool/).
