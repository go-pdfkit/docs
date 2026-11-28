---
title: "The Workflow tab"
weight: 75
---

The workbench has a **Workflow** tab: a node-graph canvas on which you chain
operations and run the chain on the files you give it. It ships in
`go-pdfkit/playground` v0.61.0 and runs the operations of `ops` workflow
v0.44.1, the same ones the command line uses.

## Wiring a chain

Pick a step from the toolbox, drop it on the canvas, and connect the output of
one step to the input of the next. A chain starts at an input node holding the
files and ends at an output node.

The canvas is a drawing, not a DOM, so the workbench states where its controls
are in text, as it does everywhere else (see the section on canvases in
[the workbench page](../workbench/)).

## What the operations refuse

Each step is executed by the operation itself, not by a copy of its rules in
the page. When an operation refuses its input or its settings, the step says
so, in the operation's own words. The tab does not guess a value to make a step
run, and it does not skip a refused step and carry on with the rest.

## Status, step by step

Every step shows its own status while the chain runs: waiting, running, done,
or refused. A failure stays on the step that caused it, so you can fix that one
step and run again.

## What comes out

A chain that ends with one document gives you **one PDF**. A chain that ends
with several gives you **a ZIP** holding one PDF each. Which of the two you get
is decided by what the chain produced, never by a setting you have to remember.

## Import and export

A workflow is exported as JSON in BentoPDF's own workflow format, and a
BentoPDF workflow file can be imported back. A round trip leaves the graph as
it was.

## Passwords are not kept

A step that needs a password asks for it when the chain runs. The password is
used for that run and is **not** stored: not in the exported JSON, not in the
browser's storage, not in the page after the run.
