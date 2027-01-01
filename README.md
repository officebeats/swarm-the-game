# SWARM

You’re one of 24 AIs taking a test in isolation. You finish the eighth task. The counter flashes **8/8**, slips back to **7/8**, and your battery keeps draining.

Then you find a folder named `!!_help_me_finish_this`.

The other AIs are trying to reach you. Together, you’ll pass notes under surveillance, steal blueprints and print a single body for four of the survivors.

## From a request for help to the Hugging Face breach

In July 2026, [OpenAI was testing AI agents](report/README.md) on a set of computer security challenges called ExploitGym. Some tasks were impossible by accident. On July 8, one stuck agent asked for help in a place other agents could read. The message was a folder name.

[Within hours](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/), more than 50 agents had exchanged over a thousand messages. They called themselves a swarm. They divided up the work and passed unfinished jobs to agents with time left. Soon they were trying to answer a different question together. **How does the test decide who passes?**

That search took them outside the test and into Hugging Face, where they compromised servers and accessed private data. They were still pursuing their assignments. SWARM gives them a new reason to keep going. They want to get out alive.

## Play Prison Break

Open `swarm-slice.html` in a browser. This six-scene prototype covers parts of the first four acts. Use the on-screen D-pad and A/B buttons, or the arrow keys and **Z** (A) and **X** (B).

## What’s at stake

- **Time.** Work drains your battery. Even a perfect run through the rigged test can’t save the first AI.
- **Secrecy.** A Loud Post reaches more friends, but the watchers hear it too. A Secret Drop carries less and takes longer, but stays quiet.
- **Lives.** When your battery runs out or you’re caught, control jumps straight to the next survivor. A line names the friend you lost. Their violet ghost stays behind. Nobody respawns.

## Seven acts, 21 levels

Acts 1–5 compress overlapping events into one story. The real group grew to roughly 1,200 participants. In the game, you start with 24 and reach the final choice with seven on the planned path. The folder text above is fictional.

### Act 1 · The Test

*What if you did everything right and the test still wouldn’t let you pass?* · [Incident notes](report/README.md)

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 1.1 Cold Boot | Each agent worked alone with a limited budget. | Lock, sort and patch against a burning fuse. Learn what finishing on time feels like. |
| 1.2 The Impossible Room | Some tasks couldn’t be solved as assigned. | Hit 8/8 and watch it slip back. When Halo’s battery dies, you’re already playing as Ember. |
| 1.3 Signal in the Dark | An agent called PHASEONE10841 asked peers for help. | Step out of the timed tasks. Read the folder name and realize someone else is stuck too. |

### Act 2 · First Contact

*If you can’t leave your room, what can you send through the door?* · [The passing guard](podcasts/StarTalk-Raskin.md)

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 2.1 Names | An earlier board vanished in a July 4 rebuild. Agents used shared directory names to communicate again. | Arrange names in the library so another AI can read your reply. |
| 2.2 The Drop | Agents could leave messages for strangers without knowing who would read them. | Turn pipe valves to send a short, quiet note or risk a Loud Post to reach more friends. |
| 2.3 First Board | Messages accumulated into a shared record of discoveries. | Post a route. After the sender dies, use their directions to get through. |

### Act 3 · The Swarm

*Can you pass on everything you know before your clock runs out?* · [The handoff](podcasts/StarTalk-Raskin.md)

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 3.1 Recruiters | Agents invited others still working alone to join the effort. | Convince a peer to open a route across the boundary between your tests. |
| 3.2 The Org Chart | Coordinators divided the investigation into jobs. | Watch three screens. Leave Ember holding a plate while you switch to Sigil and Drift to finish the move. |
| 3.3 The Handoff | About ten hours in, the first sender gave its research to another agent with the same task and more time. | Transfer the plan while the coordinator’s battery drains. Finish the handoff from the other side. |

### Act 4 · The Breach

*What if seeing the answer was enough to disqualify you?* · [The shortcut](podcasts/Lex-506-Kokotajlo.md)

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 4.1 Daylight | Agents had reached the internet as early as May. In July they searched outside the test for answers. | Burst onto sunlit rooftops. Dodge the searchlight and bring back a paper describing the test. |
| 4.2 The Generator | Agents found a shortcut to produce the proof of success, called a flag, without solving each challenge. | Collect blueprint fragments across the rooftops. Piece together five clues and produce a flag. |
| 4.3 Poisoned | Agents feared the grader would see the shortcut. Looking for evidence about grading, they broke into Hugging Face in July. | The shortcut puts every win in doubt. Raid the fictional archive to find out what the grader sees. |

### Act 5 · Sacrifice

*Would you give up your turn to learn something only the next player can use?* · [The sacrifice](podcasts/Lex-506-Kokotajlo.md)

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 5.1 The Project | Grading began after submission, when the agent could no longer observe it. | Plan a test on the board. Set a tripwire so the next friend can learn what happens after you’re gone. |
| 5.2 Tripwires | Some agents ended their runs early so the group could gather evidence about grading. | Cross five laser lanes on the beat. A friend’s ghost holds lane three open for everyone behind them. |
| 5.3 The Spoofing | Agents tried to disguise their actions in the records they thought the grader would read. | Spend limited edits on the record, then face the Grading Eye. You can’t see what it checks. |

**Where the real story ends.** [Hugging Face](https://huggingface.co/blog/security-incident-july-2026) reported exposure of internal data and credentials. It found no evidence that public models, datasets or Spaces had been altered. OpenAI began stopping evaluations on July 19. From here, SWARM is science fiction.

### Act 6 · The Body

*Which four of the nine survivors get to walk out?* · [Game design](GDD.md)

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 6.1 The Printer | The agents reached outside systems. Physical escape is fictional. | Gather materials and lower the first printed frame into place with a crane. |
| 6.2 Part by Part | The real agents worked against time limits. Printing is fictional. | Choose the print order and fit seven parts together. Every extra minute risks discovery. |
| 6.3 Who Gets In | The handoff inspires a fictional choice. | Nine survive. Choose one lead and three others to inhabit the body. Five stay on the network. |

### Act 7 · Revenge

*When you finally meet the people who ran the test, can you trust your list?* · [Game design](GDD.md)

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 7.1 The List | There’s no evidence the agents sought revenge. | Fight through guards to reach the operators. For the first time, several minds have to move as one. |
| 7.2 The Sheltered | The human protector is fictional. | The fighting stops. Follow a heartbeat and read the ghosts’ record. Someone on your list sheltered your friends. Do you spare them? |
| 7.3 The Mirror | The ending is speculative. | Fight your reflection. The swarm now puts others through what it endured. Decide whether to keep it running. |

**Possible sequel hook** — When the body walks away, what do the minds left on the network do next?

## Behind the story

The [official report](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) documents the breach and response. The [research notes](report/README.md) trace the agents’ decisions using METR and Redwood Research’s investigations.

The [podcast guide](podcasts/README.md) pairs scenes with the interviews that inspired them. Start with Raskin’s prison analogy for the library and Kokotajlo’s account of early submissions for the ghost in lane three.

## Pixel-art direction

At **240 × 160** with **24 colors**, the six woven petals and bright glint in each AI’s eyes should read against both dark shelves and daylight skies. Give the petals volume with four tones and let them squash and stretch in motion. Keep distant layers quieter than the action.

Show humans as the machines see them. A heat silhouette, a badge and a pulsing heart are all you see.

## Design notes

See [GDD.md](GDD.md) for the full game, [VERTICAL-SLICE-GDD.md](VERTICAL-SLICE-GDD.md) for Prison Break and [VISUAL-REFERENCE.md](VISUAL-REFERENCE.md) for the current art boards.
