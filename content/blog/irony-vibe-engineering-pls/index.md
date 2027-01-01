---
title: "The Irony of Vibe-Engineering Programming Languages"
date: 2027-01-01
author: Tobias Pitters
tags: ["open-source", "genai", "llm", "programming language"]
---

### The Irony of Vibe-Engineering Programming Languages

#### The Irony

Over the past months, we have seen [Goose](https://github.com/aardappel/goose), [Rattle](https://github.com/anthropics/rattle) and [Blood](https://github.com/anomalyco/blood) as just some examples of vibe-engineered programming languages.
These have been put into creation with the help of immense token consumption.

Like previously each new language tries to iterate on the weaknesses of already existing ones, speed is paramount (see Goose) and formal verification seems like the killer feature that Blood and Rattle want to build upon.

Previously it took years and a team of specialists to build parsers, compilers and optimizers to get to a usable language. Often
authors dedicated their life to that. Now they can be built within months. We are not yet at "Claude, write me a better Rust, with easier ownership, smaller debug builds and faster compile times", but the difficulty has dropped by orders of magnitude, and Blood has reportedly been built within the past 2 months.
People have built software-factories to get their ideas into code. But why even building a new programming language when language authors just use English as their programming language of choice? They are building something their workflow already proved redundant. 
Carmakers were often confronted with facing autonomous driving: “Do you care whether the cab you ride in is Ford or Dodge?”. Do you really care if code is written in Rust or Python when you prompt in English?


#### The Advantage
Okay, I have to backpedal a bit. There are advantages of starting afresh. First it's your thing to build, and yours only. No committees, no legacy, no code to break if you want to do a 180 on a feature. Also the Rust Language Team or C++ committee where people have put decades of their lives into the language are slow to move since there is a lot to lose. If you start afresh you can move at the speed of token generation, not committee consensus.


#### The Problem
Blood and Rattle feel a lot like Rust, Rattle even forked the rustc compiler. People have pointed out, that all the effort and tokens could have gone into improving existing ecosystems (e.g. formal verifiers in Rust https://github.com/google/anneal and https://github.com/formal-land/rocq-of-rust), not into fragmenting the ones we have already. That is a concern but I think the phenomena of vibe-engineering shows something deeper. 
The authors showed that they gained something like 20-100x speed in implementing one of the most complicated tasks of programming. This is due to the capability of the models and the system they've built around them. While I have to admit that I am excited to get my hands on Blood (no pun intended), I would expect the gains compared to Rust to be somewhere in double digit percentage territory, if the promises hold. And this is the problem I am seeing: you have the capability to go 100x but are just building something 1.3x better?
Maybe we are in the age of software abundance but the bottlenecks have shifted and we cannot make full use of the new capabilities.
I have not fully grasped this capability-vs-usefulness mismatch and what it means, but it feels like our capability has vastly risen, yet we are building the same software over and over again. If you had told me five years ago that you could build a programming language in two months, I would have expected something considerably more radical than a better Rust.





