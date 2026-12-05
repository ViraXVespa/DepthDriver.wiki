# How we got here!

Note: These are disorganized thoughts I plan to organize later. 

## How it started

In August 2026, I decided to embark on a journey to learn the ins-and-outs of developing a game using AI agents. Unlike most people on the internet, I have a decade of experience in the game industry (having worked at both AAA and indie studios) working in QA+tools development and even more years of coding knowledge to guide my experience, so I decided I would give myself the challenge of having all of the coding be done entirely by the AI agents.

I figured it would be a great concept for some video content. "Can a AAA developer vibecode a professional game using Grok?" I laid out the exact kind of game I wanted to make in advance. Nothing super complex, but a game I would personally enjoy playing. I set myself a 3 month timeline to see if I could get a professional quality demo done in that time. As a gotcha for that content, I set an additional restriction on myself where ALL of the coding would be done with Grok (eventually eased to let me do like one line edits that would have been a waste of tokens to ask an agent to do). I would polish it as much as possible using my knowledge and skills to guide Grok as much as possible. The question I was out to answer was "In the best case scenario, can a person who doesn't know how to code by hand actually vibecode a professional quality game in 3 months?" I'd document the process and then report my findings and what I learned along the way. That way I could produce something educational and transparent.

Initially, I was expecting the project to be a fun little project that my audience might find interesting. Then, shortly after I started my project, GPT-Astra dropped and social media sites were suddenly flooded with videos supposed 'one-shot' prompts that claimed they were making AAA games from start to finish with one ask.

Having just [tried](https://github.com/ViraXVespa/WhatDwellsBelow/commit/21ae4d4085f2543caf38ddd81a5db515fb99a822) and [retried](https://github.com/ViraXVespa/WhatDwellsBelow/commit/85be7278683ff1470baf7d2e35cdb52b80b80885) to pull of that exact task with a relatively simple ask and using (what I feel was) extremely thorough prep-work to give Grok the best opportunity to pull off the request, it became very apparent to me that either Astra was an astronomical leap forward or people were making flashy looking videos that weren't backed by complete systems. I dig a bit, turns out it's the later. The reality isn't what's being presented on social media. Now I had an even better angle for my content, but I needed some funding to test out Astra so I can really show the differences between the viral videos and reality.

Fast forward a bit more to October and the X Money crowdfunding efforts for my project (which was more of an impromptu pool than a concerted effort) had surpassed my modest goals and I had secured enough funding to support a full year of development. This was a goal I set before I started figuring out the gap between viral vids and reality. I had to rescope my project from a small proof-of-concept demo to an entire game (as I had pledged to do) while still planning to get around to creating the content I intended to make. Having started to actually feel passionate about making the game though, I decided to put that content creation on the background and actually see if I could make a game I would be proud of with a year of dedicated development. I'd put that on hold until after my demo dev milestone is done. 

I had about a month and a half left on my original 3 month timeline for the demo at that point in time. In that time, I went from approach to approach and repo to repo to figure out how I would implement the paperdoll equipment system that I wanted to include in my game from the start. After week after week of trying and failing to solve the gaps in that pipeline that I was encountering using Grok (and confirming my friends were actually encountering similar issues on Astra and other models), I came to the conclusion that I had to fundamentally change my approach if I was going to get create the professional quality game that meets my personal standards with a year of development.

As the 3 month deadline for the demo went by and it had long passed when I had intended to start making the video content related to the game, I put that even farther in the background and started burying my head even deeper into how other people were accomplishing their art goals in their games. Unknown hours of studying and trials later, I decided that a pipeline with the robustness of DepthDriver was a necessary sidequest if I wanted to reach the good ending in my game development experiment.

## The Problem(s)

I thought it was a simple ask. I wanted a paperdoll equipment system (the kind that swaps the gear on your character when you equip different things), some character customization, 8-dir animations, and pixel art styling. I set all of these goals up super early on in the project. They were the minimums for success in the game I envisioned. I figured it would be a reasonable ask. Not too simple, not too complex.

Apparently, I was completely wrong. The cost for image generation, i2v generation, dealing with model drift, iterating things, and the variety needed to accomplish what I wanted would burn up all of my quota with ease. The level of fine tuning control for Grok wasn't high enough to do things reliably. I didn't have enough control to do what I wanted to do.

The frontier models and low tier subscriptions just weren't going to cut it for what I wanted in my game. So I had to make a decision: Spend my budget on subscriptions for art specific tools or spend my budget on compute and go to local AI setups.

Then I booted up my 5 year old work laptop and noticed it had a 16GB RTX 3080. That's 
pretty much on par with what my $1000 game funds would have gotten me, anyway... So I lucked out. My game uses a pixel aesthetic, so I shouldn't realistically need much more than that.

And then I started working with it, learning all about local models, ComfyUI, weights, more. It was a crash course in local AI.