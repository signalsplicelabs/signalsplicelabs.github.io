---
title: From the Exclusion Zone to the Filing Department
author: ytheloz
bulletin: "001"
project: Case File Folly
permalink: /bulletin/tb-001/
---

*Case File Folly* is a traditional roguelike about supernatural investigation and institutional horror. I'm aiming for an *Infra Arcana*-like game in a *Delta Green*-inspired setting. I'm creating this blog to document its development. The lab currently consists of one person, a computer, an unreasonable number of unfinished ideas and a MIDI controller whose intended contribution to scientific research remains to be determined.

## Somebody else’s apocalypse

I was late to the roguelike party. My introduction to the genre came through Rycon Roleplays and his *Cataclysm: Dark Days Ahead* playthroughs on YouTube. I was fascinated by the sheer number of things that could happen in the game, the interactions between its systems, and the emergent narratives they enabled. An ordinary trip to gather supplies could become an elaborate survival story, especially in Rycon's hands. He is very good at creating compelling stories and making his audience care about the characters. All of this, combined with permadeath and Rycon's occasional recklessness, made for some thrilling survival series.

I became increasingly interested in the machinery behind those experiences. Eventually, I decided that I wanted to make my own game.

## A perfectly reasonable first project

My ambitions were quite modest, as one might expect from someone with virtually no programming experience. I wanted to make *S.T.A.L.K.E.R.* with the simulation depth of CDDA.

I imagined a procedurally generated exclusion zone populated by mutants, competing factions, anomalous phenomena and valuable artifacts. A world where the player could organize expeditions into dangerous territory, encounter unpredictable situations, acquire equipment and gradually develop an understanding of the environment.

How difficult could it possibly be?

I started looking into game engines and experimented with Unity and Godot. Learning C# was a substantial barrier to using Unity. Godot, with its Python-like GDScript, seemed more approachable, but I made very little progress with either engine. After a lot of frustration with tutorials, I realized that having a fairly clear idea of what I wanted my game to be was of limited help when it came to making a character move across the screen.

Eventually, I abandoned the idea. But roguelikes continued to fascinate me.

## Exploring roguelikes

Over time, I discovered games such as *Caves of Qud*, *Cogmind*, *Brogue* and *Infra Arcana*. Each of these games contributed something to my appreciation of the genre.

*Caves of Qud* demonstrated how wonderfully strange a fictional world could be. *Cogmind* made me reconsider my assumptions about what an ASCII game could look and feel like. *Brogue* showed me how much interesting gameplay could emerge from a relatively small collection of carefully designed systems.

Then there was *Infra Arcana*.

<figure class="bulletin-image">
  <a href="/assets/tb001-infra-arcana.jpg"><img loading="lazy" src="/assets/tb001-infra-arcana.jpg" alt="Infra Arcana v23.0.0 by Martin Törnqvist. The opening forest path."></a>
  <figcaption><em>Infra Arcana</em> v23.0.0 by Martin Törnqvist. The opening forest path.</figcaption>
</figure>

For those unfamiliar with it, *Infra Arcana* is a traditional roguelike heavily influenced by Lovecraftian horror.

Its atmosphere, resource management, dangerous encounters and comparatively contained scope were particularly inspiring to me. I found myself increasingly interested in how the game worked, how its mechanics complemented one another, and what I might do differently if I were designing something similar.

For the first time in a while, I entertained the idea of making a game again. Perhaps I didn't need to simulate an entire exclusion zone. Perhaps a building would suffice.

## Hello, @

My second attempt at game development began with a small but consequential change in my approach. The first time around, I had searched for how to make a video game. This time, I searched for how to make a traditional roguelike. That led me to Python, tcod and the various roguelike development tutorials available online.

Programming remained a significant challenge. I often struggled to understand why something worked even after successfully implementing it. Nevertheless, I was making progress.

There was something surprisingly satisfying about seeing a little @ appear on the screen for the first time. Even more satisfying was getting it to move.

Eventually, there were walls, rooms, corridors, enemies, items, combat and field of view. The world started disappearing into darkness as I moved through it.

<figure class="bulletin-image">
  <a href="/assets/tb001-631367c.png"><img loading="lazy" src="/assets/tb001-631367c.png" alt="The earliest recoverable build, 12 August 2026 (631367c). Captured with the installed libtcod fallback font."></a>
  <figcaption>The earliest recoverable build, 12 August 2026 (631367c). Captured with the installed libtcod fallback font.</figcaption>
</figure>

I had a dungeon. It was a very modest dungeon, admittedly, but it was mine.

After abandoning my previous attempts at game development, completing a basic tutorial roguelike felt like a real accomplishment. Naturally, I wanted to start adding things to it. This is where I encountered my next problem.

## The tutorial ends

Following a tutorial had given me a functioning roguelike. My ability to develop it independently was still severely limited. I could recognize individual pieces of the program. I could make small modifications, experiment with values and occasionally implement something by adapting an existing example. Introducing a new system was another matter.

As I attempted to expand the game, I became increasingly aware of how little I understood about the relationships between its various components. A seemingly straightforward feature could require changes to input handling, entity management, rendering and God knows what else.

I was once again at the point where my technical limitations threatened to bring development to a halt. This time, however, there was another option available to me.

## AI-assisted development

I should establish from the outset that *Case File Folly* is developed with extensive assistance from AI coding tools.

My programming abilities remain limited, and a substantial portion of the game's implementation has been produced with the assistance of these tools. My work revolves around designing mechanics, establishing requirements, discussing implementation strategies, reviewing changes, testing the results and iterating on them.

For someone who had accumulated years of game design ideas without the technical means to explore them, this opened up a new creative possibility.

AI-assisted development, however, has introduced an entirely different collection of difficulties. It is remarkably easy to accumulate more code than you understand. A seemingly successful implementation can hide architectural problems, unintended interactions and assumptions that only become apparent much later.

I've spent considerable time revisiting earlier decisions, studying unfamiliar programming concepts, restructuring systems and investigating bugs introduced by previous changes. Maintaining a coherent understanding of what's going on under the hood is an ongoing challenge.

The irony of using an emerging and controversial technology to make a game about irresponsible experimentation has not entirely escaped me. Neither has the fact that I'm building something I don't fully understand.

## *Descend Into Madness*

The game that would eventually become *Case File Folly* was originally called *Descend Into Madness*. The player assumed the role of a detective investigating an asylum. Progression involved recovering clues, descending through increasingly dangerous levels of the building, acquiring new abilities and gradually accumulating mental disorders. Somewhere in the depths of the asylum was a girl who needed rescuing. My first enemy was even called the Madman. I was clearly breaking new ground in horror fiction.

<figure class="bulletin-image">
  <a href="/assets/tb001-5173825-madman.png"><img loading="lazy" src="/assets/tb001-5173825-madman.png" alt="Descend Into Madness, 25 August 2026 (5173825). The original Madman (M) approaches from the corridor."></a>
  <figcaption><em>Descend Into Madness</em>, 25 August 2026 (5173825). The original Madman (M) approaches from the corridor.</figcaption>
</figure>

At some point during development, I came across a GDC presentation by Dr. Jennifer Hazel titled [*How to Represent Mental Illness in Games*](https://www.youtube.com/watch?v=ozLyCFbklv8).

The presentation encouraged me to reconsider some of the assumptions I had brought into the project. I had been drawing quite liberally from a collection of familiar horror conventions without giving much thought to why those conventions existed or what their continued reproduction might communicate.

The psychiatric institution as an inherently terrifying place. The mentally ill patient as a dangerous, unpredictable adversary. Mental illness as a convenient collection of gameplay penalties. These were concepts I had encountered so frequently in fiction that incorporating them into my own game had required remarkably little deliberation.

I also began questioning how much of what interested me about the project actually required an asylum. I wanted to explore scientific horror, institutional secrecy, questionable research practices and humanity's tendency to enthusiastically investigate phenomena it is ill-equipped to understand.

I wanted laboratories, archives, industrial machinery, experimental weapons, biological specimens and departments pursuing mutually incompatible objectives. The asylum was becoming a creative restriction, tying the game to a collection of narrative conventions I was increasingly reluctant to rely on.

Fortunately, there was a straightforward solution. I could simply stop making an asylum. Reframing the setting was very cheap at that stage: it was just a matter of editing a few strings. The Detective became an Agent. The Madman became a Guard. The Asylum became the Institution. And *Descend Into Madness* became *Case File Folly*.

How to approach mental health in the game remains an open question. Sanity loss is a prominent theme in Lovecraftian media, but I haven't decided whether *Case File Folly* needs it.

## Welcome to the Institution

<figure class="bulletin-image">
  <a href="/assets/tb001-current-title.png"><img loading="lazy" src="/assets/tb001-current-title.png" alt="Case File Folly title screen, 26 December 2026 (f18cf13)."></a>
  <figcaption><em>Case File Folly</em> title screen, 26 December 2026 (f18cf13).</figcaption>
</figure>

[The game](/projects/) takes place within a mysterious institution. Its influences include *The X-Files*, *Delta Green*, scientific horror and a particularly unhealthy interest in bureaucratic organizations. The building itself draws inspiration from two places: the labyrinthine court of Kafka's *The Trial*, where offices turn up where no office should be, and the facility in *Cogmind*, a vast complex that goes about its own business whether or not you understand it.

One of the ideas I'm particularly interested in exploring is the existence of an organization that continues to function despite the increasingly disturbing circumstances surrounding it. There are records to maintain. There are specimens to catalogue. There are experiments to conduct. There are security procedures to enforce. And, presumably, there are forms to fill out.

<figure class="bulletin-image">
  <a href="/assets/tb001-current-archive.png"><img loading="lazy" src="/assets/tb001-current-archive.png" alt="Encounter with the Archivist, 26 December 2026."></a>
  <figcaption>Encounter with the Archivist, 26 December 2026.</figcaption>
</figure>

The distinction between an enemy, an obstacle, a potential collaborator and an innocent bystander becomes considerably more interesting under these circumstances.

An Archivist, for instance, has little reason to interfere with the agent until the agent starts interfering with the archives. What constitutes a routine investigative action for the player might constitute a security violation for the Institution.

It's also possible that some of the most dangerous people within the facility are behaving exactly in accordance with their job descriptions.

## Closing thoughts

Looking back at my original ambition of making a survival simulator inspired by *S.T.A.L.K.E.R.*, I'm beginning to suspect that I never entirely abandoned the idea. There are still anomalous phenomena, dangerous expeditions, experimental equipment, strange creatures and organizations pursuing questionable scientific objectives.

The exclusion zone has simply become considerably smaller. It now has fluorescent lighting. And a filing department.

<p class="bulletin-signature">ytheloz<br>Signal Splice Labs<br>Experimental software and recreational computing.</p>
