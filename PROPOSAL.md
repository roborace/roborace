# Roborace: one open brain, many different cars

Status: proposal, open for comments. Not affiliated with the former Roborace company or with the RoboRacer (F1TENTH) series.

## The idea

Every car in the race runs the same driving algorithm. It is called Roborace. Installing it is your ticket to the grid.

The algorithm is developed in the open, by everyone together, the way people build Linux. It belongs to no person, organisation or group, and nobody has final control over it or exclusive benefit from it.

Teams compete with their cars. They are free to experiment with the machine. The brain is shared, and every improvement to it goes into the common repository.

Autonomous racing usually works the other way round: identical cars, and each team writes its own software. We share the software and let the cars differ.

## A universal brain

For this to work, one brain must be able to drive cars it has never seen. It receives a short description of the car, learns the rest in practice laps, and keeps adapting during the race. It decides for itself when to attack, when to defend and when to save the tyres, based on what this car does well.

This is hard, but research points the way. Sony AI has shown a single policy racing 100 unseen vehicles in a high-fidelity simulator ([SPARC](https://arxiv.org/abs/2511.09737)). Carnegie Mellon's [AnyCar](https://arxiv.org/abs/2409.15783) controls different small-scale real cars with one model.

## Two contests

**The race.** Teams bring cars. Everyone runs the same frozen release of the brain, checked before the start. The best car wins.

**The upgrade.** Anyone can propose a better brain. A proposal is accepted when it beats the current release across the whole set of cars and tracks, including tracks its author has not seen, and makes no car clearly slower or less safe. That way nobody can tune the shared brain for their own car. Accepted authors score in their own standings.

There is no voting. The track decides, and anyone can recompute the result.

## Principles

- No private versions of the brain in a race
- Camera-first: the brain uses cameras and the car's own sensors
- A standard set of sensors, computer and controls, so that one brain fits every car
- Teams may keep their car design private. The brain, the race logs and the data are open
- Build on existing open projects and invite their authors
- The simulator is a tool. The goal is real vehicles on real tracks
- Anyone may run an event under the common rules, without asking permission
- On real vehicles, the emergency stop never depends on the brain

## Plan

Each phase starts only when the previous one has met its target.

| Phase | Work | Target before moving on |
|---|---|---|
| 0 | Race core, first brain, three very different virtual cars, 10 interviews | One brain drives all three cars unmodified; a test race has real overtaking; a replayed race matches bit for bit; 5 of 10 are ready to take part |
| 1 | Online league: teams design virtual cars within technical rules | 10 outside teams; 3 outside upgrades accepted into the brain |
| 2 | Season 1, camera-based brain, first real 1:10 scale car | 30 teams; the brain runs unmodified on the real car, with lap time within 10% of simulation |
| 3 | Racing between different 1:10 scale cars, run by anyone | 3 independent organisers have held events |
| 4 | Electric karts | A separate decision on funding, insurance and legal form |

Everyday transport is the long-term hope. A road-going system needs certification and is not part of this plan. Until then, the code is not for public roads.

## Proposed terms

- Brain code and weights: MIT
- Race logs and datasets: CC0, no rights reserved
- Copyright line: "The Roborace contributors". No single owner
- Contributions signed off under the Developer Certificate of Origin

## Where the idea comes from

The name and the first promise come from this repository, in 2015. The idea of one shared algorithm comes from an anonymous post on Bitcointalk in May 2024 (topic 5496589), which also launched a meme token. This project does not issue, sell or promote that token, and the token has no role in the racing.

## How to help now

- Tell us whether you would build a car for this, or work on the brain, and what would stop you
- Point us to simulators, datasets and driving algorithms we should build on
- Challenge the plan: comments on this PR are welcome
