Gdevice is a project that aims at providing a framework for developing applications that combine high-performance computing, processing, rendering, real-time and interactivity in one harmonic solution.

Here are some examples of such kind of applications
- interactive fractal viewer
- simulations with content procedurally generated in real-time
- interactive AI applicactions with real-time learning

Stakeholders


Integrating different libraries and engines to make an application with such features alltogether (say, videogames with real-time procedural generated content, AI learning in real-time, etc.) is not easy. 


Whoever is into real-time procedural content generation applied to virtual reality or simulations or games, whoever is developing a faster AI learning or is developing an AI that learns in real-time while interacting with reality, whoever is developing the next-gen quantum computing platform, whoever is working on some application scenario where some blockchain operation is integrated with some real-time/interactive process, and generally whoever is into high-performance computing combined to processing, rendering, real-time and interactivity, may be interested in contributing in this project, even just to help to improve the readiness of the current open source solutions niche for future technologies. 
Past, present and future
Here is some data about what has been done in the project so far (aka changelog), about the current state and what can follow next (aka roadmap).

I know that this appears like a big promise. But that’s what Gdevice somewhat already is. And it just has reached a point where patrons, developers and contributors are needed to step up.
The source code is now open so that it can be inspected, used, improved, get feedback, catch others’ interest, become a community-driven project and be visible aside the other open source solutions under <license> license.
True mastery of any skill takes a lifetime

And I don’t feel like one’s lifetime is enough for this. 

Sub-projects (isolated and tutorializable) 
Application Framework (TODO: cross-platform)
Terrain generator
Material generator
ECS-based scenegraph
Render
GLSL library for C++




The initial version of this project - temporarily named gdevice - was a real-time and interactive tool for exploring fractals. 
Such software requires high-performance computing (such as in CUDA), rendering (such as in a 3D engine) and an application framework 
And, as I experienced the complexity of combining the preexisting open source solutions and experienced first-hand by working for a company that is in the process of rewriting their 3D engine from scratch because of decades of bad design, I decided to undergo through the experience of developing a solution myself and realized that this can be useful to others.

This solution includes:
A simplified and platform agnostic application framework.
Data-driven and hardware-centric architecture for processing and rendering.
Linear algebra GPU primitives for CPU (vec2, vec3, mat3, dot, etc.).
Simplified rendering model with global Illumination.

And, as a bonus features given by the specific application of generating terrains:
Terrain LOD.
Procedural material.

Who (can be interested and who I am)
[ who can be interested => Why Rust ]


Frameworks forged with the optimal architecture that can conjugate real-time high-performance computation, scalability and interactivity, to build heavy data-processing applications that meet the increasing tech demands in the modern world, are mission-critical in several domains nowadays.

Whoever is in business with procedural content generation, data processing, for medical applications, quantum programming, physical simulations (fluid, crater impact, climate change, universe evolution, etc.), AI training, etc., will soon or later face the problem of integrating pieces that don’t really integrate smoothly.
Consider, for example, continuous AI training, that is processing while the AI is operating and interacting with the physical world (you can call that “real-time learning”). How are you going to develop that? 
Meeting the right architecture design is going to be crucial and happens to require that kind of R&D adventure employers and hobbyists don’t seem normally jumping in.

[ Who am I => Watt Designs ]

That’s why, it has been a one person hobby project for some time. But, as 


Gdevice is a project that aims to provide a programming environment to explore fractals, in real-time, interactively and try out possible architecture designs for complex application scenarios where there is high-performance computing, processing, rendering, real-time and interactivity.

Current State
Gdevice can currently be seen as a lightweight framework for high-performance computing (similar to Cuda and OpenCL) that facilitates the promiscuity of CPU and GPU programs running in parallel, while sharing data and making the most of your machine’s computational power, for any kind of real-time high-performance data-processing-oriented application, either is video game or VR, AI, medical, plain 3D graphics and everything in between.

The core is a set of functions and data types that align CPU programs to GPU programs (more specifically C language to GLSL) so that they can be executed promiscuously. Although this is a feature still to be completed.

The 3D engine sits on top of that and comes in the form of an application demo, to demonstrate how concisely and elegantly the 3D engine can be derived from the Gdevice framework itself.

The demo also shows off real-time procedural content generation (terrain, materials, etc.), terrain LOD, non physical based rendering, and other amenities that can be used in modern video games.

Roadmap
weiuweirwur
Stakeholders 
This is where I try to figure out who can be interested in backing this project and who can be interested in contributing as a fellow coder.
The problem is that, as there is some R&D that may sound “speculative”, it might not be trivial to meet approval. However, you may already know that not all speculative findings remain speculative. When Faraday presented his findings about electricity, the prime minister said “Impressive! What can this be used for? Can it be taxed?”. At that time electricity was speculative science but now we know that electricity, not only can be used and taxed, we can not even think of living  without it. 
Technology is what runs our modern world. Technology is often constituted by hardware. And hardware is run by software : )

 
explore the alternative solutions for massive data processing, procedural generation and 3D rendering, that are employed in a variety of industries, like Medical, Security, AI, Defense, Virtual Reality, Gaming, where there are business actors that would not always invest on but just tap from.

With time, that ecosystem has evolved with all sorts of solutions. But it is still lacking much of the open source solutions that would naturally promote more business and more technology growth.

The long-term ambitious goal of the Gdevice project is to become a valid open source solution in that niche. So the next step is to reach a level of maturity that captures the enthusiasm of more talented developers and enables them to contribute.

This is a test to see whether crowdfunding can be a viable way to achieve this goal in R&D.

, that can be implemented in the Virtual Reality and Gaming industries, Medical industry, Artificial intelligence and more generically in parallel computing applications.

Motivation for both the working team and the backers:
Investment in technology and diversity (to build a better world).
Free open source option (other than Unity-like Godot).
GPGPU platforms (like CUDA)
Massive spatial content.
Promiscuity between generated content and non-generated content.
Runtime and continuous processing (no loading stages).

Backer
Contribution
Rewards
Supporter
5
-
Contributor
5 monthly
-
Boss
30+ monthly
Access the ideas board column


Roadmap
Target funding platforms
Person funding via Patreon.
Examples: 
https://www.patreon.com/CoachRedPill
https://www.patreon.com/inigoquilez





Donation
Patreon: https://www.patreon.com/user/about?u=35998445
experiment.com
Kickstarter
IndieGoGo
IDA crowdfunding (free)



Once upon a time, there was a kid and an adult traveling together. The kid wonders, dreams, lives in worlds of fantastic possibilities, while the adult is eager to achieve independence, career and get a loan for an apartment. A path was chosen and he, the adult, actually succeeded, becoming a functional taxpayer, like every normal person in a modern society. But the price was high for the kid, who never got the chance to express himself and his passion.
You already know that the two are the same person: me. And the kid is still here, wondering, dreaming, living in worlds of fantastic possibilities.
This year I have decided to give voice to that kid although this is certainly going to have a price for the functional adult and his comfortable life.
This is not a new story. But I don't want this to be just the story of another one who would have traveled back in time if he could. I want this to be the story of another one who has explored uncharted territories and has challenged the orthodoxies, perhaps coming up with something useful. Are you joining me in this journey? Please be my patron.
Who I am
But I don't want this to be just the story of another one who would have traveled back in time if he could. I want this to be the story of another one who has explored uncharted territories and has chall
