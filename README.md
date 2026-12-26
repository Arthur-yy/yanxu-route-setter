# Yanxu: Automatic Boulder Route Setting

English · [中文](README.zh-CN.md)

Yanxu designs indoor bouldering routes. Give it a wall and a target difficulty. It sets up to three routes, and a simulated climber tests every move from start to finish.

![A simulated climber on a 3D wall](media/v2.0-climb.gif)

> **Status, December 2026:** versions 1.1 and 2.0 are finished and under review. No person has climbed a generated route yet. Everything here is simulated, and an experienced setter must check and test a route before anyone uses it.

## What it does now

Choose the wall size, angle, difficulty and style. Each route comes with:

- a 3D view of the wall and the climber
- step-by-step beta: which hand or foot moves, where it goes and how to grip the hold
- a difficulty score from 1 to 100, with an approximate V-grade
- a check of whether simulated climbers of 160, 175 and 185 cm can finish it
- the easiest shortcut it could find, and how much extra effort that takes
- an estimate of the load on 17 body parts

It can also add a route to a wall that already has holds, set on a spray wall, or plan a full wall of routes.

![The 2.0 page: settings on the left, the 3D wall in the middle, results on the right](media/v2.0-app.jpg)

### Edit a route and see it climbed again

Drag, turn, swap, add or remove a hold. The climber tries the route again and the results update.

![Hold 5 is turned, and the route is climbed again](media/v2.0-edit.gif)

*The wait is shortened.* [Watch as video](media/v2.0-edit.mp4)

### Teach it what a good route is

Rate routes, say what is wrong in your own words, or enter a real route.

![The Teach page](media/v1.1-teach.jpg)

## Version history

From the first workbench to today, newest first. Each page shows that version running.

| Version | Date | What it added |
|---|---|---|
| [2.0 3D wall](versions/2.0.md) | 2026-12-25 | A 3D wall and climber, and holds you can edit directly. |
| [1.1 More natural routes](versions/1.1.md) | 2026-12-25 | More varied lines, full-wall planning, and a page to teach it what a good route is. |
| [1.0.1 Shortcut fix](versions/1.0.1.md) | 2026-12-24 | One fix: shortcuts are now shown as extra effort instead of “not possible”. |
| [1.0 First full version](versions/1.0.md) | 2026-12-24 | Bigger walls, fewer footholds, a shortcut check, and load on 17 body parts. |
| [1.0 preview](versions/1.0-preview.md) | 2026-12-23 | Hands that grip, and the load on them. Tested, then sent back for changes. |
| [0.5 Automatic route setting](versions/0.5.md) | 2026-12-23 | The first version that sets whole routes and climbs them. |
| [0.4 First full reach](versions/0.4.md) | 2026-12-11 | An experiment: the figure lets go, reaches and holds a new hold. |
| [0.3 Beta notes and first movement](versions/0.3.md) | 2026-11-23 | Step-by-step beta, test-climb notes, and the first moving body. |
| [0.2 Walls, climbers and real holds](versions/0.2.md) | 2026-11-21 | Wall presets with a side view, climber profiles, and a catalogue of real hold models. |
| [0.1 Setting workbench](versions/0.1.md) | 2026-11-18 | First editable workbench: generate three hold layouts and edit them. |

Planned work is in [What comes next](ROADMAP.md).

## Current limits

- Flat walls only: no volumes, roofs or multiple panels.
- No jumps, toe hooks, mantles or knee bars.
- Difficulty on vertical walls is less certain than on overhangs.
- Friction, strength and safety limits are estimates.
- A batch usually takes 4 to 13 minutes.

## Built with

JavaScript in the browser, Three.js for the 3D view, and Node.js and Playwright for testing. It runs on your own computer.

## About this repository

This is a showcase. The source code, data and details of the method are private. The pictures and videos were recorded by running each version. The app is in Chinese; its text was translated into English for the recordings, and some internal panels are hidden.
