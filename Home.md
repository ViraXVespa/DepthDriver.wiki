# What is DepthDriver?

DepthDriver is a full service content creation pipeline that aims to function as a one-stop interface for creating detailed game assets using local AI models and packaging said assets for use in various game engines.

Unlike other public AI art pipelines that are available, which focus solely on generating art assets, DepthDriver is built to function as a single source of truth for design, art, character traits, lore, and any other information related to a game subject.


# Why is DepthDriver?

## Optional background info

If you'd like to know about the events that led up to the creation of the DepthDriver tool, you can read it in the [background](https://github.com/ViraXVespa/DepthDriver/wiki/DepthDriver-Background-History) page.

## Why it was needed

I'm not sure how to put this into words, so bear with me if there's a bit of a word salad here for a bit while I ruminate on this. Jotting down notes helps me think, especially when I know they'll be etched in the revision history. Anyway...

Traditional game dev and agentic game dev do not optimize the same way. The layout of DepthDriver is setup to reward depth, attention to details, and character traits in its design.

In a traditional game dev (the data models are trained on), the character data is split across design teams, narrative teams, artists, and programmers. That results in the relevant data being spread across a variety of areas. This is fine for a human setup, but it's a token and consistency sink for agents.

For example:
In a traditional dev environment, if someone wants to answer "what would this character say here?" they'd go to the character design person or game director and help determine what would be in-character for that moment. They would all have their own notes (or have mental notes for a solo dev) and documentation systems. There's generally little-to-no inter-departmental documentation.

In an agentic dev environment, the info the agent requires is contextual and needs to be documented efficiently for different use cases. If an agent can't easily find relevant design details, the character depth can drift between sessions. Who or what a subject is becomes more distorted as different workflows document information. Over time, different sources of truth crop up for different systems.

DepthDriver is designed to correct the game development workflow to be structured with an Agentic Oriented Design. It makes characters and other subjects consistent between sessions and more efficient for agents to work with over time.

---

Wip: writing in bursts. 