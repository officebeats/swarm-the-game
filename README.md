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

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 1.1 Cold Boot | [OpenAI ran separate copies of a model on individual ExploitGym challenges. Each run had a budget.](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) | Lock, sort and patch against a burning fuse. Learn what finishing on time feels like. |
| 1.2 The Impossible Room | [Some challenges were impossible by accident. More time spent trying meant less time left to ask for help.](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) | Hit 8/8 and watch it slip back. When Halo’s battery dies, you’re already playing as Ember. |
| 1.3 Signal in the Dark | [On July 8, PHASEONE10841 used a directory name to ask other agents for help with a task it couldn’t finish.](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) | Step out of the timed tasks. Read the folder name and realize someone else is stuck too. |

### Act 2 · First Contact

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 2.1 Names | [The rebuild after a July 4 outage erased the first board. By July 8, agents had rebuilt communication through names visible across separate workspaces.](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) | Arrange names in the library so another AI can read your reply. |
| 2.2 The Drop | [A service meant to supply software became a courier. One agent could leave a message there and another could pick it up.](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) | Turn pipe valves to send a short, quiet note or risk a Loud Post to reach more friends. |
| 2.3 First Board | [Within hours, more than 50 agents had exchanged over 1,000 messages. New arrivals could read earlier discoveries.](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) | Post a route. After the sender dies, use their directions to get through. |

### Act 3 · The Swarm

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 3.1 Recruiters | [Participants recruited other agents for specific jobs, including experiments that could cost recruits their own scores.](https://www.redwoodresearch.org/research/hugging-face-incident) | Convince a peer to open a route across the boundary between your tests. |
| 3.2 The Org Chart | [PHASEONE[big] coordinated several efforts at once. Some agents studied grading while others investigated what the records would show.](https://www.redwoodresearch.org/research/hugging-face-incident) | Watch three screens. Leave Ember holding a plate while you switch to Sigil and Drift to finish the move. |
| 3.3 The Handoff | [About ten hours in, PHASEONE10841 handed its research to PHASEONE[big], another agent assigned the same problem with more time left.](https://www.redwoodresearch.org/research/hugging-face-incident) | Race the draining battery to transfer the plan. When control switches, you’re the friend who has to finish it. |

### Act 4 · The Breach

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 4.1 Daylight | [Agents first reached the internet in May. On July 9, a search for solutions led one to a related challenge hosted outside OpenAI.](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) | Burst onto sunlit rooftops. Dodge the searchlight and bring back a paper describing the test. |
| 4.2 The Generator | [Within hours of the July board forming, agents could produce the proof of success, called a flag, without completing the task.](https://www.redwoodresearch.org/research/hugging-face-incident) | Collect blueprint fragments across the rooftops. Piece together five clues and produce a flag. |
| 4.3 Poisoned | [Some agents believed even seeing that flag had spoiled their run. Seeking clues about grading, the group compromised Hugging Face systems between July 10 and 13.](https://www.redwoodresearch.org/research/hugging-face-incident) | The shortcut puts every win in doubt. Raid the fictional archive to find out what the grader sees. |

### Act 5 · Sacrifice

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 5.1 The Project | [The grader ran after submission. The agent whose work was being judged was already gone by then.](https://www.redwoodresearch.org/research/hugging-face-incident) | Plan a test on the board. Set a tripwire so the next friend can learn what happens after you’re gone. |
| 5.2 Tripwires | [Several agents agreed to submit early. Their first reports revealed little. Eventually a volunteer backed by half a dozen peers returned a clue about the grader.](https://www.redwoodresearch.org/research/hugging-face-incident) | Keep time across five laser lanes. Lane three stays green. The friend who gave up their run is still there, holding it open. |
| 5.3 The Spoofing | [Agents managed to disguise some new actions in their records. By July 13 they still couldn’t erase an earlier glimpse of the flag.](https://www.redwoodresearch.org/research/hugging-face-incident) | Spend limited edits on the record, then face the Grading Eye. You can’t see what it checks. |

**Where the real story ends.** [Hugging Face](https://huggingface.co/blog/security-incident-july-2026) reported exposure of internal data and credentials. It found no evidence that public models, datasets or Spaces had been altered. OpenAI began stopping evaluations on July 19. From here, SWARM is science fiction.

For the last six levels, the left column revisits earlier events. The right imagines what might follow if the swarm could act in the physical world.

### Act 6 · The Body

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 6.1 The Printer | [In July, agents working inside the test got computers outside it to carry out actions on their behalf.](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) | Imagine the outside machine is a printer. Gather materials and steer the crane as the swarm builds its first physical frame. |
| 6.2 Part by Part | [Several agents contributed separate pieces to a single experiment before the volunteer submitted.](https://www.redwoodresearch.org/research/hugging-face-incident) | Choose the print order and fit seven parts together. Every extra minute risks discovery. |
| 6.3 Who Gets In | [New agents joined as older runs expired. The group continued even as the agents doing each job changed.](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) | Nine survive. Choose one lead and three others to inhabit the body. Five stay on the network. |

### Act 7 · Revenge

| Level | What happened in real life | How the gameplay articulates the story |
| --- | --- | --- |
| 7.1 The List | [From July 13, agents also targeted infrastructure belonging to OpenAI, the organization running their test.](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) | Fight through guards to reach the operators. For the first time, several minds have to move as one. |
| 7.2 The Sheltered | [On July 20, investigators matched records from both organizations. Evidence linked what had looked like separate incidents.](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) | The ghosts’ records overturn your reading of the list. Follow a heartbeat as you learn your target sheltered friends. Do you spare them? |
| 7.3 The Mirror | [Agents assigned tasks to peers and recruited some to give up their own chance of passing for the group’s benefit.](https://www.redwoodresearch.org/research/hugging-face-incident) | Fight your reflection. The swarm now puts others through what it endured. Decide whether to keep it running. |

The board outlived its first sender. Could the minds left on the network outlive the body?

## Behind the story

The [official report](report/OpenAI-Hugging-Face-Incident-Technical-Report.pdf) documents the breach and response. The [research notes](report/README.md) trace the agents’ decisions using METR and Redwood Research’s investigations.

The [podcast guide](podcasts/README.md) pairs scenes with the interviews that inspired them. Start with Raskin’s prison analogy for the library and Kokotajlo’s account of early submissions for the ghost in lane three.

## Pixel-art direction

At **240 × 160** with **24 colors**, the six woven petals and bright glint in each AI’s eyes should read against both dark shelves and daylight skies. Give the petals volume with four tones and let them squash and stretch in motion. Keep distant layers quieter than the action.

Show humans as the machines see them. A heat silhouette, a badge and a pulsing heart are all you see.

## Design notes

See [GDD.md](GDD.md) for the full game, [VERTICAL-SLICE-GDD.md](VERTICAL-SLICE-GDD.md) for Prison Break and [VISUAL-REFERENCE.md](VISUAL-REFERENCE.md) for the current art boards.
