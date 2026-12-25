---
title: Proooompt Engineering
description: My experience with modern LLM assisted code generation.
date: 2026-12-25
tags:
  - Prompt Engineering
  - Gemini Helium
  - Software Development
cover: ''
featured: false
draft: false
---

> Note: The following is a rough recounting of my experience using Gemini Helium on "High" thinking effort for agentic coding on my existing personal projects to test its capabilities.

I have always had this experience gap in that I have never actually tried the higher tier paid AI models to produce any code. I have mainly used the free models online to condense a lot of documentation and get me field parameters, tool requirements, and different things that exist on tool documentation. However I never actually used the higher tier models for proper code generation. 

In an effort to get some personal experience with the tooling so I can critique these models with a bit more validity, I gave it a go. Based off what I heard from a friend who uses these kinds of LLM based tool sets more than I do I was recommended the Gemini models/subscription. The deciding factors were that, I was told the Gemini models were more efficient with their usage spend and had recently greatly improved in quality (As of December 23rd 2026). So I got the Google AI Pro subscription (roughly $30 CAD) for a month and have been trying it out. As of now Its been a few days and I have given it 4-5 hours of active prompting for two of my own existing projects each to make improvements. In all honesty it did pretty well especially since it had my code base, structure, style, functionality requirement, and config patterns there to use. 

The first project I gave it was to improve the functionality and feature set of a terminal animation tool written in C. It has different animation modes and plays them in a terminal emulator with things like speed controls, size controls, pausing, screen clearing, etc. It also helped that C is one of the most documented pieces of technology on the planet so it had plenty of training materiel to draw from I bet (unlike Zig which I tried in the past).

The second project was a League of Legends match history tracker that had a python (Flask) back-end and just used some JS, HTML, CSS (no frameworks) front end. I primarily let AI take a crack at the front end design and any back end API endpoints needed to support the front end design changes.

I found that I ran into problems when I tried to get it to make net new features or designs with no reference and just a detailed prompt. It did pretty well when I fed it my TUI animation project cause it had a very strong reference for the code structure, the kinds of animation modes I liked/wanted. The modes that were recommended and produced were intricate but simple animations. The controls were pretty good by default even though they needed to be altered, the first pass wasn't bad.

<figure><img src="/uploads/20261225-165259.png" alt="No AI Site" title="No AI Site"><figcaption>No AI Site</figcaption></figure>

However I experienced a lot of problems with using it for assisting in choosing a design for my League of Legends match history tracker M-Track. It started with me asking it for different design languages (materiel design, liquid glass, other things like that) and it DID provide 5-10 examples but none would fit the thematic of the site. It had access to my site to use as a reference to know what kind of data the site shows, main shape language, what I needed displayed, and the existing theme. The proposed designs were incredibly similar to my base design with no impactful changes and after I asked it to implement a design I had found via manual search it was not the best. 


It got to the point where I told the LLM to directly copy the theming of my blog site and all its important elements and design language decisions. It implemented that and on first pass it was OK but required a lot of tweaks. This is where I spent the majority of time prompting or fixing the poor quality of the UI/UX manually.

Tweaks such as:

\- De-duplicating data points/elements on the site

\- Random UI elements and segmentation like border lines where none were needed

\- Unnecessary text/headers making everything very disorganized 

\- Methods used to differentiate between Team 1 and Team 2 were poor. Used explicit headers instead of creative ways like background colors per specific elements, etc.

\- The LLM also often times did not know exactly which element I was referring to even though I provided it with a targeted screenshot and explanation for each requested change. It would miss target. 

The resulting UI/UX was pretty nice but it did take a lot more manual intervention that I expected and a lot of hand holding.

<figure><img src="/uploads/20261225-165444.png" alt="AI Assisted Site" title="AI Assisted Site"><figcaption>AI Assisted Site</figcaption></figure>

Throughout the development of my tools/projects before I did any generative coding I fully understood every single decision I made for every single function call, API endpoint, UI element, terminal write operation, all of it. However after doing some proooompt engineering it became incredibly easy for the mental model of the entire solution to deteriorate and not know where all the skeletons are hiding in the project, so to speak, and what hacky interactions there are in the code base. Making further changes also became harder mentally because it also became harder to discern which changes will interact poorly with another section of the code cause you don't have that mental model of what each part of the code does and why. 

These incredibly vibe coded changes start to make the project feel like a black box. You can make the argument that it speeds up development which I agree with but only in the immediate short term but after the immediate present it becomes much more difficult to implement safe and efficient changes as code bases grow.

Could Gemini Neon be better for my work? Probably.

Is it worth it for the greatly constrained usage limit based off the heavier model?

Could be?

Will I continue to use these AI assisted development tools? 

Probably not.

I just can't get behind the fact that my development velocity is controlled by an outside organization (in this case anyone who I am subscribing to for a model). This can be remedied by locally hosted models but I don't find them stable enough or useful enough based off what I heard to fully incorporate into my workflow. I could be wrong. I am also just incredibly cautious with integrating something new into the workflow I follow every day. It took me weeks to vet and accept nvim as my new editor (I LOVE IT). If the tools get significantly more stable and somehow LLM assisted software development changes so that my previous gripes are addressed I imagine there's a world I integrate it into my workflow for code generation. Outside of that it is difficult.
