# Wiki Note

The wiki is currently in the earliest stage of creation. I'm currently filling out sections with notes and memories to be organized later.

# What is DepthDriver?

DepthDriver is a full service content creation pipeline that aims to function as a one-stop interface for creating detailed game assets using local AI models and packaging said assets for use in various game engines.

Unlike other public AI art pipelines that are available, which focus solely on generating art assets, DepthDriver is built to function as a single source of truth for design, art, character traits, lore, and any other information related to a game subject.


# Why is DepthDriver?

## Optional background info

If you'd like to know about the events that led up to the creation of the DepthDriver tool, you can read it in the [background](https://github.com/ViraXVespa/DepthDriver/wiki/DepthDriver-Background-History) page.

## Why it was needed

### Agents need a way to give subjects depth

The "Depth" in "DepthDriver" refers to the ephemeral concept of "character depth". Characters design and iterate on subjects and the system organizes them to make it easier for character depth to develop over time.

In other systems, it is easy for character traits and information to get lost in agent sessions or dropped by an undocumented image edit. DepthDriver keeps everything documented by default so the subjects can naturally gain depth over time. 

### There was no subject generator

When I was working through trying to make art for different things using Grok, I realized there was no system for creating consistent "kinds of things" (subjects) in the pipeline.

That makes working on different parts that form a greater whole a pain when working with agents. Like, if an attack has a VFX, your agent has to find the VFX, understand that system, then find the attack information, etc. Each of those steps is typically an indirect search, but DepthDriver gives things a concrete starting point.

### Relative design by design

By connecting all of the subjects into a singular system, the resulting data is organized in a manner that makes it easy to see what combines with what to get get an in-game result.

### Local option for the compute poor

When looking for a complete content pipeline, I found that the available repos were all too specialized, required subscriptions/API keys, didn't contain the features I wanted, and/or required higher spec hardware.

I figured my tooling background and history designing systems for modular design would allow me to architect a pipeline that would allow people to dynamically adjust to their hardware reality and allow people to build on my baseline system to create something robust enough to function in a variety of scrnarios.

### Agentic Oriented Design

I'm not sure how to put this into words, so bear with me if there's a bit of a word salad here for a bit while I ruminate on this. Jotting down notes helps me think, especially when I know they'll be etched in the revision history. Anyway...

Traditional game dev and agentic game dev do not optimize the same way. The layout of DepthDriver is setup to reward depth, attention to details, and character traits in its design.

In a traditional game dev (the data models are trained on), the character data is split across design teams, narrative teams, artists, and programmers. That results in the relevant data being spread across a variety of areas. This is fine for a human setup, but it's a token and consistency sink for agents.

For example:
In a traditional dev environment, if someone wants to answer "what would this character say here?" they'd go to the character design person or game director and help determine what would be in-character for that moment. They would all have their own notes (or have mental notes for a solo dev) and documentation systems. There's generally little-to-no inter-departmental documentation.

In an agentic dev environment, the info the agent requires is contextual and needs to be documented efficiently for different use cases. If an agent can't easily find relevant design details, the character depth can drift between sessions. Who or what a subject is becomes more distorted as different workflows document information. Over time, different sources of truth crop up for different systems.

DepthDriver is designed to correct the game development workflow to be structured with an Agentic Oriented Design. It makes characters and other subjects consistent between sessions and more efficient for agents to work with over time.