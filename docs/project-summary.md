# Project Summary

## One-line summary

Small AutoLISP example and usage guide for removing very short line segments from an AutoCAD drawing without relying on fragile command-line paste behavior.

## Problem

AutoCAD users often receive or create geometry with small unwanted line fragments. A custom command can solve that cleanup task quickly, but many users struggle with how to load and run a multi-line AutoLISP function correctly.

## Approach

This repo pairs a narrow AutoLISP cleanup command with a simple loading guide so the tool is easier to use safely in a normal drafting workflow.

## What it demonstrates

- basic AutoLISP command authoring
- geometry cleanup automation
- practical user guidance for non-programmer CAD workflows
- attention to safety through backup-first warnings

## Current scope

The command:

- searches all `LINE` objects
- measures each line segment
- deletes segments that are `2.0` drawing units or shorter
- reports how many objects were removed

The repo intentionally stays small and focused rather than pretending to be a broader CAD framework.

## Hiring relevance

This project is most useful as supporting proof for roles involving:

- AutoCAD drafting support
- CAD cleanup and production support
- lightweight scripting for repetitive tasks
